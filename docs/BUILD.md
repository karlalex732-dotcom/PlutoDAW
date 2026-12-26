# Как собрать Pluto DAW Eclipse 612

[Релиз 0.6.0 Alpha](https://github.com/karlalex732-dotcom/PlutoDAW/releases/tag/v0.6.0-eclipse) · [Скачать исходники](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse/Pluto-Eclipse-source.zip)

Код приложения, сценарии сборки и исходные архивы кодеков находятся в **Pluto-Eclipse-source.zip**. Автоматические архивы GitHub с названием Source code содержат только файлы репозитория на момент создания тега.

SHA-256 архива Pluto-Eclipse-source.zip

    a1cc82999c6a1bad91024bb20f7d542634b0a7297d4ae41b203b7b3b291b3a60

## Windows x64

1. Распакуйте архив в каталог с коротким путём и откройте README.txt.
2. Соберите кодеки по инструкции из архива. Проверьте расположение tools/ffmpeg/bin/ffmpeg.exe.
3. Распакуйте LLVM-MinGW UCRT 20261215 в указанную в README папку и выполните `.\build-eclipse.ps1` в PowerShell.
4. Программа появится в build/Pluto-Eclipse.exe. В портативной версии сохраняйте рядом папку tools. Для импорта внешних проектов требуется среда Python 3.12.

## Apple Silicon

[Сценарий сборки](../.github/workflows/eclipse-mac.yml) использует тот же архив и проверяет его SHA-256. В нём также записаны изменения для macOS, которые нужно применить перед компиляцией. Это дополнение к инструкции Windows внутри архива.

Используйте Mac с Xcode, CMake и Python 3. После применения изменений из шага проверки архива перейдите в каталог Pluto-Eclipse-source и выполните команды сборки и тестов из сценария. Для создания установщика выполните шаги подготовки кодеков, Python и упаковки. В каталоге dist/macos-arm64 появится установщик .pkg для arm64. Приложение подписывается локально (ad hoc), без Developer ID и нотариального заверения Apple.

## Лицензия

Pluto DAW распространяется на условиях GPLv3. В архиве прилагаются LICENSE.txt, THIRD_PARTY_NOTICES.txt и лицензии компонентов. Для сторонних компонентов действуют их собственные условия.
