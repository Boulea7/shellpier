<p align="center">
  <img src="assets/banner.png" alt="ShellPier: a pier connecting two terminals" width="960">
</p>

<p align="center"><strong>Дайте своему ИИ-агенту временный доступ к другому компьютеру.</strong></p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · Русский
</p>

<p align="center">
  <a href="https://github.com/Boulea7/shellpier/releases"><img src="https://img.shields.io/github/v/release/Boulea7/shellpier?include_prereleases&amp;label=preview" alt="Preview release"></a>
  <a href="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml"><img src="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&amp;logoColor=white" alt="Go 1.26+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Boulea7/shellpier" alt="MIT license"></a>
</p>

ShellPier позволяет выполнять команды, работать в интерактивном терминале и передавать файлы по SFTP. Устанавливать системную службу SSH не нужно. Управление рабочим столом не поддерживается.

**Сначала выберите права доступа.** По умолчанию владелец билета может выполнять команды, работать с файлами и перенаправлять TCP-трафик с правами пользователя, открывшего доступ. Чтобы открыть только одну папку, добавьте к `share` параметр `--root DIR`, заменив `DIR` путём к папке. Для доступа только на чтение добавьте ещё и `--access-mode sftp-readonly`. В режиме доступа к папке команда `whoami` из примера ниже недоступна.

## Проверка соединения между двумя своими компьютерами

На каждом компьютере скачайте со [страницы выпусков](https://github.com/Boulea7/shellpier/releases) ZIP-архив предварительной версии для своей ОС и архитектуры процессора. Распакуйте архив и откройте терминал в полученной папке. Поддерживаются Windows 10/11, Linux и macOS 13 и новее. См. также [установку и запуск](docs/install.md) и [руководство для Windows 7/8](docs/legacy-windows.md).

В примере используются права по умолчанию. Компьютеры должны иметь возможность соединиться напрямую. На каждом шаге выполните только первую строку в Windows PowerShell или только вторую в macOS и Linux.

**1. Удалённый компьютер.** Откройте доступ и оставьте терминал открытым.

```powershell
.\shellpier.exe share --output access.json
```

```sh
./shellpier share --output access.json
```

**2. Управляющий компьютер.** По защищённому каналу перенесите созданный на удалённом компьютере файл `access.json` в папку, куда вы распаковали архив на управляющем компьютере. Этот файл даёт доступ к системе. Не публикуйте его.

```powershell
.\shellpier.exe connect '@access.json' -- whoami
```

```sh
./shellpier connect '@access.json' -- whoami
```

**3. Проверьте результат и закройте доступ.** Команда должна вывести имя пользователя, открывшего доступ на удалённом компьютере. По умолчанию доступ действует 3 часа. Чтобы закрыть его раньше, нажмите Ctrl+C в первом терминале. Удаление файла билета не отзывает доступ.

## Другие возможности

- Откройте интерактивный терминал командой `shellpier shell '@access.json'`. Для агентов доступны `shellpier --json exec '@access.json' --command whoami` и `shellpier mcp serve`. Посмотреть описание интерфейсов можно командой `shellpier --json schema`. Укажите путь к программе, как в примере выше.
- В [справочнике команд](docs/commands.md) описаны пакетная и потоковая передача файлов, фоновые задания, проброс нескольких портов, SOCKS5 и пользовательские службы. В [версии 0.8](CHANGELOG.md) появились терминалы под управлением удалённого компьютера (`terminals`), обратный SOCKS5 и копирование удалённых файлов.
- Если NAT мешает прямому подключению, см. [настройку личного или командного ретранслятора](docs/relay.md) и [примеры использования](docs/workflows.md).

Подробные руководства написаны на китайском языке.

[Документация](docs/README.md) · [Решение проблем](docs/troubleshooting.md) · [Безопасность](SECURITY.en.md) · [Разработка](docs/development.md) · [Участие в проекте](CONTRIBUTING.md) · [Помощь](SUPPORT.md) · [Лицензия MIT](LICENSE) · [Сторонние компоненты](THIRD_PARTY_NOTICES.md)

MIT © [Boulea7](https://github.com/Boulea7)
