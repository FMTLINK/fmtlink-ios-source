# FMTLINK для iPhone — исходный код каждой сборки

[English below](#english)

FMTLINK — приложение для защищённого подключения к интернету. Его сделали для друзей и семьи владельца сервиса: включаете одной кнопкой, и трафик идёт через серверы FMTLINK. Сейчас приложение для iPhone проверяет небольшая группа приглашённых людей через Apple TestFlight.

В этом репозитории лежит **полный исходный код каждой сборки**, которую мы раздаём. Внутри приложения работает sing-box (libbox) — открытое сетевое ядро под лицензией GNU GPL-3.0-or-later. Поэтому всё приложение распространяется на тех же условиях, и вы можете получить, изучить и собрать его код.

## Где исходник моей сборки

1. **Узнайте номер сборки.** В FMTLINK откройте «Ещё → О приложении → Лицензии открытого ПО → FMTLINK». Кнопка «Исходный код FMTLINK 0.1.0 (12)» показывает версию и номер сборки и сразу ведёт на нужную страницу. Номер виден и в TestFlight, рядом с названием приложения.
2. **Откройте релиз с этим номером** в разделе [Releases](https://github.com/FMTLINK/fmtlink-ios-source/releases). Метка релиза — `v<версия>-b<сборка>`, например `v0.1.0-b12` для версии 0.1.0, сборки 12.
3. **Скачайте файлы из блока Assets** этого релиза:
   - `fmtlink-ios-<версия>-b<сборка>-source-<коммит>.tar.gz` — исходный код приложения и сетевого расширения, проект и скрипты сборки;
   - `sing-box-v1.13.21-628cb31.tar.gz` — исходный код ядра sing-box той версии, что внутри сборки, без изменений;
   - `sing-box-v1.13.21-628cb31-go-modules.tar.gz` — исходный код всех Go-зависимостей ядра, чтобы собрать его без доступа к сторонним серверам;
   - `Libbox.xcframework.zip` — готовое ядро из нашей сборки. Его можно собрать заново из исходника, результат совпадёт байт в байт;
   - `SHA256SUMS` — контрольные суммы, чтобы проверить, что файлы не повреждены.

Код лежит в архивах релизов, а не в ветках: так у каждой сборки свой неизменный набор файлов. В ветке `main` — только этот README и текст лицензии (`COPYING`).

## Как собрать свою версию

Пошаговая инструкция — файл `BUILD.md` в архиве каждой сборки и на метке этой сборки в репозитории, например [BUILD.md для 0.1.0 (12)](https://github.com/FMTLINK/fmtlink-ios-source/blob/v0.1.0-b12/BUILD.md). Понадобится Mac с Xcode и своя учётная запись Apple. Наши ключи подписи для этого не нужны. Какие учётные записи Apple позволяют ставить приложения с Network Extension, решает Apple.

## Ваши права — простыми словами

Приложение целиком распространяется на условиях **GNU GPL версии 3 или более поздней** ([COPYING](COPYING)). Наш собственный код также доступен по лицензии Apache-2.0. Это значит, что вы можете:

- **запускать** приложение для любых целей;
- **изучать**, как оно устроено, и **изменять** его;
- **собрать и поставить** свою версию на свой iPhone;
- **передавать** копии — исходные и изменённые — на тех же условиях GPL, вместе с исходным кодом.

Ни условия Apple TestFlight, ни условия бета-теста FMTLINK эти права не ограничивают. Если какое-то условие с ними расходится, действует лицензия. Исходный код сборки доступен бесплатно, пока мы её раздаём, и не меньше трёх лет после. Приложение предоставляется «как есть», без гарантий, в пределах, допускаемых законом.

## Чем этот репозиторий не является

- **Не форк sing-box.** Ядро sing-box входит в приложение без изменений. Мы только собираем его с нужным набором модулей, и этот набор указан в архиве.
- **Не связан с автором sing-box.** Название «sing-box» принадлежит его автору, nekohasekai. FMTLINK не связан с ним и не получал от него одобрения.
- **Не место для разработки.** Здесь только опубликованные исходники розданных сборок. Задачи и запросы на изменения здесь не принимаем.

## Вопросы

Напишите нам: help@fmtlink.net.

---

<a id="english"></a>

# FMTLINK for iPhone — source code of every build

FMTLINK is an app for a protected internet connection, made for the friends and family of the people who run the service: one button, and your traffic goes through FMTLINK's servers. The iPhone app is currently being tested by a small group of invited people through Apple TestFlight.

This repository holds **the complete source code of every build we distribute**. The app contains sing-box (libbox), an open network core licensed under GNU GPL-3.0-or-later, so the whole app is distributed under the same terms, and you can get, study and build its code.

## Where is the source of my build

1. **Find your build number.** In FMTLINK open “Ещё → О приложении → Лицензии открытого ПО → FMTLINK” (More → About → Open-source licences → FMTLINK). The button “Исходный код FMTLINK 0.1.0 (12)” shows the version and build and opens the right page. TestFlight also shows the build number next to the app name.
2. **Open the release with that number** under [Releases](https://github.com/FMTLINK/fmtlink-ios-source/releases). Release tags are `v<version>-b<build>`, for example `v0.1.0-b12`.
3. **Download the files under Assets:** the app source archive, the unmodified sing-box source of the bundled version, the source of all Go dependencies of the core (to build without third-party servers), the `Libbox.xcframework.zip` core from our build (it can be rebuilt from source byte for byte), and `SHA256SUMS`.

The code is in release archives, not in branches, so every build has its own fixed set of files. The `main` branch contains only this README and the licence text (`COPYING`).

## Build your own version

Step-by-step guide: `BUILD.md` in every source archive and on the build's tag in this repository, for example [BUILD.md for 0.1.0 (12)](https://github.com/FMTLINK/fmtlink-ios-source/blob/v0.1.0-b12/BUILD.md). You need a Mac with Xcode and your own Apple account. Our signing keys are not needed. Which Apple accounts allow installing apps with a Network Extension is decided by Apple.

## Your rights, in plain words

The app as a whole is distributed under the **GNU GPL, version 3 or any later version** ([COPYING](COPYING)). Our own code is also available under Apache-2.0. You may:

- **run** the app for any purpose;
- **study** how it works and **change** it;
- **build and install** your own version on your own iPhone;
- **share** copies, original or modified, under the same GPL terms, together with the source code.

Neither Apple's TestFlight terms nor FMTLINK's beta terms restrict these rights. Where any term conflicts with them, the licence prevails. The source of a build is available free of charge for as long as we distribute that build and for at least three years afterwards. The app is provided “as is”, without warranty, to the extent permitted by law.

## What this repository is not

- **Not a fork of sing-box.** The sing-box core is included without modification. We only build it with a chosen set of modules, listed in the archive.
- **Not affiliated with the author of sing-box.** The name “sing-box” belongs to its author, nekohasekai. FMTLINK is not affiliated with or endorsed by them.
- **Not a development repository.** It contains only the published source of distributed builds. Issues and pull requests are not accepted here.

## Questions

Write to us: help@fmtlink.net.
