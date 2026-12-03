# CodeLearn — компоненттер кілттері

Файл: «CodeLearn», fileKey `NGefNdW702AWjNd3s0FiiL`. Шығарылған күні: 2026-12-03, v1.0.0.

- **node id** — осы файлдың ішінде `figma.getNodeByIdAsync(id)` үшін.
- **key** — басқа файлда, кітапхана жарияланғаннан кейін `importComponentSetByKeyAsync` / `importComponentByKeyAsync` үшін.
- Қасиет аттарындағы `#…` суффиксін қатаң жазба — аты бойынша (`#`-ке дейін) ізде.

---

## Бет: Button

### Button — COMPONENT_SET · id `4:252` · key `9f44bd38f32ee39cfe28a87bd6e7692c1aadb40a`

| Қасиет | Түрі | Мәндер / әдепкі |
|---|---|---|
| Variant | VARIANT | Primary · Secondary · Outline (әдепкі Primary) |
| Size | VARIANT | M (48) · L (56) (әдепкі M) |
| State | VARIANT | Default · Hover · Disabled |
| Label#4:0 | TEXT | «Келесі» |
| Show Label#4:19 | BOOLEAN | true |
| Show Icon Left#4:38 | BOOLEAN | false |
| Icon Left#4:57 | INSTANCE_SWAP | Arrows / Arrow Left |
| Show Icon Right#4:76 | BOOLEAN | true |
| Icon Right#4:95 | INSTANCE_SWAP | Arrows / Arrow Right |

Қабаттар: `icon-left`, `label`, `icon-right`.

| Вариант | node id | key |
|---|---|---|
| Variant=Primary, Size=M, State=Default | 4:108 | 7aad6c6759ca1b80db4ff4ace27b3b787a429013 |
| Variant=Primary, Size=M, State=Hover | 4:116 | 410fbcc5973ab0404cbfee65898e457e01af4c78 |
| Variant=Primary, Size=M, State=Disabled | 4:124 | ac3a6289bccff066bb288001f7d8e4d6838c6070 |
| Variant=Primary, Size=L, State=Default | 4:132 | 6b9ab67925057cb00e1c6bedbb494b624bd21af3 |
| Variant=Primary, Size=L, State=Hover | 4:140 | cb5b7ec81932c77343c591868f56e2feb58c9fa5 |
| Variant=Primary, Size=L, State=Disabled | 4:148 | 19294dcad38e1577b3b1d69055ae4c8cf8bf3d92 |
| Variant=Secondary, Size=M, State=Default | 4:156 | b6abb199f42e5f63bd7268dd7c9a80c86b133a59 |
| Variant=Secondary, Size=M, State=Hover | 4:164 | ef589e54bf31853bf9e7d228c8726c8c39d69a61 |
| Variant=Secondary, Size=M, State=Disabled | 4:172 | 5184878dc895129a3da6c23ce2ce65ceb575fe55 |
| Variant=Secondary, Size=L, State=Default | 4:180 | d0d80ca5fcbd681f9568905e1ac6297b30593e1b |
| Variant=Secondary, Size=L, State=Hover | 4:188 | 2251ab883a386791830dff1c28cb6b326ed031d8 |
| Variant=Secondary, Size=L, State=Disabled | 4:196 | 8b3252f3f865c2ae2b37c7aa4bab2ed14b339ca7 |
| Variant=Outline, Size=M, State=Default | 4:204 | 6742417191009809f74cf0911070b622916ad584 |
| Variant=Outline, Size=M, State=Hover | 4:212 | 436c836ba5c5c703a976288a45ab14a20345833d |
| Variant=Outline, Size=M, State=Disabled | 4:220 | 47fc3b61c49be404d712c4d4d4072d0584ba6ed1 |
| Variant=Outline, Size=L, State=Default | 4:228 | 4f5114ae8c7278bf3a4cc775ea70fc5a39270ef3 |
| Variant=Outline, Size=L, State=Hover | 4:236 | 388ace7ca17caa9640376c1b2076d25f6edd51c7 |
| Variant=Outline, Size=L, State=Disabled | 4:244 | b45f999f29effa367697806a9f3f9f700c1fa6d5 |

---

## Бет: Form controls

### Input — COMPONENT_SET · id `5:58` · key `517bd04eeacedb74c1f7a42024c665557c292e45`

| Қасиет | Түрі | Мәндер / әдепкі |
|---|---|---|
| Type | VARIANT | Text · Search |
| Size | VARIANT | M (48) · L (56) |
| State | VARIANT | Default · Focus |
| Value#5:0 | TEXT | «example@mail.com» (placeholder немесе мән) |
| Show Field Label#5:9 | BOOLEAN | false |
| Field Label#5:18 | TEXT | «Email:» |
| Show Icon#5:27 | BOOLEAN | false (тек Type=Text; Search-та иконка әрқашан бар) |
| Icon#5:36 | INSTANCE_SWAP | Actions / Search |

Қабаттар: `field-label`, `field` → `icon-left`, `value`. Ені 480, инстансқа FILL қойыңыз.

| Вариант | node id | key |
|---|---|---|
| Type=Text, Size=M, State=Default | 5:2 | ce4ad06a26262f08052318ff8a6d02c9d80debad |
| Type=Text, Size=M, State=Focus | 5:9 | 99b5e294d8abcbaca362b067843b592b429017f8 |
| Type=Text, Size=L, State=Default | 5:16 | 1a474b1c7abcdc0ab6ab5f5a5107f7fec38dbfcd |
| Type=Text, Size=L, State=Focus | 5:23 | e2c66fcd3e8efb0c05e7fa4569a0664c4965624c |
| Type=Search, Size=M, State=Default | 5:30 | 83dc5e8f957b09369383c071ca0828bf2e26e3e1 |
| Type=Search, Size=M, State=Focus | 5:37 | 2b0d616a3cc962f926d12807c7b6ff2fe9d1309f |
| Type=Search, Size=L, State=Default | 5:44 | fb75fbf1e022e1f98c9e1fea7c0a2b56597fd532 |
| Type=Search, Size=L, State=Focus | 5:51 | 3a0ecf864eed1cb9479befe2b449c23d1803c236 |

### Checkbox — COMPONENT_SET · id `5:69` · key `8ebdfe03e381d13a553f339f4228ee00f27b56f7`

| Қасиет | Түрі | Мәндер |
|---|---|---|
| Checked | VARIANT | False · True |
| Label#5:45 | TEXT | «Мен келісемін Қолдану шарттары мен құпиялылық саясатына» |
| Show Label#5:48 | BOOLEAN | true |

| Вариант | node id | key |
|---|---|---|
| Checked=False | 5:59 | cb7198e38e480ca3303959891964723e86e66779 |
| Checked=True | 5:64 | ae05dd6d94e11d4c5e8d563b6923e37f10f8aeaf |

### Toggle — COMPONENT_SET · id `5:74` · key `7ac62d167f46d539e60ead53732fae144d19d5cd`

| Вариант | node id | key |
|---|---|---|
| On=False | 5:70 | 32545297c677bda5853bb840eb16d06590744192 |
| On=True | 5:72 | 5e831ca9180c8c7a4df06bc9be74179bf8cde00d |

---

## Бет: Navigation

### Logo — COMPONENT · id `6:2` · key `5fa062417f1cf01e284db9f6b7a9723ef12c7f01`
196×44. Қасиеттері жоқ. «Code» — text/primary, «Learn» — text/accent.

### NavItem — COMPONENT_SET · id `6:8` · key `995a4d5ba80623b7d26f73819b3f79931a9544cc`

| Қасиет | Түрі | Мәндер |
|---|---|---|
| State | VARIANT | Default · Active |
| Label#6:0 | TEXT | «Басты бет» |

| Вариант | node id | key |
|---|---|---|
| State=Default | 6:4 | 81176b76f4b765fd013f0c2d1efbacb0ff4f2d9a |
| State=Active | 6:6 | 1295574a6d965813e1575e52241d1bc796829d59 |

### Sidebar — COMPONENT · id `6:9` · key `d0a0a1946669bacfa998941dc0dad2bd85039516`
300×1024. Ішінде: `logo`, `menu` → NavItem инстанстары:
`nav/Басты бет`, `nav/Менің курстарым`, `nav/Код практикасы`, `nav/Тест`, `nav/Үлгерім`, `nav/Жетістіктер`, `nav/Баптаулар`, `nav/Профиль`.
Ағымдағы бетті белгілеу: `sidebar.findAll(n => n.type==='INSTANCE' && n.name.startsWith('nav/'))` → керектісіне `State: 'Active'`, қалғанына `'Default'`.

### TopBar — COMPONENT · id `6:30` · key `891b6de4d49b66ae3ade99cb55cfe542aeebc2f7`
1140×81. Қасиет: `User Name#6:3` (TEXT, «Студент»). Ішінде: `search` (Input Type=Search M), `user` → `avatar`, `user-name`.

### StepDot — COMPONENT_SET · id `6:52` · key `ad18be14501d214fa02f91a36362ea1674ce4310`

| Қасиет | Түрі | Мәндер |
|---|---|---|
| State | VARIANT | Current · Done · Upcoming |
| Number#6:4 | TEXT | «1» |

| Вариант | node id | key |
|---|---|---|
| State=Current | 6:46 | c2e3ad3ecace0e9332eaa0de18fc881cd8e3466b |
| State=Done | 6:48 | 34d0c6ba0d9770e7a39c325864aa0a61de34a53c |
| State=Upcoming | 6:50 | 37f74eaff33af5770b2df9437bc5ae0c6dae2c6a |

### Stepper — COMPONENT · id `6:53` · key `c10acc76fef99266be1d4f4be777cd574258acc9`
688×40. Ішінде `step/1` … `step/10` (StepDot) және `connector` сызықтары. Әдепкі: step/1 = Current, қалғаны Upcoming.
N-қадам үшін: `step/1…N-1` → Done, `step/N` → Current, қалғаны → Upcoming.

---

## Бет: Course

### ProgressBar — COMPONENT · id `7:2` · key `ec00ebd77355ceaa676e5a503467498c050b3742`
400×8. Ішінде `fill` тіктөртбұрышы. Мән: `fill.resize(barWidth * percent / 100, 8)`; 0% болса `fill.visible = false`.

### CourseLogo — COMPONENT_SET · id `7:8` · key `480919c120539a58fbec12d954afb587c8d86ae2`
96×96, сурет FIT.

| Вариант | node id | key |
|---|---|---|
| Language=HTML & CSS | 7:4 | 204971ff72607142aa8200bb4bba2a061b933b34 |
| Language=JavaScript | 7:5 | 96fcaa072aabe22419465a978c8fbf5f527d5e98 |
| Language=Python | 7:6 | a3099188ea9837555bf428e936a5ccc7223bfefb |
| Language=C++ | 7:7 | 57ed8a60a783229a662b4de04f2ccbae4ae2565e |

### CourseCard — COMPONENT · id `7:9` · key `4b8daa8ed36021a52fe9375660f6425c12ae6674`
300 × Hug.

| Қасиет | Түрі | Әдепкі |
|---|---|---|
| Title#7:0 | TEXT | «HTML & CSS» |
| Show Progress#7:1 | BOOLEAN | true |
| Percent#7:2 | TEXT | «40%» |

Ішінде: `logo` (CourseLogo, exposed instance — `Language` қасиеті ашық), `title`, `progress` → `bar` (ProgressBar), `percent`, `action` (Button Secondary, Show Label=false).

### LessonRow — COMPONENT_SET · id `7:40` · key `e1c6fdafe23648a8e69a76514b6890201f63291b`

| Қасиет | Түрі | Әдепкі |
|---|---|---|
| State | VARIANT | Default · Current |
| Number#7:3 | TEXT | «1» |
| Title#7:6 | TEXT | «HTML-ге кіріспе» |
| Status#7:9 | TEXT | «Оқуға дайын» (Current үшін «Келесі сабақ») |

| Вариант | node id | key |
|---|---|---|
| State=Default | 7:24 | 438985a545e50f7822089a3c33ae4e8a2583ad48 |
| State=Current | 7:32 | 6a13bbc5b6c670c0bf0ac7c31074b8a1078868a2 |

---

## Бет: Test

### AnswerOption — COMPONENT_SET · id `7:49` · key `35bbe6a16d221119dd6a888a7ef85950aa5974a2`

| Қасиет | Түрі | Әдепкі |
|---|---|---|
| State | VARIANT | Default · Selected |
| Letter#7:12 | TEXT | «A» |
| Answer#7:15 | TEXT | «const» |

| Вариант | node id | key |
|---|---|---|
| State=Default | 7:41 | ba407119ec32a7e1ff5d7b752ae81af76167bdb0 |
| State=Selected | 7:45 | b04e0691c054f5a960b0b93aa2b22cbedad797cd |

---

## Бет: Key screens (үлгі экрандар, тек жүйе компоненттерінен)

| Экран | node id | Тема |
|---|---|---|
| Кіру — логин (жүйеден) | 8:2 | Light |
| Басты бет (жүйеден) | 8:69 | Light |
| Тест (жүйеден, Dark) | 9:144 | Dark |
