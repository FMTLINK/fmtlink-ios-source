# FMTLINK для iPhone — исходный код сборок / build source code

**RU.** Здесь публикуется полный соответствующий исходный код каждой
распространяемой сборки приложения FMTLINK для iPhone (GNU GPL-3.0 §6(d)).
Исходники лежат не в ветке, а в **архиве каждого release**:
https://github.com/FMTLINK/fmtlink-ios-source/releases

Tag'и этого репозитория (`v<версия>-b<номер сборки>`, например `v0.1.0-b12`)
указывают на служебный коммит с этим README. Номер сборки — тот, что виден в
TestFlight и в приложении («Ещё → О приложении»). Коммит, из которого собрана
сборка, назван в описании release и в `SOURCE-INFO.txt` архива.

Приложение как объединённая работа распространяется на условиях
GPL-3.0-or-later ([COPYING](COPYING)); файлы FMTLINK — Apache-2.0 (`LICENSE` в
архиве). Как собрать и поставить свою версию на свой iPhone — `BUILD.md` в
архиве. В приложение входит sing-box (libbox) без изменений; FMTLINK не связан
с проектом sing-box и не одобрен его авторами.

**EN.** This repository publishes the complete corresponding source of each
distributed build of FMTLINK for iPhone (GNU GPL-3.0 §6(d)). The source is in
the **archive attached to each release**, not in a branch. Tags here
(`v<version>-b<build>`) point to a service commit containing this README; the
source commit of each build is named in its release notes and
`SOURCE-INFO.txt`. The app as a combined work is GPL-3.0-or-later
([COPYING](COPYING)); FMTLINK files are Apache-2.0. How to build and install
your own version: `BUILD.md` in the archive. FMTLINK is not affiliated with or
endorsed by the sing-box project or its authors.
