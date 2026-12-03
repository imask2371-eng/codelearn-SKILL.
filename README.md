# CodeLearn plugins

Claude Code-қа арналған скилл: **CodeLearn** дизайн-жүйесінде Figma-да макет жинау
(бағдарламалауды үйрететін платформа — курстар, сабақтар, код практикасы, тесттер).

Ішінде:
- `codelearn-design-system` скиллі — темір ережелер, «нені қашан алу керек» каталогы, экран қаңқалары;
- `references/` — 15 компоненттің кілттері, Light/Dark токендер, мәтін стильдері, иконкалар, өнім сипаттамасы.

## Орнату

Claude Code-та:

    /plugin marketplace add imask2371-eng/codelearn-SKILL.
    /plugin install codelearn@codelearn-skill

Орнатқаннан кейін Claude Code-ты қайта іске қосыңыз. Скилл CodeLearn экранын жинау,
компонент не токен таңдау туралы сөз болғанда өзі іске қосылады.

Скилл файлды аша алуы үшін Claude-ты Figma-ға қосу керек (Figma плагині немесе коннекторы).

## Жаңарту

    /plugin marketplace update codelearn-skill
    /plugin update codelearn@codelearn-skill

Әр түзетуде `plugins/codelearn/.claude-plugin/plugin.json` ішіндегі `version` пен
SKILL.md description-ының басындағы нұсқаны көтеріңіз және `references/changelog.md` файлына жазыңыз.
