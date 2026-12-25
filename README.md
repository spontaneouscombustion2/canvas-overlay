# Canvas Overlay (Fabric, Minecraft 26.3)

Автор: **xolodniy**.

Мод предназначен для игроков **VanillaBox** (`vanilla-box.ru`). Помогает рисовать на холсте: рисует **сетку 32×32** (обводку пикселей) поверх холста — сущности `minecraft:interaction`.
Оверлей видит только владелец клиента; сервер и другие игроки его не видят.

## Управление

- **K** (переназначается в «Настройки → Управление → Canvas Overlay») — включить/выключить сетку на холсте, на который смотрит прицел.
- Повторное нажатие, глядя на тот же холст, выключает сетку. Нажатие, когда прицел не на холсте, тоже выключает активную сетку.

## Настройки

Создаются при первом запуске в папке игры: `config/canvasoverlay/config.json`.

```json
{
  "scaleX": 1.0,
  "scaleY": 1.0,
  "offsetRight": 0.0,
  "offsetUp": 0.0,
  "normalOffset": 0.02,
  "yawOffset": 0.0,
  "orientation": "entity",
  "lineColor": "#B0000000",
  "lineThickness": 0.08
}
```

- `orientation`: `"entity"` — плоскость по повороту interaction-сущности; `"billboard"` — всегда лицом к игроку.
- `lineColor` — цвет линий в формате `#AARRGGBB` или `#RRGGBB` (по умолчанию полупрозрачный чёрный).
- `lineThickness` — толщина линий как доля размера одной клетки (0.08 = 8%).
- `normalOffset` — сдвиг от плоскости холста к игроку (чтобы не мерцала глубина).
- `offsetRight`, `offsetUp` — сдвиг сетки по плоскости холста в блоках.
- `scaleX`, `scaleY` — масштаб по ширине/высоте относительно размеров interaction-сущности.
- `yawOffset` — доворот в градусах.

Конфиг перечитывается при каждом включении сетки клавишей K.

## Сборка

Нужна Java 25. В Windows с JDK из PrismLauncher:

```bat
set JAVA_HOME=%APPDATA%\PrismLauncher\java\java-runtime-epsilon
gradlew.bat build
```

Готовый jar: `build/libs/canvas-overlay-1.0.0.jar`.
