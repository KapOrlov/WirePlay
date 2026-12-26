# WirePlay

<div lang="ru">

**Бесплатная тестовая версия** · Windows x64 · Android по USB · [English](#english)

<p align="center">
  <a href="https://github.com/KapOrlov/WirePlay/releases/download/v0.5.16/WirePlay-0.5.16-win64.zip"><img src="images/download.png" width="232" alt="Скачать WirePlay 0.5.16 для Windows x64 · Download WirePlay for Windows"></a>
</p>

<p align="center">Распакуйте ZIP целиком и запустите <strong>WirePlay.exe</strong>.<br>
<a href="#как-подключить-телефон">Пошаговая инструкция</a> · <a href="LICENSE.txt">Лицензия</a></p>

WirePlay показывает экран телефона на компьютере. Подключите Android по USB, откройте игру и назначьте клавиши на экранные кнопки. Например, можно двигаться по диагонали с помощью W и D и одновременно наводить навык мышью.

Все функции бесплатны. Интерфейс на русском языке. Попробовать управление можно даже без телефона.

<p align="center">
  <a href="images/launcher.png"><img src="images/launcher.png" width="31%" alt="Игра и управление · Game controls"></a>
  &nbsp;
  <a href="images/dex.png"><img src="images/dex.png" width="31%" alt="Второй экран Samsung DeX · Samsung DeX desktop"></a>
  &nbsp;
  <a href="images/files.png"><img src="images/files.png" width="31%" alt="Передача файлов · File transfer"></a>
</p>

<p align="center"><em>Игра, Samsung DeX и файлы · <span lang="en">Game, Samsung DeX and Files</span></em></p>

## Управление в игре

Панель открывается по **Ctrl + ]** или **Ctrl + Ъ**. Нажмите **F10**, чтобы изменить раскладку, или **F12**, чтобы ввести текст. В узком окне дополнительные кнопки находятся в меню **⋮**.

<p align="center">
  <a href="images/panel.png"><img src="images/panel.png" width="100%" alt="Панель игры, редактор и ввод текста · In-game toolbar, key mapper and text input"></a>
</p>

<p align="center"><em>Три вида панели · <span lang="en">Game, key mapping and text input</span></em></p>

## Что можно сделать в WirePlay

- **Настроить ходьбу и прицеливание.** Выберите «Игра → MMORPG». После подключения нажмите F10, затем F5 и щёлкните по центру игрового джойстика. Потяните за край круга, чтобы изменить радиус. Назначьте на навык клавишу 1 и убедитесь, что рядом с ней появилась стрелка ↗. Нажмите F10 и F8. Удерживайте 1, ведите мышью и двигайтесь с помощью WASD. Shift увеличивает ход стика.
- **Посмотреть частоту кадров.** Выберите «Нативное» и лимит 120 FPS. Во время игры нажмите F9. Вверху появятся размер изображения и частота вывода на ПК. Фактическая частота зависит от игры, телефона и компьютера.
- **Открыть второй экран.** На совместимом Samsung выберите «Samsung DeX», задайте разрешение и нажмите «Открыть второй экран по USB». Набор возможностей зависит от прошивки.
- **Скопировать файл на ПК.** Выберите «Файлы», подключите телефон, выделите нужный файл и нажмите «На ПК…». Если трансляция не нужна, оставьте «Показывать экран» выключенным.

## Как подключить телефон

1. На компьютере нажмите зелёную кнопку [«Скачать ZIP»](#wireplay). Прочитайте [лицензию](LICENSE.txt), распакуйте архив целиком и откройте `WirePlay.exe`. Оставьте папку `engine` рядом с программой.
2. На телефоне включите отладку по USB в настройках разработчика. Подключите телефон кабелем с передачей данных. Разрешите отладку только для своего компьютера.
3. В WirePlay выберите «Игра» и нажмите «Подключить телефон по USB». Нажмите **Ctrl + ]** (на русской раскладке **Ctrl + Ъ**), чтобы показать панель. F10 открывает редактор клавиш, F8 захватывает мышь, Esc освобождает курсор.

**Как обновить приложение?** В 0.5.16 и новее нажмите «Проверить обновления» → «Скачать». WirePlay загрузит ZIP с официального GitHub в «Загрузки» и проверит размер и SHA-256. Нажмите кнопку повторно во время загрузки для отмены. Когда ZIP будет готов, нажмите «Показать в папке».

В 0.5.14 и 0.5.15 нажмите «Проверить обновления» → «Открыть выпуск» и скачайте ZIP для Windows x64 на GitHub. В 0.5.13 откройте [страницу выпусков](https://github.com/KapOrlov/WirePlay/releases) вручную.

Закройте WirePlay и распакуйте новую версию в отдельную папку. Чтобы сохранить раскладки и настройки, скопируйте из старой папки `profiles`, `settings.ini` и `dex.ini`, если они есть, рядом с новым `WirePlay.exe`. Запустите его и проверьте номер версии. Если вы пользуетесь ярлыком, обновите его путь.

## Нашли ошибку или хотите что-то предложить?

[Напишите на GitHub](https://github.com/KapOrlov/WirePlay/issues/new). Укажите версии WirePlay, Windows и Android, выбранный режим и шаги, после которых возникла проблема. Если не работает сочетание клавиш, укажите, в каком порядке вы их нажимали и был ли включён захват мыши.

<details>
<summary>Какие данные получает GitHub?</summary>

WirePlay проверяет обновления при первом открытии главного окна и затем не чаще раза в сутки, пока оно открыто и не свёрнуто. Выключите «Проверять раз в сутки», чтобы оставить только ручную проверку. Проверка сама ничего не скачивает. Загрузка начинается по нажатию кнопки. Установка выполняется вручную.

При проверке GitHub получает IP-адрес, версию WirePlay и сетевые данные запроса. Программа не отправляет на GitHub изображение с телефона, содержимое буфера обмена, раскладки или журналы. Перед публикацией сообщения об ошибке уберите личные данные.

</details>

## Как поделиться приложением

Отправьте друзьям [ссылку на официальную страницу выпусков](https://github.com/KapOrlov/WirePlay/releases). Там они смогут скачать WirePlay бесплатно.

Исходный код WirePlay закрыт. Продажа, изменение и повторная раздача файлов программы, в том числе бесплатно, запрещены с учётом исключений из [лицензии](LICENSE.txt). При первом запуске после ознакомления с условиями вы принимаете их.

WirePlay использует FFmpeg и libusb на условиях GNU LGPL 2.1 или более поздней версии. [Исходники этих библиотек и сценарии сборки](https://github.com/KapOrlov/WirePlay/releases/download/v0.5.16/WirePlay-0.5.16-third-party-sources.zip) доступны отдельно.

© 2026 KapOrlov

</div>

---

<div lang="en">

## English

[Download for Windows ↑](#wireplay) · [Русский](#wireplay)

WirePlay mirrors your Android screen on a Windows PC over USB. Open a game on your phone and map keyboard keys to its touch controls. You can move diagonally with W and D while aiming a skill with the mouse.

**All features are free.** This is a test version for 64-bit Windows. The interface is in Russian. Select **Проверить без телефона** to try the controls without connecting a phone.

### Try it out

- **Move and aim at the same time.** Select Игра → MMORPG. Once connected, press F10, then F5 and click the center of the virtual joystick. Drag the rim to adjust its radius. Bind 1 to a skill marked ↗. Press F10 to finish and F8 to capture the mouse. Hold 1 to aim with the mouse while moving with WASD. Hold Shift to extend the joystick range.
- **Check the frame rate.** Select Нативное (native resolution) and a 120 FPS limit. Press F9 to see the picture size and frame rate on the PC. Actual performance depends on your game, phone and computer.
- **Use a second screen.** On supported Samsung devices, select Samsung DeX, pick a resolution and click Открыть второй экран по USB. Available features depend on the phone firmware.
- **Copy a file.** Select Файлы, connect the phone, select a file and click На ПК… to save a copy on your computer.

### Connect or update

1. Click the green [Download button](#wireplay). Read the [license in Russian](LICENSE.txt), extract the entire ZIP and run `WirePlay.exe`. Keep the `engine` folder next to it.
2. Turn on USB debugging in Android developer options. Connect your phone using a USB data cable. Only authorize a computer you trust.
3. Select Игра and click Подключить телефон по USB. Press **Ctrl + ]** to show the toolbar, F10 to map keys, F12 to type, F8 to capture the mouse and Esc to release it.

**Already using WirePlay?** In 0.5.16 and later, click Проверить обновления (Check for updates) → Скачать (Download). WirePlay saves the ZIP from the official GitHub release to Downloads and checks its size and SHA-256. Click the button again during download to cancel. Once ready, click Показать в папке (Show in folder).

In 0.5.14 and 0.5.15, click Проверить обновления → Открыть выпуск (Open release) to download the Windows x64 ZIP on GitHub. For 0.5.13, go directly to [Releases](https://github.com/KapOrlov/WirePlay/releases).

Close WirePlay and extract the new version into a separate folder. Copy your old `profiles` folder, `settings.ini` and `dex.ini`, if present, next to the new `WirePlay.exe`. Run it and check the version. Update your shortcut if you use one.

### Found a bug or have an idea?

[Open an issue](https://github.com/KapOrlov/WirePlay/issues/new). Include your WirePlay, Windows and Android versions, the mode you selected and the steps to reproduce the problem.

<details>
<summary>What information does GitHub receive?</summary>

WirePlay checks for updates on first launch and at most once every 24 hours while its main window is open and not minimized. Turn off Проверять раз в сутки to switch to manual checks. Downloads start only when requested. Installation is manual.

GitHub receives your IP address, WirePlay version and network request data. WirePlay does not send GitHub your phone screen, clipboard, key mappings or logs. Remove personal information before posting an issue.

</details>

### Share WirePlay

Share only the [official releases page](https://github.com/KapOrlov/WirePlay/releases). WirePlay is free to download and closed source. Selling, modifying or redistributing the program, even for free, is prohibited subject to the exceptions in the [license](LICENSE.txt). You accept the terms by running the program after reviewing them.

WirePlay uses FFmpeg and libusb under GNU LGPL 2.1 or later. Their [source code and build scripts](https://github.com/KapOrlov/WirePlay/releases/download/v0.5.16/WirePlay-0.5.16-third-party-sources.zip) are available separately.

© 2026 KapOrlov

</div>
