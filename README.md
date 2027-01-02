<p align="center">
  <img src="media/lumen.jpg" width="100%" alt="Lumen — VPN-клиент для Windows, Android и Linux">
</p>

<p align="center">
  <a href="https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-win-x64-setup.exe"><img src="media/windows.png" width="31%" alt="Скачать Lumen для Windows x64, EXE"></a>
  &nbsp;
  <a href="https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-android.apk"><img src="media/android.png" width="31%" alt="Скачать Lumen для Android 9 и новее, APK"></a>
  &nbsp;
  <a href="https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-linux-amd64.deb"><img src="media/linux.svg" width="31%" alt="Скачать Lumen для Ubuntu 24.04 x64, DEB"></a>
</p>

<p align="center">
  <a href="https://github.com/XDESEC/lumen-releases/releases/latest"><b>Последний выпуск</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/XDESEC/lumen-releases/releases/download/v0.19.34/Lumen-Nodes-Music.mp4">Смотреть с музыкой · 27 с · 60 кадров/с</a> &nbsp; · &nbsp;
  <a href="https://github.com/XDESEC/lumen-releases/releases">Все версии</a>
</p>

## Linux x86-64

| Система | Скачать |
| --- | --- |
| Ubuntu 24.04 и совместимые системы | [DEB](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-linux-amd64.deb) |
| Fedora и совместимые системы | [RPM](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-linux-x86_64.rpm) |
| Arch Linux и производные | [PKG.TAR.ZST](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-linux-x86_64.pkg.tar.zst) |
| Переносная версия | [AppImage](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-linux-x86_64.AppImage) |
| Переносная версия без FUSE | [TAR.XZ](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.45/Lumen-0.19.45-linux-x86_64.tar.xz) |

Выберите один формат. Для TUN удобнее системный пакет. В переносных сборках компонент TUN устанавливается отдельно. Требуется glibc 2.34 или новее.

## Первое подключение

1. Установите Lumen. Для Ubuntu 24.04 x64 выполните в папке загрузок `sudo apt install ./Lumen-0.19.45-linux-amd64.deb`. Для Android 9 и новее нужен 64-разрядный процессор ARM64 или x86‑64.
2. Добавьте ссылку на подписку или импортируйте конфигурацию своего сервера. В приложение не входят серверы или подписки.
3. На главной нажмите **Пинг**, выберите сервер и запустите VPN. При первом подключении подтвердите системный запрос.

## Lumen в действии

[![Анимация «Узлы» — сервер нагревается при росте трафика. Открыть ролик о Lumen](media/nodes-hq.webp)](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.34/Lumen-Nodes-Music.mp4)

[**▶ От выбора сервера до подключения к VPN**](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.34/Lumen-Nodes-Music.mp4) · 27 с · Full HD · 60 кадров/с · [Без музыки](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.34/Lumen-Nodes.mp4)

В «Узлах» сервер нагревается, когда растёт скорость передачи данных. Посмотрите и [другие оформления](https://github.com/XDESEC/lumen-releases/releases/download/v0.19.34/Lumen-Showcase.mp4) — «Атлас», «Друзья» и «Классика».

## Возможности

| | |
| --- | --- |
| **Избранное** | Отметьте звёздочкой серверы из разных подписок. В «Узлах» выберите «Избранное» на главной, чтобы проверить их пинг вместе. |
| **Серверы** | Измеряйте задержку всей подписки или отдельного сервера. Ищите по стране, протоколу и тегам. |
| **Маршрутизация** | Выберите приложения для VPN и прямого доступа. Настройте DNS, GeoIP и GeoSite. |
| **Windows** | Переключайтесь между TUN и системным прокси. Управляйте подключением из трея. |
| **Android** | Подключайтесь через виджет. Следите за сервером и скоростью в уведомлении. На Android 10+ используйте правила Xray `process` по имени пакета. |
| **Linux** | Используйте TUN или системный прокси GNOME. Настройте автозапуск, Kill Switch и правила для приложений. |

<details>
<summary><b>Обновление и проверка файлов</b></summary>

Откройте настройки обновлений Lumen или скачайте файл для своей платформы в [последнем выпуске](https://github.com/XDESEC/lumen-releases/releases/latest). Для обновления Android установите APK поверх текущей версии с той же подписью.

В [общем выпуске 0.19.45](https://github.com/XDESEC/lumen-releases/releases/tag/v0.19.45) доступны установщик Windows, APK Android и пять форматов для Linux x86-64. Lumen выбирает файл для вашей платформы.

Чтобы проверить скачанный файл, сравните его SHA-256 с `SHA256SUMS.txt` в выпуске. В PowerShell используйте `Get-FileHash` с путём к файлу.

</details>
