<p align="center">
  <img src="assets/alpa-hero.svg" width="100%" alt="ALPA Android — VPN-клиент">
</p>

<p align="center">
  <a href="https://github.com/bunkerovod/ALPA-Android/releases/tag/v0.7.6"><img alt="ALPA 0.7.6" src="https://img.shields.io/badge/ALPA-v0.7.6-0F766E?style=for-the-badge"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&amp;logo=android&amp;logoColor=white">
  <img alt="Build 38" src="https://img.shields.io/badge/build-38-16556A?style=for-the-badge">
</p>

# ALPA Android

**ALPA** — самостоятельный VPN-клиент для Android с движком Xray, пользовательскими подписками, диагностикой и управлением профилями. Приложение не предоставляет готовые VPN-подписки: подключите свой совместимый профиль или подписку.

## Скачать 0.7.6

- **[Скачать подписанный APK из GitHub](https://github.com/bunkerovod/ALPA-Android/releases/download/v0.7.6/ALPA-Android.apk)**
- [Скачать напрямую из Telegram](https://t.me/alpa_public/22)
- [Описание выпуска, контрольные суммы и лицензии](https://github.com/bunkerovod/ALPA-Android/releases/tag/v0.7.6)

**Требования:** Android 8.0 (API 26) или новее. Для подключения необходим совместимый профиль или подписка.

## Реальный интерфейс

<p align="center">
  <img src="assets/screenshots/connection.png" width="31%" alt="Реальное подключение Public ALPA через Xray">
  <img src="assets/screenshots/speed.png" width="31%" alt="Реальный экран измерения скорости">
  <img src="assets/screenshots/dns.png" width="31%" alt="Реальный экран сравнения DNS">
</p>

<p align="center"><sub>Настоящие скриншоты опубликованной Public ALPA 0.7.6 (build 38) на Android-устройстве, не макеты. Подключение подтверждено через тестовую подписку; экраны измерения показаны до запуска замера. На момент снимка проверка обновлений приложения не завершилась.</sub></p>

## Возможности

| Функция | Что она делает |
|---|---|
| **Профили Xray** | Импорт совместимой HTTPS-подписки и выбор профиля. |
| **Smart Auto (бета)** | Подбор доступного профиля при сбое; совместимость зависит от профиля. |
| **GEO** | Контроль целостности географических данных и обновление через VPN. |
| **Диагностика** | Подтверждение состояния соединения, сравнение DNS и наблюдение за трафиком Xray. |

## Проверка выпуска

На реальном Android-устройстве подтверждены импорт подписки с тремя профилями, обычное VPN-подключение, защищённый HTTPS через Xray, реальный трафик и штатное отключение. Совместимость со всеми сторонними подписками и операторами не гарантируется.

## Установка

1. Скачайте официальный APK.
2. Сверьте SHA-256 по файлу `SHA256SUMS.txt` из релиза.
3. Установите APK на Android, разрешив установку для выбранного источника.
4. Добавьте свою подписку, выберите профиль и подтвердите системное разрешение VPN.

## Лицензии

Этот репозиторий предназначен для распространения релизов. ALPA использует сторонние открытые компоненты, включая Xray. Применимые лицензионные уведомления, соответствующие исходники распространяемых открытых библиотек и сведения об изменениях приложены к [выпуску](https://github.com/bunkerovod/ALPA-Android/releases/tag/v0.7.6). Собственный полный исходный код ALPA не опубликован.

---

<p align="center"><strong>ALPA</strong> · BunkerovoD<br><sub>Разработка продолжается.</sub></p>
