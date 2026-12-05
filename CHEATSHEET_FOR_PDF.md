---
title: "Оно тебе надо — шпаргалка к опросу"
author: "Подготовка по коду: index.html + style.css"
geometry: "a4paper, margin=12mm"
fontsize: 9pt
mainfont: "DejaVu Sans"
sansfont: "DejaVu Sans"
monofont: "DejaVu Sans Mono"
header-includes:
  - \setlength{\parindent}{0pt}
  - \setlength{\tabcolsep}{4pt}
  - \renewcommand{\arraystretch}{1.05}
---

# 1. Три CSS-файла: что где лежит

| Файл | Роль | Главное |
|---|---|---|
| `fonts/fonts.css` | Объявляет шрифт Raleway | 2 `@font-face`: `normal` и `bold`; `woff2 → woff` как fallback; `font-display:swap`. Файл от Яндекса, но **ты его подключил** — до этого шрифт не работал |
| `styles/global.css` | База для всех тегов | `box-sizing:border-box`; сброс `margin/padding`; `a{color:inherit}`; `img{width:100%}`; `body{min-width:1100px; max-width:1440px; margin:auto}`; `html{scroll-behavior:smooth}`. **Удалён `button{font:inherit}` — недочёт** |
| `styles/style.css` | Вся вёрстка страницы | 290 строк, 39 свойств, BEM-классы, grid/flex, `overlay`, заголовок с `letter-spacing` |

Порядок `<link>` в `index.html`: **fonts → global → style**. Так шрифт объявлен раньше, база раньше компонентов, а компоненты переопределяют базу по каскаду.

---

# 2. Все свойства из `style.css` (кратко и по-простому)

| Свойство | Простыми словами (точно) | Пример | Где |
|---|---|---|---|
| `display` | Стеллаж (`grid`), верёвка (`flex`), кирпич (`block`) | `grid`, `flex`, `block` | все блоки |
| `grid-template-columns` | Куски пирога: `3fr 1fr 3fr`; `repeat(3,1fr)` — три равные | `3fr 1fr 3fr` | header, lots, about, footer |
| `grid-column-start` | Начать со 2-й колонки | `2` | `.about__column` |
| `grid-column-end` | Закончить перед 4-й → заняты 2-я и 3-я | `4` | `.about__column` |
| `flex-direction` | Поставить стопкой сверху вниз | `column` | cover, card, about__text |
| `justify-content` | Прижать к правому краю | `end` | `.cover__description` |
| `align-items` | Выровнять по центру по высоте | `center` | header, cover__description |
| `justify-self` | Сдвинуть один предмет внутри ячейки | `center`, `end` | лого, адрес, меню, соцсети |
| `position` | Точка отсчёта (`relative`) / прибитый слой (`absolute`) | `relative`, `absolute` | cover, card, overlay |
| `inset` | Растянуть со всех сторон: ноль | `0` | `.overlay` |
| `z-index` | Номер этажа: 1 выше 0 | `0`, `1` | overlay / текст |
| `width` | Ширина; `100%` = как у родителя | `148px`, `100%` | лого, иконки, круг |
| `height` | Высота | `105px`, `240px` | лого, круг, иконки |
| `min-height` | Не ниже 450, но можно вырасти | `450px` | `.card` |
| `max-width` | Шире 240 не растягивать | `240px` | `.address` |
| `padding` | Подушка внутри коробки | `50px 40px` | почти везде |
| `padding-left` | Только левая подушка | `40px` | `.lots__look-more-link` |
| `padding-top` | Только верхняя подушка | `30px` | `.lots__look-more-link` |
| `margin` | Зазор снаружи коробки | `115px 0` | `.cover__title` |
| `gap` | Промежуток между детьми, без margin'ов | `25px`, `48px` | сетки и flex |
| `font-size` | Размер букв | `100px`, `20px` | заголовки и текст |
| `font-weight` | Жирность; 400 = обычная | `400` | описание, кнопка |
| `line-height` | Расстояние между строками | `120%`, `115px` | заголовки, адрес |
| `letter-spacing` | Между буквами | `60px`, `0` | заголовок обложки |
| `word-spacing` | Между словами | `18px` | description-text |
| `text-transform` | Капслок на экране, файл не меняется | `uppercase` | заголовки, кнопка |
| `text-align` | Прижать текст | `center`, `right` | строки заголовка, меню |
| `color` | Цвет букв | `white` | cover, card, кнопка |
| `text-decoration` | Стереть подчёркивание | `none` | active-ссылки |
| `text-decoration-line` | Линия под текстом | `underline` | `.card__title` |
| `text-decoration-thickness` | Тонкая линия | `1px` | ссылки |
| `text-underline-offset` | Линия чуть ниже букв | `3.5px` | ссылки |
| `background` | Картинка/цвет под текстом; `center/cover` | `url(...) center / cover` | обложка, карточки |
| `background-color` | Залить одним цветом | `black` | `.about__logo` |
| `border` | Рамка | `1px solid white` | кнопка, круг |
| `border-radius` | Скруглить; `50%` из квадрата = круг | `50%` | `.about__logo` |
| `opacity` | Полупрозрачность | `0.6` | `.overlay` |
| `cursor` | Курсор-указка при наведении | `pointer` | `.bet-button:hover` |
| `list-style` | Маркер списка или `none` | `circle`, `none` | меню, лоты, соцсети |

**Сокращения, которые надо помнить:** `padding` = верх/право/низ/лево; `border` = толщина/стиль/цвет; `background: url(...) center / cover` = картинка + позиция + размер; `grid-column:2/4` = start 2, end 4; `inset:0` = top/right/bottom/left:0. `box-sizing:border-box` из `global.css` считает padding **внутри** ширины.

---

# 3. Супер-коротко: если забыл термин

- `grid` — стеллаж, `flex` — верёвка с бусинами.
- `fr` — куски пирога; `1fr 1fr 1fr` — три равные части.
- `relative` — точка отсчёта, `absolute` — картинка, к ней приклеенная.
- `z-index` — этаж: больше = сверху.
- `padding` — подушка внутри коробки, `margin` — зазор между коробками.
- `box-sizing:border-box` — коробка считается вместе с подушкой: 240 − 46·2 = 148.
- `gap` — расстояние между бусинами.
- `text-transform:uppercase` — капслок: в HTML «Лоты», на экране «ЛОТЫ».

---

# 4. `index.html` по блокам

```text
html[lang=ru]
├─ head: charset / X-UA-Compatible / viewport, title, 3 × link
└─ body
   ├─ header: nav → ul/li/a, a.header__logo, address.address
   ├─ main: section.cover, section#lots.lots, section#about.about
   └─ footer: address.address, nav → ul/li/a, ul.footer__social-list
```

| Блок | Строки | Что важно |
|---|---|---|
| `<head>` | 1–11 | `<meta charset>`, `<meta viewport>`; три `<link>` в порядке fonts → global → style. Шрифт был в папке, но не подключался |
| `<header>` | 13–39 | `nav` + `ul/li`; `href="#/ #lots / #about"`; активная ссылка = два класса; логотип `logo-black.svg` без `href`; `address` с `tel:` и `mailto:` |
| `<main>` + `.cover` | 40–63 | один `<main>`; `overlay`; `h1` из трёх `<span>` с разным выравниванием; `letter-spacing:60px` и обнуление у последней «о»; кнопка без `type` и без JS |
| `#lots` | 64–118 | `h2`; `ul` из трёх `<li>`; в каждом `<a href="#">` → `<article class="card card_type_*">` → overlay + `h3` + `p`; ссылка «посмотреть больше» |
| `#about` | 119–148 | чёрный круг `.about__logo`, белый `logo-white.svg`, отступы `63px 46px` дают ровно `148×114`; текст в `grid-column:2/4`; два `<p>` с `gap:25px` |
| `<footer>` | 150–200 | адрес повторяется; меню по центру; иконки `yt/vk/pinterest.svg` с `alt`; соцссылки снова без `href` |

## Вопросы-ответы

| Вопрос | Ответ |
|---|---|
| Сколько `h1`? | Один. `h2` у секций, `h3` у карточек |
| Почему `ul/li`? | Меню и лоты — списки однотипных элементов |
| Почему `<article>` внутри `<a>`? | Чтобы кликабельной была вся карточка |
| Что даёт `href="#"`? | Переход наверх; отдельной страницы лота нет |
| Почему заголовок на span'ах? | Три строки с разным выравниванием при одном `h1` |
| Где написано «ЗАГЛАВНЫМИ»? | Нигде — это `text-transform` в CSS |
| Что с кнопкой? | Нет `type="button"`, нет обработчика |
| Что изменилось? | Был пустой `<body>`; добавлены 3 `<link>` и вся разметка |

## Слабые места (назови сам)

1. Удалён `button{font:inherit}` — кнопка может быть системным шрифтом.
2. `<a>` без `href` у логотипа и соцсетей.
3. `<button>` без `type` и без JS.
4. `.card-link` без `display:block`.
5. Нет адаптива: макет 1100–1440 px.
