# ProductManagement.API: старт Модуля 10

Стан проєкту після Модуля 9. Репозиторію ще немає: `ProductService` і `ProductCreateValidator` самі працюють з `AppDbContext`.

## Запуск

Потрібні .NET 11 SDK, SQL Server LocalDB і `dotnet-ef` (`dotnet tool install --global dotnet-ef`).

```
dotnet restore
dotnet ef migrations add Initial
dotnet ef database update
dotnet run
```

Перевірка: запити у файлі `requests.http`. Останній (`/api/lifetimes`) запрацює після завдання 3.

База називається `ProductManagementDb_M10`, тож ваша попередня база не зміниться.

**Mac / Linux:** у `appsettings.json` замініть рядок підключення на свій контейнер Docker:

```
Server=localhost,1433;Database=ProductManagementDb_M10;User Id=sa;Password=ВАШ_ПАРОЛЬ;TrustServerCertificate=True
```

## Git

Репозиторій створіть у папці `Module10-Starter`, **над** проєктом: у Модулі 11 поруч з'явиться проєкт із тестами. З папки `ProductManagement.API`:

```
cd ..
git init -b main
git add .
git commit -m "start of module 10"
git switch -c classwork/m10-layers
```

## Чого тут немає

Завдання Модуля 9, які на парі не набирали: стиснення, тайм-аути, `X-Api-Key`. Для Модуля 10 вони не потрібні.
