---
name: codelearn-design-system
description: "v1.0.0 — CodeLearn дизайн-жүйесінде Figma-да макет жинау: компоненттер каталогы, Light/Dark токендер, өлшемдер, біркелкілік ережелері. Use when building any CodeLearn screen in Figma — login/registration step, dashboard page with sidebar, course page, lesson list, code practice, test/quiz, settings or profile; when choosing a CodeLearn component, color, spacing, size, text style or token; when reviewing a CodeLearn mockup for consistency. Триггерлер: CodeLearn, экран жина, макет, бет, форма, курс карточкасы, тест, сайдбар."
---

# CodeLearn дизайн-жүйесі — макеттерді қалай жинау керек

CodeLearn — бағдарламалауды үйрететін веб-платформа (курстар, сабақтар, код практикасы, тесттер).
Платформа: **тек десктоп**, экран фреймі **1440 × 1024**. Интерфейс тілі — **қазақша**. Тема: **Light** және **Dark**.

Дереккөз файл: «CodeLearn», fileKey `NGefNdW702AWjNd3s0FiiL`.
Сол файлдағы беттер: `Icons`, `Button`, `Form controls`, `Navigation`, `Course`, `Test` (компоненттер),
`Colors`, `Typography`, `Spacing & Radius` (негіз), `Key screens` (жүйеден жиналған үлгі экрандар).
`Page 1` — бастапқы 49 экран (тарихи нұсқа, үлгі емес, оған тиіспе). `sandbox` — үлгі емес.

## Скилл қалай құрылған

| Анықтамалық | Ішінде не бар | Қашан ашу керек |
|---|---|---|
| references/keys.md | компоненттердің node id, key, қасиеттері | құрастыру скриптін жазып жатсың |
| references/tokens.md | айнымалылар, режимдер, мәтін және эффект стильдері | бояп жатсың, шегініс/радиус қойып жатсың |
| references/icons.md | иконкалардың аттары мен кілттері | иконка керек |
| references/product.md | өнім сипаттамасы, экрандар тізімі, түгендеу | экранның құрылымын түсіну керек |
| references/changelog.md | нұсқалар тарихы | жаңа нұсқа жазып жатсың |

## Темір ережелер

1. **Алдымен жүйе компоненттері.** Каталогта бар нәрсе тек инстанс ретінде қойылады. Себебі: инстанс мастермен бірге жаңарады, қолдан салынған көшірме — жоқ.
2. **Инстанстарды детач жасама.** Керек күй немесе қасиет жоқ болса — соны айт, өзің салма. Себебі: детач жасалған элемент жүйеден шығып кетеді.
3. **Ешқандай шикі мән жоқ.** Түс — тек `Theme` айнымалылары; padding/gap — `space/*`; радиус — `radius/*`; контрол биіктігі — `size/*`. Мәтін — тек мәтін стильдерімен. HEX, «көзбен» 13 px — тыйым.
4. **Примитивтерді (`Primitives`) тікелей қолданба** — тек `Theme` рөлдері. Себебі: Dark режимі тек рөлдер арқылы жұмыс істейді.
5. **Тема — режим.** Экран фреймінде `Theme` коллекциясына Light немесе Dark режимін қой (`setExplicitVariableModeForCollection`). Dark үшін бөлек түстер мен «Button Dark» жасалмайды.
6. **Бір жолда — бір контрол өлшемі.** Кіру/тіркелу формалары — `Size=L` (56), ішкі беттер — `Size=M` (48). Бір экранда араластырма.
7. **Экранда бір ғана Primary батырма** — басты әрекет. Қалғаны Secondary немесе Outline.
8. **Иконкалар тек `Icons` бетінен**, Lucide outline стилінде, stroke 2. Басқа жинақтан иконка әкелме; эмодзиді иконка орнына қолданба.
9. **Мәтін қазақша және ұзын болуы мүмкін** — мәтінді контейнерлер Hug/Fill болсын, бекітілген енге сыйғызба.

## Экран қаңқалары

**Ішкі бет (Басты бет, Менің курстарым, Код практикасы, Тест, Үлгерім, Жетістіктер, Баптаулар, Профиль):**
- Түбір фрейм 1440×1024, auto layout HORIZONTAL, фон `surface/card`, Theme режимі қойылған.
- `Sidebar` (300×1024, вертикаль бойынша FILL) → ағымдағы беттің `nav/<атауы>` инстансына `State=Active`, қалғанына `Default`.
- Оң жақта `main` (VERTICAL, FILL): жоғарыда `TopBar` (ені FILL), астында `content` (padding `space/48`, gap `space/32`).
- Бет тақырыбы — `Heading/H1` (`text/primary`), астында түсініктеме — `Body/S` (`text/secondary`).

**Кіру / тіркелу ағыны (Логин, Құпиясөз, Тіркелу, Email тексеру, Шарттарды қабылдау…):**
- Түбір фрейм 1440×1024, фон `surface/page`, VERTICAL, ортаға тураланған, paddingTop және gap `space/48`.
- Жоғарыда `Stepper` (10 қадам): өткен қадамдар `Done`, ағымдағысы `Current`, қалғаны `Upcoming`.
- Ақ карточка: ені 720, padding `space/48`, gap `space/24`, фон `surface/card`, радиус `radius/card`, эффект `Shadow/Card`.
- Карточка ішінде: `Logo` → түсініктеме (`Body/S`, `text/secondary`) → `Input Size=L` (ені FILL) → `Button Primary Size=L` (ені FILL) → сілтеме мәтіні (`Body/S`, сілтеме бөлігі `text/accent`).

**Карточка (компонент емес, рецепт):** auto layout, фон `surface/card`, жиек 1px `border/subtle` (INSIDE), радиус `radius/card`, padding `space/24`–`space/48`. Тек кіру формасында ғана `Shadow/Card` көлеңкесі.

## Каталог: нені қашан алу керек

| Тапсырма | Компонент | Әдепкі / ескерту |
|---|---|---|
| Экранның басты әрекеті (Келесі, Тіркелу, Келесі сұрақ, Кодты іске қосу) | Button, Variant=Primary | Size=M; кіру формасында Size=L, ені FILL |
| Карточкадағы «→» өту | Button, Variant=Secondary | Show Label=false, Show Icon Right=true, ені FILL |
| Артқа / қосалқы (Алдыңғы сұрақ, Қалпына келтіру) | Button, Variant=Outline | Show Icon Left=true, Icon Left=Arrow Left, Show Icon Right=false |
| Мәтін енгізу (логин, email, құпиясөз, тіл) | Input, Type=Text | Field Label керек болса Show Field Label=true |
| Курс/сабақ іздеу | Input, Type=Search | тек TopBar ішінде, бөлек қойма |
| Шарттармен келісу, «есте сақтау» | Checkbox | Label — қазақша сөйлем |
| Хабарландыруды қосу/өшіру | Toggle | On=True/False |
| Логотип | Logo | мәтінін өзгертпе |
| Сол жақ мәзір | Sidebar (ішінде NavItem) | бір ғана Active |
| Жоғарғы жолақ (іздеу + пайдаланушы) | TopBar | User Name қасиеті |
| Кіру/тіркелу қадамдары | Stepper (ішінде StepDot) | бір ғана Current |
| Курс прогресі, тест прогресі | ProgressBar | fill қабатының енімен мән беріледі |
| Курс тілінің белгісі | CourseLogo | Language=HTML & CSS / JavaScript / Python / C++ |
| Курс карточкасы | CourseCard | Басты бетте Show Progress=false; «Менің курстарым» — true + Percent; бір қатарда 3 немесе 2, gap space/32 |
| Курс мазмұнындағы сабақ | LessonRow | келесі сабақ — State=Current (біреу) |
| Тест жауабы (A–D) | AnswerOption | таңдалғаны — State=Selected (біреу); тізім gap space/12 |
| Бет тақырыбы | мәтін, стиль Heading/H1 | компонент емес |
| Блок тақырыбы (Соңғы курстар, Курс мазмұны) | мәтін, стиль Heading/H2 | |
| Код редакторы | фрейм `surface/code`, мәтін `Code/M`, түсі `text/on-accent` | компонент емес |

## Өлшемдер

| Size | Биіктік | Токен | Қайда |
|---|---|---|---|
| M | 48 | size/control-m | ішкі беттердің батырмалары, өрістері, мәзір пункттері |
| L | 56 | size/control-l | кіру/тіркелу формалары, тест жауаптары |

Шегіністер: `space/4 · 8 · 12 · 16 · 24 · 32 · 48`. Радиустар: `radius/control` 10 (контролдар), `radius/card` 20 (карточкалар), `radius/full` (аватар, қадам, toggle, прогресс).

## Мәтін стильдері (қысқаша)

`Display` 36 — логотип · `Heading/H1` 32 — бет тақырыбы · `Heading/H2` 26 — блок тақырыбы · `Heading/H3` 22 — карточка/сұрақ ·
`Body/L` 24 — мәзір, негізгі мәтін · `Body/M` 20 — түсініктеме, жауап · `Body/S` 16 — қосалқы, күй · `Label/M` 20 — батырма · `Caption` 14 — пайыз, мета · `Code/M` — код (JetBrains Mono).
Толығы — references/tokens.md.

## Figma Plugin API арқылы қою

- **Осы файлдың ішінде** (fileKey `NGefNdW702AWjNd3s0FiiL`): мастерді node id арқылы ал — `await figma.getNodeByIdAsync('4:252')`, вариантты `set.children.find(c => c.name === 'Variant=Primary, Size=M, State=Default')`, сосын `.createInstance()`.
- **Басқа файлда** (кітапхана жарияланғаннан кейін): `figma.importComponentSetByKeyAsync(key)` немесе нақты вариант үшін `figma.importComponentByKeyAsync(variantKey)`; айнымалы — `figma.variables.importVariableByKeyAsync(key)`; стиль — `figma.importStyleByKeyAsync(key)`. Кілттер — references/keys.md және tokens.md.
- Қасиет аттарында `#` суффиксі бар (`Label#4:0`). Оны қатаң жазба: `Object.keys(set.componentPropertyDefinitions).find(k => k.split('#')[0] === 'Label')`.
- Ішкі инстанстың қасиеті (мысалы CourseCard ішіндегі logo → Language): `card.findOne(n => n.name === 'logo' && n.type === 'INSTANCE').setProperties({ Language: 'Python' })`.
- `resize()` auto layout-тың Hug режимін FIXED-ке ауыстырады. Батырма мен карточкаға `resize` жасама — FILL немесе Hug қолдан.

## Жүйеде не жоқ

- Жоқ компоненттер: Modal, Toast, Tabs, Select/Dropdown (тіл таңдау әзірге Input Type=Text), Avatar (бөлек), Badge, Table, мобильді экрандар, Error күйі бар өріс.
- Мұндай нәрсе керек болса — фреймдерден **жинама**. Не жетіспейтінін айт және бар компоненттердің ең жақынын ұсын (мысалы: таңдау өрісі → Input + Chevron Right иконкасы, бірақ бұл уақытша шешім екенін ескерт).
- Тек бір экранда кездесетін блок (мысалы, Басты беттегі «Соңғы курстар» жолы) — жүйе компоненті емес, сол экранда токендермен жиналған локалды фрейм.

## Жұмыс реті

1. Экран түрін анықта: ішкі бет пе, әлде кіру/тіркелу ағыны ма → жоғарыдағы қаңқаны ал.
2. Каталогтан компоненттерді таңда; кілттер мен id — references/keys.md.
3. Түстер, шегіністер, стильдер — references/tokens.md.
4. Құрастыр: алдымен түбір фрейм + Theme режимі, сосын қаңқа, сосын контент.
5. Тапсырмас бұрын скриншот алып, тексер: детач жоқ па, шикі HEX/сан жоқ па, бір ғана Primary ма, бір ғана Active/Current/Selected ма, мәтін кесілмей ме.
