# 02 STATE

## Что это
SleepToggle: значок в строке меню macOS с двумя режимами.
- **AI mode 😳**: `pmset -a disablesleep 1` (не спит, в том числе с закрытой крышкой), удержание `PreventUserIdleDisplaySleep` (экран не гаснет при открытой крышке), блокировка экрана выключена (`sysadminctl -screenLock off`).
- **Normal mode 💤**: `disablesleep 0`, удержание снято, блокировка возвращается к сохранённой задержке.
- Левый клик: переключить. Правый: меню (статус, переключить, «Quit SleepToggle»).
- Весь код в одном `install.sh`: bash-установщик со Swift-исходником внутри (heredoc), собирается на Маке через `swiftc`.

## Что ставит на Мак
- `~/Applications/SleepToggle.app` (bundle id `com.local.sleeptoggle`, ad-hoc подпись).
- `~/Library/LaunchAgents/com.local.sleeptoggle.plist`: RunAtLoad; с 2.2 `KeepAlive SuccessfulExit=false` (перезапуск после сбоя, «Quit» не перезапускает).
- `/etc/sudoers.d/sleeptoggle`: без пароля только `pmset -a disablesleep 0|1`.
- Связка ключей: элемент `SleepToggle` с паролем пользователя (нужен `sysadminctl -screenLock`).
- `~/Library/Application Support/SleepToggle/lock`: прежняя задержка блокировки.
- Удаление: `bash install.sh --uninstall` возвращает всё.

## Версии
- 1.0: ✅/❌, только `disablesleep`.
- 2.0: экран не гаснет, блокировка off, пароль в Связке.
- 2.1: исправлен разбор `sysadminctl` (сохранялся год 2026 вместо задержки).
- 2.2: KeepAlive.
- 2.3: названия «AI mode» / «Обычный режим».
- 2.4: весь интерфейс, установщик и README на английском. **Текущая, в ветке setup-fundament.**

## Что работает (проверено владельцем на Маке)
- 2.0 (14.11): `SleepDisabled 1`, удержание от SleepToggle, `screenLock is off`.
- 2.1 (14.11): возврат блокировки 300 с в обычном режиме.
- 22.11, версия 2.1: тест-счётчик с закрытой крышкой без разрыва, в журнале нет сна в AI mode. Сон в 03:10 был в обычном режиме.

## Что не проверено
- 2.2, 2.3, 2.4 на Маке ни разу не собирались: в облаке нет `swiftc`. Проверен только `bash -n`.
- Установка через `curl` с GitHub не проверялась.

## Что сломано / открыто
- Виджет на Маке дважды пропадал (15.11, 25.11) на версии 2.1. Причина неизвестна. 2.2+ должен перезапускаться сам; владелец, по известным данным, 2.2+ не ставил.
- Код не в main: main содержит только скрипты Фундамента. README и артефакт ставят из ветки `setup-fundament`.
- Две ветки с одинаковым содержимым (setup-fundament, setup-fundament-2): `check.py` даёт FAIL «double-claim» по t-j0fj.
- Stop-хук облака ругается на коммиты с email `vjvasiljev@users.noreply.github.com` в setup-fundament (без force-push не лечится).
- Описание репозитория на GitHub не задано (прокси облака запрещает правку настроек).

## Инструменты, через которые шла работа
- Связь с Маком (remote-devices): запись файлов в ~/Downloads, попытки управлять Finder (не вышло в фоне).
- Claude Smart Notifier: уведомления на Мак.
- Память аккаунта: файл `/areas/mac-sleep-toggle.md`.
- Фундамент 2.1.1: `tools/tasks.py`, `tools/check.py`, карточка t-j0fj.
