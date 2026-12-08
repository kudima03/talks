# Лабораторная 13. Магазин на PostgreSQL и EF Core: модель, migration и SQL рядом

**К лекции:** [Л13. Данные: базы, ADO.NET и EF Core](../L13-data-access.md)
**Условие:** всё из терминала, запросы — `curl`. Нужны `Shop.AppHost` и `Shop.Api` из двенадцатой
лабораторной: эта её продолжает. Из прошлых берём `IOrderStore`, `InMemoryOrderStore` и `AddOrders()`
(десятая), token (одиннадцатая), запуск через AppHost и dashboard (двенадцатая). Нужен Docker.
Порт в примерах — 5090; `$AUTH` — ваш заголовок `-H "Authorization: Bearer ..."` с token администратора.
**Сдаётся вживую:** отчёта нет. Вы показываете сервис и отвечаете на вопросы по любому шагу.

Вопрос **«усложнённый»** — только для тех, у кого основной ответ уже есть.

## 1. PostgreSQL в AppHost, Shop.Data: модель и context

```sh
dotnet add Shop.AppHost package Aspire.Hosting.PostgreSQL
dotnet add Shop.Api package Aspire.Npgsql
dotnet new classlib --name Shop.Data && dotnet sln add Shop.Data
dotnet add Shop.Data reference Shop.Domain && dotnet add Shop.Api reference Shop.Data
cd Shop.Data
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package EFCore.NamingConventions
dotnet add package Microsoft.EntityFrameworkCore.Relational --version "10.*"
dotnet add package Microsoft.EntityFrameworkCore.Design --version "10.*"
```

1. В AppHost рядом с `cache`: `var shopdb = builder.AddPostgres("postgres").AddDatabase("shopdb");`,
   а у ресурса `Shop.Api` — `.WithReference(shopdb).WaitFor(shopdb)`. В `Program.cs` сервиса до
   `Build`: `builder.AddNpgsqlDataSource("shopdb");`. Строка регистрирует `NpgsqlDataSource` из
   лекции; connection string приходит от AppHost как `ConnectionStrings:shopdb`.
2. В `Shop.Domain` добавьте в `Order` закрытый конструктор без параметров — для EF Core:
   `private Order() { Customer = null!; }`. Больше домен не меняется.
3. `Shop.Data/Configurations/OrderConfiguration.cs` — класс `OrderConfiguration :
   IEntityTypeConfiguration<Order>`. Номера заказа в домене нет, поэтому ключ — shadow property.
   Тело `Configure`:

   ```csharp
   builder.ToTable("orders");
   builder.Property<int>("Number");
   builder.HasKey("Number");
   builder.Ignore(o => o.Id);                       // Guid домена в таблице не хранится
   builder.Property(o => o.Status).HasConversion<string>();
   builder.OwnsOne(o => o.Customer, customer =>     // customer_email, customer_name
       customer.Property(c => c.Email).HasConversion(e => e.Value, v => new Email(v)));
   builder.Navigation(o => o.Customer).IsRequired();
   builder.HasMany(o => o.Items).WithOne()
       .HasForeignKey("OrderNumber").IsRequired()
       .OnDelete(DeleteBehavior.Cascade);
   ```

4. Рядом напишите `OrderItemConfiguration` сами: таблица `order_items`, shadow-ключ `Id`, а
   `Price` — через converter `Money` ↔ `decimal` и `HasPrecision(12, 2)`.
5. `ShopDbContext` — по листингу лекции: primary constructor с `DbContextOptions<ShopDbContext>`,
   один `DbSet<Order> Orders` и `ApplyConfigurationsFromAssembly` в `OnModelCreating`.

**Вопрос:** почему всё про таблицы лежит в `Shop.Data`, а не атрибутами на `Order`? На какие
пакеты ссылается `Shop.Domain` после этого шага?

## 2. Migration отдельной командой

1. Из папки решения: `dotnet new tool-manifest` (если его ещё нет) и
   `dotnet tool install dotnet-ef --version "10.*"`.
2. `dotnet ef` должен создать context, не запуская сервис. Положите в `Shop.Data`:

   ```csharp
   public sealed class ShopDbContextFactory : IDesignTimeDbContextFactory<ShopDbContext>
   {
       public ShopDbContext CreateDbContext(string[] args) =>
           new ShopDbContext(new DbContextOptionsBuilder<ShopDbContext>()
               .UseNpgsql(Environment.GetEnvironmentVariable("ConnectionStrings__shopdb"))
               .UseSnakeCaseNamingConvention()
               .Options);
   }
   ```

3. `dotnet ef migrations add Initial --project Shop.Data`. Откройте файл в `Shop.Data/Migrations`
   и найдите то, чего вы не писали в конфигурации.
4. Запустите AppHost: на dashboard появились `postgres` и `shopdb`, база пустая. Connection string
   базы `shopdb` возьмите в dashboard и примените migration отдельной командой:

   ```sh
   export ConnectionStrings__shopdb='Host=localhost;Port=...;Username=postgres;Password=...;Database=shopdb'
   dotnet ef database update --project Shop.Data
   dotnet ef migrations list --project Shop.Data
   ```

   В PowerShell — `$env:ConnectionStrings__shopdb = '...'`. Без data volume база живёт, пока
   работает AppHost: после перезапуска повторите `database update`.

**Вопрос:** почему migration применяет отдельная команда, а не `Shop.Api` на старте? Что
случится при двух экземплярах сервиса?

## 3. EfOrderStore и SQL, который он пишет

1. В `Shop.Api` рядом с `InMemoryOrderStore` положите `EfOrderStore` и допишите `AllAsync`:
   `Include`, сортировка по `Number`, `AsNoTracking`, `ToListAsync`.

   ```csharp
   public sealed class EfOrderStore(ShopDbContext context) : IOrderStore
   {
       public Task<Order?> FindAsync(int number, CancellationToken ct) =>
           context.Orders
               .Include(o => o.Items)
               .AsNoTracking()
               .FirstOrDefaultAsync(o => EF.Property<int>(o, "Number") == number, ct);

       public async Task<int> AddAsync(Order order, CancellationToken ct)
       {
           context.Orders.Add(order);
           await context.SaveChangesAsync(ct);
           return context.Entry(order).Property<int>("Number").CurrentValue;
       }
   }
   ```

2. В `AddOrders()` зарегистрируйте context и замените одну регистрацию store:

   ```csharp
   services.AddDbContext<ShopDbContext>((sp, options) => options
       .UseNpgsql(sp.GetRequiredService<NpgsqlDataSource>())
       .UseSnakeCaseNamingConvention());
   services.AddScoped<IOrderStore, EfOrderStore>();   // было: InMemoryOrderStore
   ```

3. До запуска запишите себе SQL, который вы написали бы для `GET /orders/{number}` руками:
   какие таблицы, какие колонки, какое условие.
4. Перезапустите AppHost, повторите `database update`, создайте два заказа (`curl -i $AUTH --json
   @new-order.json` на `/orders`, файл из девятой лабораторной) и запросите `/orders/2`. SQL — в
   log сервиса, категория `Microsoft.EntityFrameworkCore.Database.Command`; ответ из cache
   двенадцатой SQL не даёт — смотрите первый запрос заказа. На dashboard откройте trace этого
   `GET`: в нём span запроса к базе.
5. **Сломайте нарочно:** уберите `.Include(o => o.Items)` из `FindAsync`, создайте ещё один заказ
   и запросите его. Посмотрите на `total` и на SQL, затем верните строку.

**Вопрос:** чем сгенерированный SQL для `GET /orders/{number}` отличается от записанного вами:
сколько запросов, какие колонки, откуда `LIMIT` и подзапрос? Где в нём parameter?

**Вопрос (усложнённый):** без `Include` сервис ответил `"total":0` — почему нет ни ошибки, ни
второго запроса? Что изменилось бы при включённом lazy loading на `GET /orders`?

Сборка без предупреждений, коммит — вместе с папкой `Migrations`.

## Дополнительные задания (по желанию)

**То же чтение руками.** Класс `PgOrderStore(NpgsqlDataSource dataSource) : IOrderStore` на голом
ADO.NET, рядом с `EfOrderStore`. Один SQL на оба чтения и сборка заказов из строк — готовые, кроме
двух мест с `...`: номера колонок через `reader.GetOrdinal` (один раз, до цикла) и проверка `null`
для заказа без позиций.

```csharp
private const string SelectOrders = """
    select o.number, o.customer_email, o.customer_name, o.status, i.product, i.quantity, i.price
    from orders o left join order_items i on i.order_number = o.number
    """;

private static async Task<List<Order>> ReadOrdersAsync(NpgsqlCommand command, CancellationToken ct)
{
    var (orders, statuses, current) = (new List<Order>(), new List<OrderStatus>(), 0);
    await using var reader = await command.ExecuteReaderAsync(ct);
    int number = ..., email = ..., name = ..., status = ..., product = ..., quantity = ..., price = ...;
    while (await reader.ReadAsync(ct))
    {
        if (reader.GetInt32(number) != current)
        {
            current = reader.GetInt32(number);
            orders.Add(new Order(new Customer(new Email(reader.GetString(email)), reader.GetString(name))));
            statuses.Add(Enum.Parse<OrderStatus>(reader.GetString(status)));
        }
        if (...)   // у заказа есть позиция
            orders[^1].Add(new OrderItem(reader.GetString(product), reader.GetInt32(quantity),
                new Money(reader.GetDecimal(price))));
    }
    for (var i = 0; i < orders.Count; i++)
        if (statuses[i] != OrderStatus.Created) orders[i].MoveTo(statuses[i]);
    return orders;
}
```

`AllAsync`: connection через `await using`, command с `SelectOrders + " order by o.number, i.id"`,
результат `ReadOrdersAsync`. `FindAsync`: то же с `" where o.number = @number order by i.id"` и
`command.Parameters.AddWithValue("number", number)`; первый заказ или `null`. `AddAsync` бросает
`NotImplementedException`. Зарегистрируйте `AddSingleton<IOrderStore, PgOrderStore>()` вместо
`EfOrderStore`, выполните `curl -i $AUTH` на `/orders` и `/orders/1`, сравните ответы и верните
регистрацию; `PgOrderStore` остаётся в репозитории.
**Вопрос:** `SelectOrders + " where o.number = @number ..."` — это склейка строк; почему это не
инъекция? Сколько раз `GET /orders` ходит в базу на сто заказов — у вас и у `EfOrderStore`?

**Вторая migration.** В lambda `OwnsOne` добавьте `customer.HasIndex(c => c.Email);`, выполните
`dotnet ef migrations add AddOrderCustomerEmailIndex --project Shop.Data`, а до `database update` —
`dotnet ef migrations script --idempotent --project Shop.Data`, и прочитайте скрипт.
**Вопрос:** что он сделает при втором запуске? Почему нельзя было дописать index в `Initial`?

## Как проходит приёмка

Принимающий выполняет `curl` на ваши маршруты, смотрит с вами SQL в log и файл migration и может
попросить изменить одну строку — зарегистрировать `EfOrderStore` как singleton или убрать
`UseSnakeCaseNamingConvention()` из регистрации — и объяснить, что сломалось.
