# Примеры для веба

Подставь токены продукта. Для перехода между выпуклым и вдавленным состояниями сохраняй четыре позиции в списке теней. У каждой позиции признак inset постоянен. Иначе браузер может переключить весь список скачком.

```css
.soft {
  --surface: #e7ecea;
  --ink: #233631;
  --caption: #53645f;
  --focus: #005f54;
  --light: rgb(255 255 255 / .92);
  --shade: rgb(45 65 58 / .20);
  --up: 4px;
  --in: 0px;
  color: var(--ink);
  background: var(--surface);
  border: 0;
  border-radius: 16px;
  --relief:
    calc(-1 * var(--up)) calc(-1 * var(--up)) calc(2 * var(--up)) var(--light),
    var(--up) var(--up) calc(2 * var(--up)) var(--shade),
    inset var(--in) var(--in) calc(2 * var(--in)) var(--shade),
    inset calc(-1 * var(--in)) calc(-1 * var(--in)) calc(2 * var(--in)) var(--light);
  box-shadow: var(--relief), 0 0 0 0 transparent;
  transition: box-shadow 150ms ease-out;
}
.soft:is(:enabled:active, [aria-pressed="true"], .well) {
  --up: 0px;
  --in: 3px;
}
/* Только для контролов с собственной отрисовкой и откликом. */
.soft:is(button, input[type="text"], input[type="password"], input[type="email"], textarea) {
  appearance: none;
  -webkit-tap-highlight-color: transparent;
}
.soft:focus-visible {
  outline: none;
  box-shadow: var(--relief);
  background-image: radial-gradient(circle at 50% calc(100% - 4px),
    var(--focus) 2px, transparent 3px);
}
.soft .caption { color: var(--caption); font-weight: 400; font-size: .875rem; }
.soft .field { display: grid; gap: 6px; }
.soft .fields { display: grid; gap: 16px; }
[data-theme="dark"] .soft {
  --surface: #252b30;
  --ink: #f0f5f4;
  --caption: #adbcb7;
  --focus: #82edda;
  --light: rgb(255 255 255 / .085);
  --shade: rgb(0 0 0 / .44);
}
.track { position: relative; isolation: isolate; }
.track > .indicator {
  position: absolute;
  inset: 0 auto 0 0;
  pointer-events: none;
  z-index: -1;
  background: var(--surface);
  box-shadow: -2px -2px 5px var(--light), 2px 2px 5px var(--shade);
  border-radius: inherit;
  transform: translateX(var(--x));
  width: var(--w);
  transition: transform 220ms cubic-bezier(.2,.75,.25,1), width 220ms ease-out;
}
.track [aria-selected="true"] { font-weight: 600; }
@media (prefers-reduced-motion: reduce) {
  .soft, .track > .indicator { transition: none; }
}
@media (forced-colors: active) {
  .soft { border: 1px solid ButtonText; }
  .soft:focus-visible { outline: 3px solid Highlight; outline-offset: 3px; }
  .track [aria-selected="true"], .soft[aria-pressed="true"] {
    border-bottom: 3px solid Highlight;
  }
}
```

Для вкладок используй .track на контейнере .soft.well, прозрачные кнопки и один декоративный .indicator с aria-hidden="true". Когда вкладки разной ширины, измеряй фактические границы. Здесь кнопка — прямой потомок дорожки. Пересчитай после загрузки шрифта, изменения ширины и выбора. Первую установку позиции выполни до включения переходов.

```js
function alignIndicator(track, selected) {
  const bar = track.querySelector('.indicator')
  bar.style.setProperty('--x', selected.offsetLeft + 'px')
  bar.style.setProperty('--w', selected.offsetWidth + 'px')
}
```

Для раскрытия из кнопки измеряй видимую панель в конечной раскладке до применения трансформаций. Используй координаты viewport для обеих сторон. Сохрани точку на pointerdown, очисти при отмене и после использования. Для клавиатуры передай null.

```js
function setOrigin(panel, trigger, point) {
  const source = trigger.getBoundingClientRect()
  const target = panel.getBoundingClientRect()
  const x = point?.clientX ?? source.left + source.width / 2
  const y = point?.clientY ?? source.top + source.height / 2
  panel.style.transformOrigin = (x - target.left) + 'px ' + (y - target.top) + 'px'
}
```

Для короткого раскрытия используй этот центр с масштабом 0.96 → 1. Для удалённой панели начни с контура в точке нажатия или границах кнопки, затем перемести его в конечное положение. Не масштабируй текст вместе с оболочкой. При reduced motion пропусти промежуточные кадры.


## Круговая смена палитры

Для двух тем используй, например, такую разметку. Свяжи aria-checked с фактической тёмной темой. Скрой рисунок ручки от скринридера. Нативная кнопка с ролью switch обрабатывает пробел и Enter через click, не дублируй переключение на keydown.

```html
<button type="button" role="switch" aria-label="Тёмная тема"
        aria-checked="false" class="theme">
  <span class="soft well rail" aria-hidden="true"><span class="soft thumb"></span></span>
</button>
```

```css
.theme {
  display: grid; place-items: center; width: 54px; height: 44px;
  padding: 0; border: 0; background: transparent; cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}
.theme .rail.soft.well {
  display: block; box-sizing: border-box; width: 48px; height: 24px;
  padding: 3px; border-radius: 12px; --in: 2px;
}
.theme:focus-visible { outline: none; }
.theme:focus-visible .rail { position: relative; }
.theme:focus-visible .rail::after {
  content: ""; position: absolute; bottom: -7px; left: 16px;
  width: 16px; height: 3px; background: currentColor; border-radius: 3px;
}
@media (forced-colors: active) {
  .theme:focus-visible { outline: 2px solid Highlight; }
}
.theme .thumb {
  display: block; width: 18px; height: 18px; --up: 1.5px; border-radius: 50%;
  transition: transform 220ms ease-out;
}
.theme[aria-checked="true"] .thumb { transform: translateX(24px); }
@media (prefers-reduced-motion: reduce) {
  .theme .thumb { transition: none; }
}
```

Для волны наложи новое состояние поверх старого. Расчёт ниже принимает границы покрываемой области и инициатора в координатах viewport. Для активации клавиатурой передай null. Радиус до самого дальнего угла учитывает и нажатие у края. Мягкая кромка целиком выходит за пределы области к концу движения.

```js
function revealMask(area, trigger, point, progress) {
  const x = (point?.clientX ?? trigger.left + trigger.width / 2) - area.left
  const y = (point?.clientY ?? trigger.top + trigger.height / 2) - area.top
  const far = Math.hypot(Math.max(x, area.width - x), Math.max(y, area.height - y))
  const feather = Math.min(28, far * 0.08)
  const outer = (far + feather) * Math.max(0, Math.min(1, progress))
  return `radial-gradient(circle at ${x}px ${y}px, black ${outer - feather}px, transparent ${outer}px)`
}
```

Передавай в mask-image нового слоя результат для прогресса от 0 до 1 с плавным замедлением за 320–480 мс. Для снимка старой темы поверх уже обновлённой страницы инвертируй маску, поменяв black и transparent местами. Отключи стандартное перекрёстное затухание и независимые переходы цветов на время волны. Держи движущуюся ручку вне статического снимка. Декоративные слои исключи из фокуса, дерева доступности и обработки нажатий. По завершении, отмене или смене маршрута убери временные слои. При новом выборе прерви прошлый эффект с сохранением текущего вида. При reduced motion сразу примени итоговую палитру.

Метка фокуса в примере занимает нижние 7 px контрола. Зарезервируй под неё место. Если компонент использует фоновый рисунок, вынеси метку на отдельный слой. Для кнопок вкладок также предусмотри собственный видимый фокус.


При копировании экрана объявляй составные переменные теней на самом слое темы. Если --lift и --well вычислены только на :root, старая копия может получить белые тени новой светлой темы и вспыхнуть вокруг кнопок. В середине волны сравни вычисленный box-shadow старого слоя с исходным в обоих направлениях. Удали дубли id из копии и ограничь поиск полей живой формой.
