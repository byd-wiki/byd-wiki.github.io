---
title: ADB
type: docs
weight: 30
prev: /docs/head-unit/recovery
next: /docs/head-unit/logcontrol
---

**ADB** (Android Debug Bridge) - это инструмент, который позволяет управлять системой ГУ через компьютер. Как правило, он нужен разработчикам для отладки приложений.

## Активация ADB

Меню [LogControlAndTestTools](/docs/head-unit/logcontrol), в котором в том числе содержатся и настройки ADB, скрыто за QR-кодом. До ноября 2025 года QR-код сканировался за оплату, но в настоящее время выпущено несколько приложений, помогающих обойти QR-код:

- [BYD ADB Door v0.4](/apk/adb/BYD-ADB-Door-0.4.apk)
- [Di ADB Assistant v1.5.15](/apk/adb/Di_ADB_Assistant_1.5.15.apk)
- [Didi Song Toolbox v1.3.0](/apk/adb/Didi_Song_Toolbox-v1.3.0.apk)
- [DiLink5 ADB OPEN](/apk/adb/DiLink5-ADB-OPEN.apk)
- [DiLink5 ADB ANAS](/apk/adb/DiLink5-ADB-ANAS.apk)
- [DiLink3 BYDV3wadb.apk](/apk/adb/BYDV3wadb.apk) - только для DiLink v3

Для открытия `ADB` нужно зайти в раздел **TestTools** и включить два режима как на фото ниже:
![Раздел TestTools](./adb_open2.png "Раздел TestTools")

Старый алгоритм (платное открытие `ADB`):

1. Устанавливаем и запускаем программу для смены DNS - [dnschanger-1324.apk](/apk/dnschanger-1324.apk)
2. В строке **DNS1** прописываем `180.76.76.76` и нажимаем **START**
3. Заходим в звонки (должен быть сопряжен телефон по Bluetooth) и вводим USSD-код `*#91532547#*`
4. Получаем QR-код. Если вверху видна ошибка **Network is not connected**, то включите DNS заново
5. Отправляем QR-код исполнителю, оплачиваем услугу
   {{< callout type="info" >}}
   Срок действия QR-кода 300 секунд, заранее договоритесь с исполнителем
   {{< /callout >}}

Режим `ADB` слетает при выполнении сброса к заводским настройкам, а также, если версия прошивки 2026 и старше, то и при перезагрузке планшета.

## ADB и прошивка 2606+

Начиная с прошивки 2606, ABD деактивируется при каждом выключении машины. Найдено обходное решение с использованием [BYDMate](/docs/software) - после открытия ADB, не выключая машину и не перезагружая ГУ, активировать опцию в BYDMate, в последующем ADB будет активироваться автоматически при наличии активного WiFi соединения.

## Использование ADB

### С компьютера

Скачиваем и устанавливаем ADB на компьютер отсюда https://developer.android.com/tools/adb.

Распаковать, подключить машину и лаптоп к одному WiFi, открыть командную строку в распакованной папке, ввести команду:

```shell
adb connect IP_АДРЕС_МАШИНЫ
```

Далее в этом же окне командной строки можно вводить другие команды.

### Со смартфона (iPhone)

Устанавливаем приложение [iSH Shell](https://apps.apple.com/us/app/ish-shell/id1436902243)

При первом запуске надо писать:

```shell
apk update
apk add android-tools
```

А далее - как на ПК `adb connect ...` и т.д.

## Logcat

**Logcat** - инструмент для сбора логов с Android-устройств и приложений.

Можно установить [Logcat Reader](https://github.com/darshanparajuli/LogcatReader) на ГУ, с помощью adb дать права на доступ к системным логам, после можно в приложении смотреть логи, экспортировать их в .txt.

## Идентификация приложения

Чтобы узнать, какое приложение отображается на планшете в текущий момент, можно воспользоваться командами:

```shell
adb shell dumpsys window windows | grep -E 'mObscuringWindow'
# либо
adb shell dumpsys window windows | grep -E 'mCurrentFocus|mFocusedApp|mInputMethodTarget|mSurface'
```

## Клонирование экрана

Можно "клонировать" экран планшета авто. Устанавливаем на свой ноутбук/ПК [scrcpy](https://github.com/Genymobile/scrcpy), подключаемся к автомобилю по ADB, запускаем _scrcpy_.

Если изображение окажется слишком крупным, можно подобрать масштаб с помощью ключа `-m`, например:

```shell
./scrcpy -m 1496
```
