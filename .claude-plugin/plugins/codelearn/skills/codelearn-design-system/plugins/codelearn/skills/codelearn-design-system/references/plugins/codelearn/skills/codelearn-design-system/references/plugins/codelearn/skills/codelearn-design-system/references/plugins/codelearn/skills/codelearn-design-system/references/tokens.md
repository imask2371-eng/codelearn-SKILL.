# CodeLearn — айнымалылар мен стильдер

Файл: fileKey `NGefNdW702AWjNd3s0FiiL`. v1.0.0.
Басқа файлда: `figma.variables.importVariableByKeyAsync(key)`, стильдер — `figma.importStyleByKeyAsync(key)`.
Осы файлдың ішінде: `figma.variables.getVariableByIdAsync(id)`, стиль — `node.setTextStyleIdAsync(id)`.

Бояу үлгісі:
```js
const v = await figma.variables.getVariableByIdAsync('VariableID:4:29'); // surface/card
node.fills = [figma.variables.setBoundVariableForPaint({type:'SOLID', color:{r:0,g:0,b:0}}, 'color', v)];
node.setBoundVariable('paddingLeft', await figma.variables.getVariableByIdAsync('VariableID:4:43')); // space/24
```

## Коллекция: Theme (режимдер: Light, Dark) — МАКЕТТЕРДЕ ТЕК ОСЫЛАР

Collection id `VariableCollectionId:4:22`, key `f94468668d620fcf3136df40c2b442cccdd36efb`.
Режим id: **Light `4:1`**, **Dark `4:2`** → `frame.setExplicitVariableModeForCollection(themeCollection, '4:1')`.

| Айнымалы | id | key | Light | Dark | Scopes | Қайда |
|---|---|---|---|---|---|---|
| text/primary | VariableID:4:23 | 86be3af3a790fb03ced3883706f1045dee8bb8c2 | gray/900 | slate/50 | Text, Stroke | Негізгі мәтін, тақырыптар, иконкалар |
| text/secondary | VariableID:4:24 | 9e0696ef1470f55b4d97ad99aadd663a81ca4e8a | gray/500 | slate/300 | Text, Stroke | Түсініктеме, placeholder, мета, белсенді емес мәзір |
| text/disabled | VariableID:4:25 | 9bb77c3e1c1f248a02b5e8d56fbdc971333ef2cf | gray/400 | gray/500 | Text, Stroke | Өшірулі контрол |
| text/on-accent | VariableID:4:26 | 84b01c3344c290148007703dce7b8b93112fdfea | white | white | Text, Stroke | accent/default үстіндегі мәтін мен иконка; код редакторындағы мәтін |
| text/accent | VariableID:4:27 | 46f2ad4d370526d863b694a5bf07dcee965c5073 | blue/500 | blue/400 | Text, Stroke, Shape | Сілтемелер, «Learn», белсенді күй мәтіні |
| surface/page | VariableID:4:28 | 054d38615e851697dea91aaa5fe95f5cbb7c176e | blue/50 | slate/900 | Fill | Бет фоны, сайдбар, кіру экранының фоны |
| surface/card | VariableID:4:29 | b405d07edafa67bac14079656d583cc0501b8634 | white | slate/800 | Fill | Карточка, өріс, ішкі беттің контент аймағы |
| surface/code | VariableID:4:30 | 34c90873dafe9bbd5599026471d81648538e30f3 | slate/900 | slate/950 | Fill | Код редакторы |
| accent/default | VariableID:4:31 | f531a171ea6563cc3548d26d667f956b6bd805f5 | blue/500 | blue/400 | Fill, Stroke | Primary батырма, прогресс, Current қадам, фокус |
| accent/hover | VariableID:4:32 | b2b32794e317c5826c71d74bafde443101d35cd2 | blue/600 | blue/500 | Fill, Stroke | Primary hover |
| accent/subtle | VariableID:4:33 | 4d1984bbc35f310cd57d84bf5587966c52b54ab5 | blue/100 | blue/900 | Fill, Stroke | Secondary батырма, Active мәзір, Selected жауап, прогресс жолағы |
| border/subtle | VariableID:4:34 | 8aed365bc813c84f25352861ff2c137e099130ac | blue/100 | slate/700 | Stroke, Fill | Карточка жиегі, бөлгіш, Disabled фоны |
| border/strong | VariableID:4:35 | af985621b8be5ef9ec663457e1562d74b6b66b0c | gray/400 | gray/500 | Stroke | Мәтін өрісі, чекбокс жиегі, Toggle Off |
| status/success | VariableID:4:36 | 19bde357acd6a92e7b7f35a98ca4676bfee9ffe8 | green/500 | green/500 | Fill, Text, Stroke | Сәтті аяқталды |
| status/success-subtle | VariableID:4:37 | ab60a761e4a11e924950350389d26d93d7daf719 | green/50 | green/900 | Fill | Сәттілік фоны |

## Коллекция: Dimensions (бір режим: Value)

Collection id `VariableCollectionId:4:38`, key `ac63da27e6fb7b0492e56e3e912b0667bf86c510`.

| Айнымалы | id | key | Мән | Scope | Қайда |
|---|---|---|---|---|---|
| space/4 | VariableID:4:39 | 523748327944b654caa63d1b145e9c7eee319b6b | 4 | Gap | Stepper ішіндегі аралық |
| space/8 | VariableID:4:40 | 709f9a7474023945cb650d858fb331fa181a1d89 | 8 | Gap | Батырма ішіндегі иконка–мәтін, мәзір пункттері арасы |
| space/12 | VariableID:4:41 | 807d71de1e49d9256954ebe9e6b720cb3ac6ee75 | 12 | Gap | Тест жауаптары арасы, өріс ішіндегі иконка |
| space/16 | VariableID:4:42 | 86af56524ac64a76e755f939e8493ec1f296b405 | 16 | Gap | Өріс padding-і, карточка ішіндегі элементтер |
| space/24 | VariableID:4:43 | 7a621fd11b2dadc262d36d781cc968c2e8fdac0a | 24 | Gap | Батырма padding-і, кіру карточкасындағы gap |
| space/32 | VariableID:4:44 | 231568be0eacee2c27fe2d60699bb8b09a096e71 | 32 | Gap | Карточкалар арасы, контент блоктары арасы |
| space/48 | VariableID:4:45 | 670c7a1b7b748ab520bd097511e79a6da1930c1f | 48 | Gap | Бет контентінің padding-і, кіру карточкасы padding-і |
| radius/control | VariableID:4:46 | e961b1be015b806ecde6df3d518726cddf027339 | 10 | Corner radius | Батырма, өріс, мәзір, жауап |
| radius/card | VariableID:4:47 | 219da2394d1c18def6f24f25d8b51f9e1c9be2b4 | 20 | Corner radius | Карточка, панель |
| radius/full | VariableID:4:48 | 945c07a269fa46f9a95aaf7499317eca7fe3c7d4 | 999 | Corner radius | Аватар, қадам, toggle, прогресс |
| size/control-m | VariableID:4:49 | 49bc72f013c4db4bb2b791ab9c985f728c525714 | 48 | Width/Height | M контрол биіктігі |
| size/control-l | VariableID:4:50 | c774bbaca66f1c1a15a90b3dc893fe7cc6c1e7c5 | 56 | Width/Height | L контрол биіктігі |

## Коллекция: Primitives (бір режим, жариялаудан жасырылған — МАКЕТТЕ ҚОЛДАНБА)

Collection key `e811139e048b47c224fc59e793622caaff2e0f83`. Тек Theme рөлдерінің мәні ретінде.

| Атауы | HEX | | Атауы | HEX |
|---|---|---|---|---|
| white | #FFFFFF | | slate/50 | #F8FAFC |
| blue/50 | #F3F7FC | | slate/300 | #CBD5E1 |
| blue/100 | #E6EFFD | | slate/700 | #334155 |
| blue/400 | #5B8DF9 | | slate/800 | #1E293B |
| blue/500 | #276AF7 | | slate/900 | #0F172A |
| blue/600 | #1F57D6 | | slate/950 | #020617 |
| blue/900 | #1E3366 | | green/50 | #ECFDF3 |
| gray/400 | #A2A7B0 | | green/500 | #50A346 |
| gray/500 | #6B7280 | | green/900 | #14532D |
| gray/900 | #111827 | | | |

## Мәтін стильдері

| Стиль | id (осы файлда) | key | Шрифт | Өлшем / жол | Қайда |
|---|---|---|---|---|---|
| Display | S:8dc60c90c26a4ab3b098948c825efa60d2104826, | 8dc60c90c26a4ab3b098948c825efa60d2104826 | Inter Extra Bold | 36 / 44 | Логотип, сәттілік экранының үлкен тақырыбы |
| Heading/H1 | S:6aec62452a428db67aed1dbcd5fec6922bdb4180, | 6aec62452a428db67aed1dbcd5fec6922bdb4180 | Inter Semi Bold | 32 / 40 | Бет тақырыбы |
| Heading/H2 | S:4a15e091a993e6385a43dab85bf05c1663a0e218, | 4a15e091a993e6385a43dab85bf05c1663a0e218 | Inter Semi Bold | 26 / 32 | Блок тақырыбы, курс атауы (беттің басында) |
| Heading/H3 | S:f5ef13b44831332fb15a4a0923e2f09ad9344288, | f5ef13b44831332fb15a4a0923e2f09ad9344288 | Inter Semi Bold | 22 / 28 | Карточка тақырыбы, тест сұрағы |
| Body/L | S:f03e49930f2e4376f971d1dccfbbeda7dfbc019b, | f03e49930f2e4376f971d1dccfbbeda7dfbc019b | Inter Medium | 24 / 32 | Мәзір пункттері, негізгі мәтін |
| Body/M | S:a25a672fc0fc29cd04d45e15aa233ec65d8bd23f, | a25a672fc0fc29cd04d45e15aa233ec65d8bd23f | Inter Medium | 20 / 28 | Түсініктеме, сабақ атауы, жауап, өріс мәтіні |
| Body/S | S:deddb88f9bbbbff457032bf932f71e1389a0d583, | deddb88f9bbbbff457032bf932f71e1389a0d583 | Inter Medium | 16 / 24 | Қосалқы мәтін, күй, өріс жазуы |
| Label/M | S:0da710b774f2e5079559fe8d565047eefc9bccb1, | 0da710b774f2e5079559fe8d565047eefc9bccb1 | Inter Semi Bold | 20 / 28 | Батырма жазуы |
| Caption | S:814974f7dac39112f460624c6fd1debe874920fb, | 814974f7dac39112f460624c6fd1debe874920fb | Inter Medium | 14 / 20 | Пайыз, eyebrow («ИНТЕРАКТИВТІ ОРТА»), мета |
| Code/M | S:f3e241dff12eaf6d7ab9295f7b9b93edb1c8aeb1, | f3e241dff12eaf6d7ab9295f7b9b93edb1c8aeb1 | JetBrains Mono Regular | 18 / 28 | Код редакторы |

Мәтін жазбас бұрын шрифтті жүкте: `await figma.loadFontAsync({family:'Inter', style:'Semi Bold'})` (стиль аты «Semi Bold», бос орынмен).

## Эффект стильдері

| Стиль | id | key | Мәні | Қайда |
|---|---|---|---|---|
| Shadow/Card | S:88e16fab0ba7ca46178004518da4b018ca31d3b7, | 88e16fab0ba7ca46178004518da4b018ca31d3b7 | Drop shadow 0 8, blur 30, қара 8% | Тек кіру/тіркелу карточкасы. Ішкі беттердегі карточкаларда көлеңке жоқ, тек border/subtle жиегі |
