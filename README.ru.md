<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">DinoGame</h1>
<p align="center">Русскоязычный раннер для Windows с прыжками через кактусы и локальной таблицей рекордов.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия MIT на авторский код"></a>
  <img src="https://img.shields.io/badge/.NET-7-512BD4?style=flat-square" alt=".NET 7">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="#быстрый-старт">Быстрый старт</a> · <a href="#как-играть">Как играть</a></p>

<p align="center"><img src="docs/assets/screenshots/gameplay.png" width="400" alt="Динозаврик перепрыгивает через кактус, текущий счёт виден в правом верхнем углу"></p>

*Прыжок во время забега.*

## О проекте

DinoGame создан в 2023 году в рамках практики. Выберите ник и продержитесь как можно дольше. Кактус появляется снова, а игра по ходу забега ускоряется.

## Возможности

- Прыжок клавишами **Пробел**, **W** или **↑**. Новый прыжок возможен после приземления.
- Кактус возвращается на случайном расстоянии. Очки начисляются за время в забеге. Чем выше скорость, тем быстрее растёт счёт.
- Столкновение завершает забег. При возврате в меню игра сохраняет первый результат для ника или обновляет рекорд, если новый результат выше.
- Таблица показывает лучшие результаты всех игроков в этой копии игры, от большего к меньшему.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,sqlite&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,sqlite&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,sqlite&amp;theme=light" alt="C#, .NET 7 с Windows Presentation Foundation (WPF) и SQLite с EF Core">
</picture>

## Скриншоты

<p align="center"><img src="docs/assets/screenshots/leaderboard.png" width="400" alt="Локальная таблица результатов с двумя вымышленными никами в порядке убывания рекордов"></p>

*Локальная таблица рекордов после трёх демонстрационных забегов с двумя никами.*

## Быстрый старт

Понадобятся Windows, Git и [.NET 7 SDK для Windows](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) со средой выполнения Windows Desktop Runtime. Microsoft завершила поддержку .NET 7. При сборке пакеты загружаются из NuGet.

Клонируйте репозиторий, соберите и запустите игру в PowerShell.

```powershell
git clone https://github.com/Pikatoise/DinoGame.git
cd DinoGame
dotnet build .\DinoGame.sln -c Release
$gameDir = '.\DinoGame\bin\Release\net7.0-windows'
if (-not (Test-Path (Join-Path $gameDir 'gamedb'))) {
    Copy-Item .\DinoGame\gamedb -Destination $gameDir
}
Push-Location $gameDir
.\DinoGame.exe
Pop-Location
```

Игра откроет главное меню на русском языке. Она читает и записывает файл `gamedb` в рабочей папке. Запускайте игру из папки сборки, как в примере, чтобы она использовала локальную базу с готовой таблицей.

## Как играть

1. Нажмите **Играть**, введите ник, например `demo-dino`, и нажмите **Начать**.
2. Когда кактус приблизится, нажмите **Пробел**, **W** или **↑**, чтобы перепрыгнуть его.
3. После столкновения нажмите кнопку со стрелкой на экране **GAME OVER**, чтобы вернуться в меню и сохранить результат. Откройте **Результаты**, чтобы посмотреть рекорд, или сыграйте ещё раз под тем же ником, чтобы его улучшить.

## Лицензия

- Авторский исходный код проекта распространяется по [лицензии MIT](LICENSE).
- Шрифт Monocraft v3.0 авторства Идриса Хассана распространяется по лицензии SIL Open Font License 1.1. [Лицензия шрифта](THIRD-PARTY-NOTICES.md) · [Релиз шрифта](https://github.com/IdreesInc/Monocraft/releases/tag/v3.0)
- В репозитории не указаны источники и условия повторного использования графики, включая спрайты динозаврика и кактуса, землю, фон и значок. Динозаврик и кактус похожи на [спрайты офлайн-игры Chromium](https://github.com/chromium/chromium/blob/main/components/neterror/resources/images/default_200_percent/offline/200-offline-sprite.png). Перед распространением графики или скриншотов с ней уточните её происхождение и условия использования.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
