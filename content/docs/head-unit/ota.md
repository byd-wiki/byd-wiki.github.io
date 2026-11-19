---
title: OTA
type: docs
weight: 20
prev: /docs/head-unit/firmware
next: /docs/head-unit/devtools
---

## OTA

**OTA** (Over-The-Air) - совокупность обновлений для разнообразных электронных блоков автомобиля (может включать в себя и обновление мультимедиа). Автомобиль периодически проверяет актуальность установленной OTA на серверах `BYD`. Это основной путь получения обновлений ПО автомобиля для жителей Китая. Начиная с прошивки `2505` (23-й чипсет) возможность получения OTA получили и жители всех остальных стран.

Запросить OTA можно и вручную - в меню `Settings > DiLink > Version > Vehicle version`. Начиная с версии прошивки `2510` визуально показывает прогресс запроса обновления, если прошивка ниже `2510` - то необходимо запросить обновление, ничего не нажимать на планшете 2-3 минуты, затем снова нажать кнопку запроса обновления. В итоге будет отображена текущая версия ОТА, либо появится окошко с предложением установить более новую версию. 

В сети описаны разнообразные методы *форсирования* получения ОТА, однако лично мне ни один из них не помог:
- возврат к прошивке `2505` и инициация запроса ОТА
- перед запросом OTA отключить GPS в меню `Settings > DiLink > General > Apps > Privacy > Location Access = OFF`
- с использованием утилиты [App Manager](/apk/AppManager_443.apk) принудительно остановить и очистить данные следующих приложений *Dynamic system updates, System updates, Otaserver, Update*, после чего перезагрузить ГУ и запросить OTA
- [смена ДНС](/docs/head-unit/adb) на китайский (возможно дополнительно с отключением GPS) и инициация запроса OTA
- перезапуск приложения *otaupdate* с помощью [ADB](/docs/head-unit/adb):

```shell
adb shell pm disable-user --user 0 com.byd.otaupdate
adb shell pm enable com.byd.otaupdate
```

Если включен режим [ADB](/docs/head-unit/adb), то в логах в момент запроса OTA можно наблюдать следующие статусы (фильтр по `OTA_GCY_UPGRADE*`):

```
104 = vehicle up to date
111 = unupgradable version
```

Узнать, ведется ли сейчас рассылка `OTA` для своего автомобиля, можно на официальном ресурсе `BYD` (требуется ввести VIN-номер):

- Модели *BYD*: https://csccim.byd.com/H5/mobile/otaQuery
- Модели серии *Denza* (D9, N7, Z9): https://csccim.tengshiauto.com/H5/mobile/otaQuery
- Модели серии *Leopard* (3, 7, 5, 8): https://csccopen.fangchengbao.com/im/H5/mobile/otaQuery
- Модели Yangwang: https://csccim.yangwangauto.com/H5/mobile/otaQuery


## Ошибка установки OTA

1. Система видит новую `OTA`, но скачивание намертво висит на "*Downloading update package 0%*":

Причина: В прошивках 2602+ системный загрузчик (`com.byd.otaupdate`) требует сотовый канал телематики (`APN3`). На родной eSIM за пределами Китая он не работает, поэтому по Wi-Fi машина видит версию, но скачивание блокирует. Решение - подменить загрузчик на версию без проверки `APN3`:

- Открываем [ADB](/docs/head-unit/adb)
- Устанавливаем на ГУ утилиту [OTA Tool](/apk/OTA_Tool.apk), при первом запуске разрешаем приложению доступ к отладке ADB
- В приложении нажимаем по очереди:
  - Clear OTA cache (очистит зависший кэш)
  - Install old working OTA downloader (ставит загрузчик без проверки APN3). Если появляется сообщение "FAILED — Staged installation was not accepted: Success. Reboot device...", то это является нормальным состоянием на данном этапе
- Перезагружаем ГУ путем удержания в течение 10-15 секунд регулятора громкости на центральной консоли
- Снова запускаем процедуру проверки обновлений (`OTA`).

2. Установка `OTA` завершается с ошибкой:

{{< callout type="error" >}}
  Upgrading failed. Please try again. If the second try still fails, please contract the official customer service hotline 400-830-3666 or the authorized service store
{{< /callout >}}

Можно попробовать установить `OTA` повторно. Если не поможет, то ждать следующей `OTA`.
