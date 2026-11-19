---
title: TestTools
weight: 10
prev: /docs/head-unit/logcontrol/logcontrolswitch
next: /docs/head-unit/logcontrol/advanced
---


![Раздел TestTools](./testtools.png "Раздел TestTools")

#### 1. Cloud Service APP test page

> com.byd.cota/com.byd.yqzx.test.TestMainActivity

![Cloud Service APP test](./cloudservicetest.png "Cloud Service APP test")


Раздел **Basic information** содержит параметры среды, на которые опирается приложение Cloud Service, ответственное за связь с облаком BYD:

1. Исполнение: `false` - для внутреннего рынка (Китай), `true` - экспортный вариант.
2. Страна или регион.
3. Датацентр: https://idilink.bydauto.com.cn/
4. Основная информация: json-строка вида:
```json
{
    "deviceType": 1,
    "country": "unknown",
    "androidVer": "12",
    "uiGeneration": "5.0UI",
    "vehicleProject": "213",
    "cotaVer": "8",
    "mediaType":"Di5.0",
    "resolution": "1920 * 1080",
    "mcuVer": "23.2.24.2602237.2",
    "iccid": "89860xxxxxxxxxxxxxxx",
    "carType": "SEALION",
    "vin": "xxxxxxxxxxxxxxxxx",
    "socVer": "23.1.22.2602236.1",
    "carSeries": "ocean"
    }
```
5. Функция "3-в-1": `false` - выключена, `true` - включена.
6. Машина в режиме "P" (парковка)?: `false` - нет, `true` - да.
7. ГУ включено?: `false` - нет, `true` - да.

Раздел **Switch data center** позволяет настроить используемый Cloud Service датацентр:

- Domestic testing environment 1: http://122.9.103.13/
- Domestic testing environment 2: http://122.9.103.13:8080/
- European testing environment: http://122.9.99.196/
- Singapore testing environment: http://122.9.99.196:81/
- Domestic Dynasty Ocean: https://idilink.bydauto.com.cn/
- Domestic Denza: https://idilink-cn.denzacloud.com/
- Domestic Formula Leopard: https://idilink-cn.fangchengbaocloud.com/
- Domestic Yangwang: https://idilink-cn.yangwangcloud.com/
- Europe: https://idilink-eu.byd.auto/
- Singapore: https://idilink-sg.byd.auto/
- Australia: https://idilink-au.byd.auto/
- Brazil: https://idilink-br.byd.auto/
- Japan: https://idilink-jp.byd.auto/
- Uzbekistan: https://idilink-uz.byd.auto/
- Mexico: https://idilink-mx.byd.auto/
- Middle East and Africa: https://idilink-no.byd.auto/
- Turkey: https://idilink-tr.byd.auto/
- Indonesia: https://idilink-id.byd.auto/
- South Korea: https://idilink-kr.byd.auto/
- India: https://idilink-in.byd.auto/
- Oman: https://idilink-om.byd.auto/


#### 1. LinkMarginTool

> com.byd.byddevelopmenttools/com.byd.byddevelopmenttools.activity.LinkMarginActivity

![Раздел LinkMarginTool](./linkmargin.png "Раздел LinkMarginTool")


#### 2. ANC function

> com.byd.byddevelopmenttools/com.byd.byddevelopmenttools.activity.AncFunctionActivity

Нет данных, раздел защищен паролем.


#### 3. camera_test

> com.byd.bydcamera/com.byd.bydcamera.BydCameraActivity

![Раздел camera_test](./cameratest.png "Раздел camera_test")


#### 4. Time Setting

> com.byd.carsettings/com.byd.systemsettings.timesettings.TimeSettingsActivity

Показывает стандартное окно настройки времени


#### 5. Remote Configuration

> com.byd.resmgr/com.byd.resmgr.CipherActivity

![Раздел Remote Configuration](./remoteconfig.png "Раздел Remote Configuration")

Body same color

Illustrate:
1. Modules involving the same color as the vehichle body: My Car, Panoramic View, Instrument Panel and Vehicle Controls on the Rear screen;
2. Select the color resource package you want to download, click *OK* and then power on again;
3. After restarting, if the network signal is stable, the download will be completed in 10 seconds. Open the application to view the vehicle body color synchronization result.


#### 6. AutoStudy

> com.byd.customserver/com.byd.customserver.study.AutoStudyActivity

![Раздел AutoStudy](./autostudy.png "Раздел AutoStudy")


#### 7. AudioPcmDebugTool

> com.byd.mediatesttool/com.byd.mediatesttool.MainActivity

![Раздел AudioPcmDebugTool](./pcm.png "Раздел AudioPcmDebugTool")


#### 8. OTATool

Нет данных (приложение не установлено в DiLink 5.0)
