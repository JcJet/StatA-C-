# StatA

StatA — экспериментальное WPF-приложение для исследования статистического арбитража. Оно позволяет формировать пары и корзины инструментов, строить графики спреда, оценивать стационарность и настраивать стратегии. Рыночные данные, эмуляцию и работу с заявками обеспечивает StockSharp.

## Сборка и запуск

Нужны Windows, SDK .NET 10 и доступ к NuGet. Приложение запускается на .NET Framework 4.8 или 4.8.1. При первой сборке NuGet восстановит StockSharp 4.3.28, R.NET 1.7.0 и их зависимости. [Скачать SDK .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)

В VS Code откройте корень репозитория и установите рекомендованное расширение C#. **Ctrl+Shift+B** собирает Debug x64, **F5** запускает его под отладчиком. [Расширение C# от Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)

Из PowerShell можно выполнить те же шаги.

```powershell
dotnet build StatA.sln -p:Platform=x64
dotnet build StatA.sln -c Release -p:Platform=x64
Push-Location .\StatA\bin\x64\Debug\net48
try {
    .\StatA.exe
} finally {
    Pop-Location
}
```

Для сборки Any CPU достаточно команды `dotnet build StatA.sln`.

## Данные и зависимости

- Главное окно, график и окна стратегий и скоринга можно открыть без подключения. Для расчёта спреда и теста стационарности нужен установленный R той же разрядности, что и процесс StatA. Индикатор стационарности загружает пакет `tseries`. [R.NET 1.7.0 на NuGet](https://www.nuget.org/packages/R.NET/1.7.0)
- StockSharp хранит локальное хранилище в `Data/`, настройки коннектора и эмуляции в `connection.xml` и `connectionEmu.xml`, а журнал в `ConnectionLog.log`. Пути отсчитываются от рабочего каталога. При переносе предыдущей установки скопируйте нужные данные и настройки в рабочий каталог новой сборки.
- Для Transaq требуется отдельный `txmlconnector.dll` подходящей разрядности. Укажите путь к нему в настройках адаптера StockSharp или поместите его рядом с EXE.

## Код

| Каталог | Назначение |
| --- | --- |
| [StatA/Classes](StatA/Classes) | Загрузка истории, корзины, индикаторы спреда и стационарности |
| [StatA/Strategies](StatA/Strategies) | Стратегии арбитража и пример со скользящей средней |
| [StatA/Windows](StatA/Windows) | Графики, скоринг, инструменты, стратегии и торговые окна |
