# Подготовка к опросу по проекту «Оно тебе надо»

## 0. Как устроен репозиторий (важно знать)

| Что | Где | Коммит |
|---|---|---|
| Исходная версия Яндекса | папка `ono-tebe-nado-ad-c48fd4a023f4351aa462c5739d7f41e2208151d3/` | `c48fd4a Initial commit` |
| Твоя/итоговая версия | корень проекта | `2b979cb first` |
| Проверки | `.github/workflows/tests.yml` | `Yandex-Practicum/test-project-action@v1` |

Совпадение хеша в имени папки с хешем первого коммита — не случайность: это копия стартового состояния.

**Актуально на декабрь:** после `2b979cb` были коммиты `4665837` (Autotests) и `12692d8` (`Надеюсь последняя`), а затем правка по макету Figma: карточки снова в grid по три в ряд, высота 596 px, горизонтальные отступы `.lots`/`.about` — 24 px, `.about` — три колонки с текстом во 2–3-й, фон второй карточки взят из `photo.jpg`. Ниже часть значений описана для 상태 `2b979cb` — на опросе ориентируйся на текущий `HEAD`.

**Стартовое состояние:**
- `index.html`: готовый `<head>`, но `<body></body>` пустой;
- `styles/global.css`: базовый сброс, `body { width: 1100px; margin: 0 auto; font-family: Raleway, sans-serif; }`, `button { font: inherit; }`;
- `styles/style.css`: одна строка `/* место для вашего кода */`;
- `fonts/` и `images/` уже лежали в репозитории, но `fonts.css` нигде не подключался;
- никакого JS в проекте нет и не планировалось.

**Что добавлено в `2b979cb` (итог diff):**
- `README.md` — ссылка на GitHub;
- `index.html` — +194 строки разметки и 3 `<link>` в `<head>`;
- `styles/global.css` — `html { scroll-behavior: smooth; }`, `body` стал `min-width:1100px; max-width:1440px; margin:auto`, удалён `button { font: inherit; }`;
- `styles/style.css` — 290 строк стилей вместо комментария.

Итого: **491 добавленная строка, 8 удалённых** (включая README).

**Как проверялось:** `.github/workflows/tests.yml` срабатывает на push во все ветки и теги, сначала проверяет, что репозиторий публичный (`if: github.event.repository.private` → `exit 1`), затем запускает `Yandex-Practicum/test-project-action@v1`. То есть тесты — не локальные юниты, а проверка вёрстки в CI (селекторы/геометрия/скриншоты). Про внутреннее устройство образа экшена достоверно ничего не известно — на опросе достаточно сказать, что проверку запускает экшен Практикума.

---

## 1. Архитектура и порядок подключения стилей

```html
<link rel="stylesheet" href="fonts/fonts.css" />
<link rel="stylesheet" href="styles/global.css" />
<link rel="stylesheet" href="styles/style.css" />
```

Порядок не случаен — это **каскад**:
1. `fonts.css` объявляет `@font-face` (шрифт должен быть объявлен до использования);
2. `global.css` — сброс и базовые правила для всех тегов;
3. `style.css` — компоненты/блоки, переопределяет базу при равной специфичности.

`fonts.css` (не менялся):
- два `@font-face` для `Raleway` (`normal` и `bold`);
- в `src` сначала `woff2`, потом `woff` — fallback для старых браузеров;
- `font-display: swap` — текст сразу показывается системным шрифтом, а затем подменяется на Raleway (нет «невидимого текста» / FOIT, но возможен FOUT).

`global.css` (изменения):
- `*, *::before, *::after { box-sizing: border-box; }` — padding и border считаются **внутри** заданной ширины/высоты. Критично для сеток и для `.about__logo-image`, где `width:100%` + padding;
- сброс `margin/padding` у `h1..h6, p, ul, ol, li, blockquote` — убираем дефолтные отступы браузера;
- `a { color: inherit; }` — ссылки не становятся синими, цвет наследуется от родителя;
- `img { width: 100%; }` — «резиновые» изображения; локально переопределяется (148px, 48px);
- `html { scroll-behavior: smooth; }` — плавная прокрутка к якорям `#lots`, `#about`;
- `body { min-width:1100px; max-width:1440px; margin:auto; }` — макет живет в диапазоне 1100–1440 px, центрируется при широком экране, а на узком не «разъезжается», а даёт горизонтальный скролл.

---

## 2. HTML: семантика и BEM

### Структура документа

```
header.header
  nav.header__menu → ul.header__links-list → li > a.header__link
  a.header__logo > img.header__logo-image
  address.address.header__address
main
  section.cover         (h1.cover__title, .cover__description, button.bet-button, .overlay)
  section#lots.lots     (h2, ul.lots__card-list → li > a.card-link > article.card > .overlay/h3/p, a.lots__look-more-link)
  section#about.about   (.about__logo > img, .about__column > h2 + .about__text)
footer.footer
  address.address
  nav.footer__menu → ul.footer__menu-list
  ul.footer__social-list → li > a > img
```

**Почему такие теги:**
- `header`, `main`, `footer` — семантические « landmarks» для скринридеров и поисковиков;
- `nav` — навигация, `ul/li` — список ссылок;
- `section` с `id="lots"` / `id="about"` — цели якорей из меню;
- `article` для лота — законченный самостоятельный блок контента;
- ровно один `h1` (заголовок страницы), `h2` для секций, `h3` для карточек — иерархия заголовков;
- `address` — контактная информация (телефон, e-mail, адрес);
- `tel:+99995555555` и `mailto:info@sobaka.ge` — кликабельные ссылки для звонка/письма;
- `alt` у картинок: «Оно тебе надо», «Текст 'Оно тебе надо' в прямоугольнике», YouTube / ВКонтакте / Pinterest;
- `<html lang="ru">` и `<meta name="viewport">` — язык и корректный рендер на разных устройствах.

### BEM

Именование `block__element_modifier`:
- блок: `header`, `cover`, `lots`, `card`, `about`, `footer`, `overlay`, `address`;
- элемент: `header__link`, `cover__title`, `lots__card-list`, `card__text`, `footer__social-icon`;
- модификатор: `header__link_active`, `footer__menu-link_active`, `card_type_film`, `card_type_book`, `card_type_picture`, `aligned-text_center`, `aligned-text_right`, `letter-spacing-extended`, `no-letter-spacing`.

Плюсы: композиция не зависит от вложенности, низкая специфичность (почти всегда один класс), легко переиспользовать `overlay` в обложке и карточках.

---

## 3. CSS по блокам — что и зачем

### Header (`index.html:13–39`, `style.css:1–43`)

- `.header { display:grid; grid-template-columns:1fr max-content 1fr; align-items:center; gap:40px; padding:92px 50px; }` (в первом коммите было `3fr 1fr 3fr` и `gap:10px`)
  - три колонки: меню | логотип | контакты; `fr` — доли свободного места, поэтому логотип (1fr) уже боковых;
  - `align-items: center` — вертикальное выравнивание всех колонок;
  - `gap` — отступ между колонками без margin'ов;
- `.header__links-list { display:flex; gap:32px; list-style:circle; text-transform:lowercase; }`
  - пункты меню в строку; маркер `circle` у всех, кроме первого;
- `.header__links-list-item:first-of-type { list-style:none; }` — `first-of-type` вместо `first-child` работает с `li` внутри `ul`;
- `.header__link { text-decoration-thickness:1px; text-underline-offset:3.5px; }` — тонкое подчёркивание с отступом от текста;
- `.header__link_active { text-decoration:none; }` — активная ссылка без подчёркивания. **Важно:** специфичность у `.header__link` и `.header__link_active` одинаковая (0,1,0), поэтому побеждает правило, идущее позже в файле — поэтому `_active` записан после;
- `.header__logo { justify-self:center; }`, `.header__address { justify-self:end; }` — выравнивание внутри grid-ячеек;
- `.header__logo-image { width:148px; height:105px; }` — локальное переопределение `img { width:100% }`.

### Cover (`index.html:41–63`, `style.css:45–97`)

- `.cover { position:relative; padding:50px; color:white; background:url(../images/cover.jpg) center / cover; }`
  - `position:relative` — опорный контейнер для абсолютного `.overlay`;
  - `background` — shorthand: картинка, позиция `center`, размер `cover` (заполнить блок, сохранить пропорции, лишнее обрезать);
- `.overlay { position:absolute; inset:0; z-index:0; width:100%; height:100%; opacity:0.6; background:rgba(0,0,0); }`
  - `inset:0` = `top/right/bottom/left: 0` — растянуть на весь родитель;
  - `z-index:0` у подложки и `z-index:1` у текста → текст всегда над затемнением;
  - `z-index` работает только у позиционированных элементов — поэтому у `.cover__title` и `.cover__description` тоже стоит `position:relative`;
  - класс `overlay` переиспользуется в обложке и в каждой карточке (DRY);
- `.cover__title { display:flex; flex-direction:column; gap:10px; margin:115px 0; font-size:100px; line-height:115px; letter-spacing:30px; text-transform:uppercase; }`
  - три строки заголовка — три `<span>`, каждый `display:block`; выравнивание: `.aligned-text` (влево), `_center`, `_right`;
  - трюк с межбуквенным интервалом: базовые 30px, внутренние части `.no`/`бе`/`н` получают `letter-spacing:60px` через `.letter-spacing-extended`, а последняя «о» — `.no-letter-spacing { letter-spacing:0 }`, чтобы правый край строки не уехал;
- `.cover__description { display:flex; justify-content:end; align-items:center; gap:78px; padding-top:10px; text-transform:uppercase; }` — подпись и кнопка прижаты к правому краю;
- `.cover__description-text { font-size:22px; line-height:30px; word-spacing:18px; }` — `word-spacing` имитирует разреженный текст макета (не путать с `letter-spacing`);
- `.bet-button { border:1px solid white; padding:12px 32px; color:white; font-size:22px; background:transparent; text-transform:uppercase; }` — прозрачная кнопка с белой рамкой;
- `:hover { cursor:pointer; }` — курсор-указатель.

### Lots (`index.html:64–118`, `style.css:99–164`)

- `.lots { padding:180px 50px 90px; }`;
- `.lots__heading { padding:0 40px 27px; font-size:40px; text-transform:uppercase; }` — левый отступ 40px совпадает с отступом текста внутри карточки;
- `.lots__card-list { display:grid; grid-template-columns:repeat(3,1fr); gap:25px; list-style:none; }` — три равные колонки,`:repeat(3,1fr)` = `1fr 1fr 1fr`;
- `.card { position:relative; display:flex; flex-direction:column; justify-content:space-between; min-height:596px; padding:50px 40px; color:white; }` (596 px — высота карточки по макету Figma)
  - `flex-direction:column` + `justify-content:space-between` — заголовок сверху, описание снизу, свободное место между ними;
  - `min-height`, а не `height`: карточка может вырасти, если текста много;
- `.card__title` / `.card__text` — `position:relative; z-index:1`, чтобы быть поверх `.overlay`;
- `.card_type_film|book|picture` — модификаторы задают фоновую картинку через `url(...) center / cover`;
- `<a href="#" class="card-link">` оборачивает `<article>` — вся карточка кликабельная; `href="#"` — заглушка, т.к. отдельных страниц и JS нет;
- `.lots__look-more-link { display:block; padding:30px 0 0 40px; font-size:20px; }` — `display:block` нужен, чтобы `padding-top` работал как надо (у inline-ссылки вертикальные отступы ведут себя иначе); отступ 40px выравнивает ссылку по карточкам.

### About (`index.html:119–148`, `style.css:166–205`)

- `.about { display:grid; grid-template-columns:repeat(3,1fr); gap:25px; padding:63px 24px 90px; }` (отступы выверены по макету Figma);
- `.about__logo { justify-self:center; width:240px; height:240px; border:1px solid black; border-radius:50%; background-color:black; }` — чёрный круг;
- `.about__logo-image { width:100%; padding:63px 46px; }` — благодаря `box-sizing:border-box`, белый логотип вписан внутрь круга с отступами, а не распялен на 240px: 240−46·2 = 148 px по ширине и 240−63·2 = 114 px по высоте — ровно `viewBox="0 0 148 114"` у SVG. Отступы подобраны математически, не на глаз;
- `.about__column { grid-column-start:2; grid-column-end:4; }` = `grid-column: 2 / 4` — текст занимает 2-ю и 3-ю колонки, логотип остаётся в первой;
- `.about__title { padding:101px 0; font-size:40px; text-transform:uppercase; }` — отступы подобраны под макет;
- `.about__text { display:flex; flex-direction:column; gap:25px; font-size:20px; }` — два абзаца стеком с фиксированным промежутком.

### Footer (`index.html:150–200`, `style.css:207–258`)

- `.footer { display:grid; grid-template-columns:1fr max-content 1fr; gap:40px; padding:90px 50px; font-size:18px; }`;
- `.footer__menu { justify-self:center; text-align:center; }` — меню по центру;
- `.footer__social-list { display:flex; justify-self:end; gap:48px; list-style:none; }` — иконки справа в строку;
- `.footer__social-icon { width:48px; height:48px; }`;
- `.footer__menu-link_active { text-decoration:none; }`, как и в хедере;
- `.address { max-width:240px; font-size:18px; line-height:24.3px; }` — общий класс для адресов в хедере и футере; `line-height` с дробью подобран под макет.

---

## 4. Вероятные вопросы и короткие ответы

**Q: Что ты сделал в этом задании?**
A: Дополнил пустой `<body>` семантической разметкой страницы аукциона, подключил шрифты и три CSS-файла, сверстал все блоки по макету на flex/grid, сделал затемнение картинки через `overlay` и выравнивание заголовка через `letter-spacing`.

**Q: Почему grid в хедере/лотах/about/footer, а flex в меню и описании?**
A: Grid — для двумерной раскладки по колонкам/строкам (`3fr 1fr 3fr`, `repeat(3,1fr)`), flex — для одномерных цепочек элементов (ссылки в строку, подпись + кнопка, абзацы, иконки соцсетей).

**Q: Что такое `fr`?**
A: Доля свободного пространства в grid. `repeat(3,1fr)` делит доступную ширину на три равные части; `3fr 1fr 3fr` даёт логотипу в 3 раза меньше места, чем боковым колонкам.

**Q: Зачем `position: relative` вместе с `z-index`?**
A: `z-index` влияет только на позиционированные элементы (или flex/grid-дети). `.overlay` абсолютный, а родители `.cover`/`.card` относительные — так подложка привязана к блоку, а текст с `z-index:1` оказывается выше.

**Q: Чем `inset:0` отличается от `top:0; left:0`?**
A: `inset:0` задаёт все четыре стороны сразу, растягивая элемент по родителю. `width/height:100%` дублируют это для надёжности.

**Q: `background: url(...) center / cover` — что означает?**
A: Сокращённая запись: `background-image`, `background-position: center`, `background-size: cover` — картинка масштабируется и обрезается, полностью покрывая блок.

**Q: Что произошло с `button { font: inherit; }`?**
A: В первом рабочем коммите `2b979cb` я его удалил — это был недочёт: `.bet-button` задаёт `font-size`/`font-weight`, но не `font-family`, поэтому кнопка рендерилась системным шрифтом вместо Raleway. В финальном коммите `12692d8` правило возвращено в `global.css`, сейчас шрифт кнопки наследуется правильно.

**Q: Что происходит по клику на кнопку/ссылки?**
A: Ничего, кроме перехода по якорю `#lots`/`#about`. Кнопка не имеет `type` и не привязана к JS — это статичная вёрстка; `href="#"` у карточек и «посмотреть больше» — заглушки.

**Q: Почему нет адаптивной версии?**
A: В задании требовался фиксированный десктопный макет 1100–1440px: `min-width` и `max-width` задают рабочий диапазон. Для мобильных нужны media queries, `grid-template-columns:1fr`, перестроение меню и т.д. — в этой задаче они не предусмотрены.

**Q: Чем отличаются `letter-spacing`, `word-spacing`, `text-underline-offset`?**
A: `letter-spacing` — между буквами, `word-spacing` — между словами, `text-underline-offset` — расстояние от текста до линии подчёркивания.

**Q: Почему у active-ссылки нет подчёркивания, хотя у обычной есть?**
A: Правило `_active` идёт после базового в CSS и имеет такую же специфичность, поэтому переопределяет `text-decoration` по каскаду.

**Q: Что даёт BEM в этом проекте?**
A: Независимые блоки (`overlay` используется и в cover, и в карточке), понятные имена, specificity одного класса, отсутствие вложенных селекторов.

**Q: Как проверяли задание?**
A: `.github/workflows/tests.yml`: push → публичный репозиторий → `Yandex-Practicum/test-project-action@v1` с `project: ono-tebe-nado-ad`; экшен тянет Docker-образ `practicumweb/gha-verstka-checker:main`, копирует код в `source/code`, билдит и запускает проверку вёрстки (с артефактами-скриншотами).

**Q: Есть ли проблемы с доступностью?**
A: Есть положительное: `lang`, `meta viewport`, семантические теги, `alt`, `tel:`/`mailto:`. Но `<a class="header__logo">` и соцссылки `<a class="footer__social-link">` не имеют `href` — это не настоящие ссылки, они не фокусируются с клавиатуры. В реальном проекте нужно добавить `href` (или заменить на `div`/`span`) и `aria-label` для иконок.

**Q: Как можно улучшить код, если спросят «что бы ты поменял?»**
A: 1) `.card-link { display:block; height:100%; }` уже добавлен в финальной версии; 2) заменить `opacity:0.6` + `rgba(0,0,0)` на `background: rgba(0,0,0,0.6)`; 3) добавить hover-эффект кнопке, а не только курсор; 4) реальные `href` для логотипа/соцссылок или `type="button"` для кнопки; 5) по макету Figma уточнить горизонтальные отступы и высоту карточек — это сделано в последней правке.

---

## 5. Быстрый чек-лист перед опросом

- [ ] Умею объяснить разницу между стартовой и итоговой версией (пустой body → готовая страница).
- [ ] Знаю порядок подключения CSS и почему он важен (каскад).
- [ ] Умею нарисовать структуру: header / main(cover, lots, about) / footer.
- [ ] Знаю, где используется grid, а где flex, и почему.
- [ ] Понимаю overlay + `position`/`z-index`/`inset`.
- [ ] Понимаю трюк с `letter-spacing` в заголовке.
- [ ] Знаю примеры BEM-классов и модификаторы `_active`, `_type_*`, `_center`, `_right`.
- [ ] Готов объяснить, что `button { font: inherit; }` был удалён, а затем возвращён в `global.css`.
- [ ] Готов ответить, что JS нет и ссылки — якорные/заглушки.
- [ ] Помню про CI: GitHub Actions + `test-project-action@v1`, публичный репозиторий, проверка вёрстки.

---

## 6. Шпаргалка: отвечаю дословно, по 15–20 секунд

**«Расскажи, что ты сделал»**
> Взял стартовый репозиторий: пустой `<body>`, заготовки CSS, шрифты и картинки. Сверстал страницу аукциона «Оно тебе надо»: добавил семантическую разметку, подключил три CSS-файла в порядке каскада, сделал сетки на grid, а меню и цепочки элементов — на flex, затемнение вынес в общий класс `.overlay`, а разреженный заголовок собрал через `letter-spacing`. Проверка вёрстки была настроена в GitHub Actions через экшен Практикума.

**«Почему grid, а не flex?»**
> Grid — для раскладки по колонкам: `3fr 1fr 3fr` в хедере, `repeat(3, 1fr)` в лотах, about и footer. Flex — для одномерных цепочек: ссылки в меню, подпись с кнопкой, абзацы, иконки соцсетей.

**«Что такое `fr`?»**
> Доля свободного места в grid. `1fr 1fr 1fr` — три равные колонки, `3fr 1fr 3fr` — центральная в три раза уже боковых.

**«Как сделано затемнение картинки?»**
> `.overlay` абсолютно позиционирован с `inset: 0` внутри родителя с `position: relative`, у него `z-index: 0`. Текст можно поверх: `position: relative; z-index: 1`. Класс один — он переиспользуется и в обложке, и в трёх карточках.

**«Зачем `box-sizing: border-box`?»**
> Чтобы padding и border считались внутри заданной ширины. Без него `width: 100%` плюс отступы у логотипа в `.about__logo` вылезали бы за чёрный круг: 240 − 46·2 = 148 px — ровно ширина SVG.

**«Что даёт `font-display: swap`?»**
> Текст не пропадает на время загрузки шрифта: сначала показывается системный, потом подменяется на Raleway.

**«Что будет на узком экране?»**
> По ТЗ макет фиксированный, 1100–1440 px. `min-width` не даёт ему сжаться, `max-width` центрирует на широком экране; на узком появится горизонтальный скролл. Адаптив в этом задании не требовался.

**«Есть ли JavaScript?»**
> Нет. Проект статичный: только HTML и CSS. Кнопка ставки и ссылки-заглушки `href="#"` никуда не ведут, работают только якоря `#lots` и `#about` плюс плавная прокрутка через `scroll-behavior: smooth`.

**«Что с доступностью?»**
> Хорошее: `lang`, `meta viewport`, семантические теги, `alt`, `tel:` и `mailto:`. Недочёт: логотип в хедере и соцссылки сделаны как `<a>` без `href` — они не фокусируются с клавиатуры. В реальном проекте добавил бы `href` и `aria-label`.

**«Что бы исправил?»**
> Правило `button { font: inherit; }` я сначала удалил, а потом вернул — сейчас кнопка наследует Raleway. Ещё можно заменить `opacity` + `rgba` на `rgba(0, 0, 0, 0.6)`, добавить видимый hover и настоящие `href` для логотипа и соцссылок.

**«Как проверяли задание?»**
> Через `.github/workflows/tests.yml`: push → проверка, что репозиторий публичный → `Yandex-Practicum/test-project-action@v1`, который проверяет вёрстку по макету.

**«Какая была самая сложная часть?»**
> Выравнивание заголовка обложки: три строки с разным выравниванием и разным межбуквенным интервалом. Решил через три `<span>` с модификаторами `_center` / `_right` и вложенные `.letter-spacing-extended` (60 px) и `.no-letter-spacing` (0 px) внутри базовых 30 px.
