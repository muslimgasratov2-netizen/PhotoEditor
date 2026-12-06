# Мини-фотошоп — Avalonia + MVVM

Запуск: `dotnet run` (нужен .NET 8 SDK). Пакеты подтянутся из NuGet.

Структура:
- Models/      — Adjustments, ToolInfo, Preset, FrameItem
- Services/    — ImageDocument (пиксели, история, рисование), ImageFilters, GifEncoder, BitmapConvert, IDialogService
- ViewModels/  — MainViewModel (CommunityToolkit.Mvvm: ObservableProperty, RelayCommand)
- Views/       — MainWindow.axaml (+ code-behind только для событий указателя)

Возможности: кисть, ластик, заливка, пипетка, текст, линия, рамка, овал, градиент, обрезка;
яркость/контраст/насыщенность/оттенок/размытие/ч-б/сепия, фильтры, поворот/отражение,
размер изображения, резкость, отмена (Ctrl+Z), масштаб (Ctrl+колесо),
панель анимации (кадры, задержки, просмотр, сохранение GIF), сохранение PNG/JPG/WebP,
повтор действия (Ctrl+Y), мягкая кисть (жёсткость), гистограмма, эффекты (автоконтраст, пикселизация,
виньетка, шум, контуры, тиснение), открытие файла перетаскиванием в окно.
