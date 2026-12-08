# 00 INVENTORY: mac-sleep-toggle-for-claude (SleepToggle)

Снято 2026-12-08 облачной сессией координатора (тред «Mac не спит», 05.11–08.12.2026). Репозиторий: https://github.com/vjvasiljev/mac-sleep-toggle-for-claude (публичный).

| Пункт | Статус | Где лежит / копия |
| --- | --- | --- |
| Контекст координатора: решения, планы, договорённости | есть | 03_DECISIONS.md, 04_TASKS.md, threads/mac-ne-spit.md |
| Треды проекта | есть, 1 тред | threads/mac-ne-spit.md (единственный тред; веток-исполнителей не запускали) |
| Claude Project (облачная папка `/mnt/project-files/`, инструкции проекта) | нет | проект не заведён в Claude Projects; папки `/mnt/project-files/mac-sleep-toggle-for-claude/` нет |
| Память проекта | нет | отдельной памяти проекта нет |
| Память аккаунта о проекте | есть | cloud/memory-areas-mac-sleep-toggle.md (копия `/areas/mac-sleep-toggle.md`) |
| Прикреплённые файлы | есть, 1 | cloud/handoff-task-2026-12-08.txt (это задание) |
| Артефакты | есть, 1 | artifacts/index.html (артефакт «SleepToggle», https://claude.ai/code/artifact/baa9a7f6-8505-4543-a6e5-b505fa53f839, версия 1795650940-5c9f) |
| Доки (Claude Docs) | нет | не создавались |
| Файлы только в облачной среде | есть, 1 | cloud/sleep-toggle-v2.sh (= install.sh из ветки setup-fundament, проверено cmp) |
| Файлы облака, которые пропали | есть | исходник страницы `/home/claude/sleeptoggle-page/index.html` и `/home/claude/install-sleep-toggle.sh` стёрты сбросом контейнера; содержимое восстановлено из артефакта и ветки (см. 05_GAPS) |
| Git: локальные ветки | есть | в облачном клоне только main + handoff/2026-12-08; список в git/branches.md |
| Git: удалённые ветки | есть, 3 | main, setup-fundament, setup-fundament-2 → git/branches.md |
| Git: открытые PR | есть, 1 | #1 setup-fundament → main, не слит → git/prs.md |
| Git: несмёрженное | есть | 7 коммитов setup-fundament, 1 коммит setup-fundament-2 (то же дерево) → git/patches-*, git/setup-fundament-vs-main.diff |
| Git: stash | нет | `git stash list` пуст |
| Git: незакоммиченное | нет | рабочее дерево чистое |
| Git: worktrees | нет | только основной |
| CLAUDE.md проекта | есть, только в ветке | config/from-branch/CLAUDE.md (в main нет) |
| Агенты (.claude/agents) | нет | в репо нет |
| Скиллы | есть (аккаунта) | config/skills/fundament, config/skills/chto-dalshe |
| Хуки | есть (окружения облака) | config/stop-hook-git-check.sh (Stop-хук проверки email коммитов; не из репо) |
| Настройки (.claude/settings.json) | есть, пустые | в облаке `{}`; в репо нет |
| MCP/коннекторы, которые использовал проект | есть | remote-devices (связь с Маком: файлы, управление компьютером), Claude Smart Notifier (уведомления), memory; список в 02_STATE.md |
| Запланированные задачи | нет | по этому проекту ни одной; в аккаунте есть задачи других проектов (Baltic Firms, Dreamcore и др.), не копировались |
| Переменные окружения и секреты | нет в репо | секретов нет. На Маке: пароль Mac в Связке ключей, элемент `SleepToggle` (значение не снималось) |
| Внешние сервисы | есть, 1 | GitHub (публичный репо). Хостинга, доменов, баз, API, n8n, ботов нет |
| Эталон Фундамента | есть, внешний | vjvasiljev/Skill-spawner, подключён с bfbe445; сейчас там 032ee81. Копия project-instructions.md эталона: config/project-instructions.etalon.md |
| Что установлено на Маке владельца | есть, не проверено сегодня | ~/Applications/SleepToggle.app, LaunchAgent, sudoers-правило, элемент Связки ключей; версия на Маке на 22.11 была 2.1 |
