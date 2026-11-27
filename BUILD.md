# Как собрать FMTLINK для iPhone из исходного кода

[English summary below](#english)

Эта инструкция поможет собрать FMTLINK из исходного кода и поставить свою версию на свой iPhone. Код сборки, которую вы получили через TestFlight, — в релизе [FMTLINK/fmtlink-ios-source](https://github.com/FMTLINK/fmtlink-ios-source/releases) с тем же номером. Инструкция лежит и в архиве каждой сборки.

Точные версии, номер сборки и коммит записаны в файле `SOURCE-INFO.txt` в корне архива. Если что-то в этой инструкции с ним расходится, верен `SOURCE-INFO.txt`.

## Что понадобится

- **Mac с Xcode** той версии, что в `SOURCE-INFO.txt` (строка `xcode=`; для 0.1.0 — Xcode 26.6). XcodeGen скрипт скачает сам: версия и контрольная сумма — в `scripts/ci/install-xcodegen.sh`.
- **Go и gomobile** — только если собираете ядро сами. Версии — в `libbox/libbox.pin` (`LIBBOX_GO_VERSION`, `LIBBOX_GOMOBILE_VERSION`; для 0.1.0 — Go 1.25.12 и gomobile v0.1.12).
- **Своя учётная запись Apple** и свои идентификаторы приложения (bundle ID и App Group) — чтобы поставить приложение на iPhone. FMTLINK использует Network Extension (`packet-tunnel-provider`). Какие учётные записи Apple дают эту возможность, решает Apple: сверьтесь с её таблицей «Supported capabilities».

Наши ключи подписи не нужны. В архиве их нет.

## Шаг 1. Ядро sing-box (libbox)

Ядро можно собрать самому или взять готовое из релиза. Результат один и тот же: сборка воспроизводится байт в байт.

**Собрать самому.** Рядом с архивом лежит `sing-box-<тег>-<коммит>.tar.gz` — исходный код sing-box закреплённой версии без изменений. Исходный код всех его Go-зависимостей — в `sing-box-<тег>-<коммит>-go-modules.tar.gz`: с ним ядро собирается без доступа к сторонним серверам модулей. Скрипт сам скачает этот тег, сверит коммит с закреплённым и соберёт `Libbox.xcframework` с нужным набором модулей:

```bash
scripts/libbox/build.sh /tmp/libbox-out
mkdir -p Frameworks
unzip -q /tmp/libbox-out/Libbox.xcframework.zip -d Frameworks
```

Без доступа к GitHub и серверам модулей — из файлов релиза (Go и gomobile ставятся из того же архива модулей):

```bash
mkdir -p /tmp/go-modules
tar -xzf sing-box-<тег>-<коммит>-go-modules.tar.gz -C /tmp/go-modules --strip-components 1
LIBBOX_SOURCE_TARBALL="$PWD/sing-box-<тег>-<коммит>.tar.gz" \
LIBBOX_GO_MODULES=/tmp/go-modules \
  scripts/libbox/build.sh /tmp/libbox-out
```

В выходной папке появится `build-info.txt`: фактические версии инструментов и контрольные суммы. Сумма архива из нашей сборки — `libbox_xcframework_zip_sha256` в `SOURCE-INFO.txt`. Совпала — вы собрали ровно то ядро, что у нас.

**Взять готовое.** `Libbox.xcframework.zip` приложен к релизу. Проверьте его по `SHA256SUMS` и распакуйте в `Frameworks`.

## Шаг 2. Свои идентификаторы

Создайте файл `Config/Signing-Selected.xcconfig`. Он подключается из `Config/Base.xcconfig` и в Git не хранится. Подставьте свои значения:

```
FMTLINK_BUNDLE_ID = com.example.fmtlink
FMTLINK_APP_GROUP = group.com.example.fmtlink
FMTLINK_TEAM_ID = <ваш Team ID>
FMTLINK_ASSOCIATED_DOMAIN =
FMTLINK_APP_ENTITLEMENTS = App/FMTLINK-NoLinks.entitlements
CODE_SIGN_STYLE = Automatic
FMTLINK_CODE_SIGN_IDENTITY = Apple Development
// Как в распространяемой сборке: временный импорт личной ссылки подписки.
SWIFT_ACTIVE_COMPILATION_CONDITIONS = $(inherited) FMTLINK_LEGACY_SUBSCRIPTION
```

Для сравнения: настройки нашей сборки — в `Config/Signing-Beta.xcconfig`. Team ID и профили в неё подставляет наш CI.

## Шаг 3. Собрать и поставить на iPhone

Сгенерируйте проект и откройте его в Xcode, выберите свой iPhone и нажмите Run:

```bash
scripts/ci/generate-project.sh          # FMTLINK.xcodeproj из project.yml
open FMTLINK.xcodeproj                  # выбрать iPhone, Run
```

Или без интерфейса Xcode:

```bash
xcodebuild -project FMTLINK.xcodeproj -scheme FMTLINK -configuration Release \
  -destination generic/platform=iOS -allowProvisioningUpdates archive
```

Если нужно только проверить, что всё собирается, подпись можно отключить:

```bash
xcodebuild -project FMTLINK.xcodeproj -scheme FMTLINK -configuration Release \
  -destination generic/platform=iOS CODE_SIGNING_ALLOWED=NO build
```

Тесты общей логики приложения:

```bash
cd Packages/FMTLINKKit && swift test
```

## Чего нет в архиве и почему

В архиве нет внутренних заметок разработки (`docs/`), правил для наших агентов, CI-workflow, скриптов работы с нашей учётной записью Apple, ключей, сертификатов, профилей и Team ID. Для сборки они не нужны. Скрипт `scripts/release/check-source-archive.sh` проверяет это перед каждой публикацией.

## Лицензии

Приложение целиком распространяется на условиях GPL-3.0-or-later. Подробно и простыми словами — в [README-LICENSE.md](README-LICENSE.md). Тексты лицензий — `COPYING` (GPL-3.0), `LICENSE` (Apache-2.0) и `NOTICE`.

## Вопросы

Не получается собрать? Напишите нам: help@fmtlink.net.

---

<a id="english"></a>

## English summary

This guide builds FMTLINK for iPhone from source and installs your own version on your own iPhone. The source of a TestFlight build is the [FMTLINK/fmtlink-ios-source](https://github.com/FMTLINK/fmtlink-ios-source/releases) release with the same number. Exact versions, build number and commit are in `SOURCE-INFO.txt`; if this guide disagrees with it, `SOURCE-INFO.txt` is right.

- **You need:** a Mac with the Xcode version from `SOURCE-INFO.txt`; Go and gomobile from `libbox/libbox.pin`, but only to build the core yourself; your own Apple account and identifiers. FMTLINK uses a Network Extension (`packet-tunnel-provider`). Which Apple accounts provide it is decided by Apple. Our signing keys are not needed and are not included.
- **Step 1, core:** run `scripts/libbox/build.sh` (it fetches the pinned unmodified sing-box tag and checks the commit), or take `Libbox.xcframework.zip` from the release and verify it with `SHA256SUMS`. The build is reproducible byte for byte.
- **Step 2, identifiers:** create `Config/Signing-Selected.xcconfig` with your bundle ID, App Group and Team ID (template above).
- **Step 3, build:** `scripts/ci/generate-project.sh`, then open `FMTLINK.xcodeproj` in Xcode and Run, or use the `xcodebuild` commands above.
- **Licences:** see [README-LICENSE.md](README-LICENSE.md), `COPYING`, `LICENSE`, `NOTICE`. Questions: help@fmtlink.net.
