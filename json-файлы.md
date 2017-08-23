## GET /config.live.json

Здесь хранятся основные настройки устройсва (живой режим)

```json
{"spiffsData":"spiffs.0xBB000_flash_size_1Mb.256Kb_2017.08.10.bin","buildData":"build.0x00000_flash_size_1Mb.256Kb_2017.08.10.bin","ssdpName":"Sonoff","space":"Гостинная","ssidApName":"Sonoff","ssidApPass":"","timeZone":3,"subnet":"255.255.255.0","getway":"192.168.1.1","dns":"","ip":"192.168.1.2","checkboxIP":"1","configs":"RGB","lang":"ru","ddns":"http://freemyip.com/update?token=8b5b82b6f0ad0232d58dcb47&domain=majas22.freemyip.com","ddnsName":"backup.privet.lv","ddnsPort":"8877","pirTime":0,"mqtt_server":"","mqtt_port":1883,"mqtt_user":"","mqtt_pass":"","attempt":20,"led":13,"time":"17:57:02","TachCommand":"rgbnot","relay1Pin":12,"colorRGB":"ff6600","speedRGB":100,"BrightnessRGB":255,"ModeRGB":"2","timeRGB":"18","timeBUZ":0,"SSDP":"СТОЛ","ssidAP":"Sonoff-stol","mqttServer":"","mqttPort":11593,"mqttUser":"","mqttPass":"","setIndex":"index3.htm","ssid":"www.etaxi.lv","ssidPass":"","stateRGB":0}
```

## GET /config.save.json

Здесь хранятся основные настройки устройсва (Эти настройки восстанавливаются посте рестарта)

```json
{"spiffsData":"spiffs.0xBB000_flash_size_1Mb.256Kb_2017.08.10.bin","buildData":"build.0x00000_flash_size_1Mb.256Kb_2017.08.10.bin","ssdpName":"Sonoff","space":"Гостинная","ssidApName":"Sonoff","ssidApPass":"","timeZone":3,"subnet":"255.255.255.0","getway":"192.168.1.1","dns":"","ip":"192.168.1.2","checkboxIP":"1","configs":"RGB","lang":"ru","ddns":"http://freemyip.com/update?token=8b5b82b6f0ad0232d58dcb47&domain=majas22.freemyip.com","ddnsName":"backup.privet.lv","ddnsPort":"8877","pirTime":0,"mqtt_server":"","mqtt_port":1883,"mqtt_user":"","mqtt_pass":"","attempt":20,"led":13,"time":"17:57:02","TachCommand":"rgbnot","relay1Pin":12,"colorRGB":"ff6600","speedRGB":100,"BrightnessRGB":255,"ModeRGB":"2","timeRGB":"18","timeBUZ":0,"SSDP":"СТОЛ","ssidAP":"Sonoff-stol","mqttServer":"","mqttPort":11593,"mqttUser":"","mqttPass":"","setIndex":"index3.htm","ssid":"www.etaxi.lv","ssidPass":"","stateRGB":0}
```

## GET /ip.list.json

Количество устройст найденых в локальной сети.

```json
{"ssdpList":[{"id":"8559012-1327328","ip":"192.168.1.2","ssdp":"СТОЛ"},{"id":"577747-1327328","ip":"192.168.1.82","ssdp":"RGB"},{"id":"539741-1327328","ip":"192.168.1.16","ssdp":"RGB"},{"id":"16168403-1458400","ip":"192.168.1.3","ssdp":"RGB"},{"id":"8695765-1327328","ip":"192.168.1.71","ssdp":"RGB"},{"id":"1056104-1458415","ip":"192.168.1.43","ssdp":"Sonoff-rf"}]}
```
## GET /modules.json

```json
{"ip":"","SSDP":"СТОЛ","space":"Гостинная","module":["ntp","upgrade","ddns","analog","timers","mqtt","rgb"]}
```

## GET /timer.save.json

Таймеры включения\выключения устройсва

```json
{"timer":[{"id":4108,"trigger":"on","module":"relay","day":"All","time":"10:00:00","work":0},{"id":7848
,"trigger":"off","module":"relay","day":"All","time":"10:00:20","work":0}]}
```

## GET /lang/lang.ru.json

Изменить язык можно GET запросом /lang?set=en

```json
{
 "_comment": "---INDEX.HTM---",
 "LangDevices":"Главная",
 "LangOptions1":"Страница управления",
 "LangSetting3":"Конфигурация",
 "LangExample":"Пример",
 "LangSec":"Сек.",
 "LangOff.":"Выкл.",
 "LangOn.":"Вкл.",
 "LangSave":"Сохранить",
 "LangCancel":"Отмена",
 "LangHistory":"История",
 "LangLoading":"Загрузка...",
 "LangSorting":"Сортировка",
 "LangSearch1":"Поиск",
 "LangSearch2":"Если у вас несколько устройств подключено к сети, вы можете добавить его сюда нажав кнопку ниже:",
 "LangSearch3":"Найти устройства",
 "LangSearch4":"Пожалуйста подождите, идет сканирование сети.",
 "LangOptions2":"Изменить конфигурацию устройства вы можете на \"Cтраница управления\"",
 "LangLanguage":"Русский",
 "LangConnect1":"Подождите, устройство подключается к вашей сети.",
 "LangConnect2":"IP адрес устройства в вашей сети:",
 "LangCookie":"Восстановить закрытые блоки",
 "LangScenery1":"Сценарии",
 "LangScenery2":"Ниже вы можете автоматизировать некоторые задачи",
 "LangAddScenery":"Добавить сценарий",
 "LangIf":"Если",
 "LangThen":"Значит",
 "LangHedden":"Скрыть блок?\nЕго можно будет восстановить на странице \"Конфигурация\".",
 "LangRefresh":"Обновить",
 "LangHelp":"Помощь",
 "LangDesign":"Дизайн",
 "LangNoTimers":"Нет таймеров",
 "LangQuestion":"Вы уверены?",
 "LangUpgrade":"Установить новое обновление?",
 "LangDonate":"Поддержи проект",

 "_comment": "---page.htm?setup---",
 "LangDevice":"Имя устройства",
 "LangSpace":"Пространство",
 "LangSetting4":"Открыть настройки разработчикаОсторожно, непродуманные действия могут повредить устройство.",
 "LangSetting6":"Другие настройки",
 "LangPass":"Пароль",
 "LangWiFi1":"Имя Wi-Fi сети",
 "LangWiFi2":"Подключение к Wi-Fi роутеру",
 "LangWiFi3":"Пожалуйста подключитесь к своему роутеру. Это позволит управлять вашим устройством в локальной сети.",
 "LangWiFi4":"После того как устройство подключается к роутеру, его Wi-Fi исчезнет.",
 "LangGMT1":"Временная зона GMT",
 "LangGMT2":"Автоопределение и сохранение зоны",
 "LangAP":"Точка доступа",
 "LangDdns1":"Динамический DNS",
 "LangDdns2":"В 15, 30, 45, 00 минут каждого часа устройство переходить по ссылке. Вы можете воспользоваться freemyip.com или dyndns.dk и таким образом сделать себе домен на динамическом IP. Что позволит комфортно пользоваться ifttt.com",
 "LangTime1":"На устройстве сейчас",
 "LangTime2":"Синхронизировать время",
 "LangReset1":"Перезагрузить устройство",
 "LangReset2":"Изменения вступят в силу после перезагрузки. Пожалуйста перезагрузите устройство.",
 "LangReset3":"Вы действительно хотите перезагрузить устройство?",
 "LangRedirect":"Авто перенаправление через",
 "LangHiddenWifi":"Подключится к скрытой WiFi сети",
 "LangType":"Тип устройства",

 "_comment": "---TIMER.HTM---",
 "LangTime3":"Установить время",
 "LangTime4":"Время",
 "LangList":"Список",
 "LangDay":"День",
 "LangTimer":"Таймеры",
 "LangWorkTime":"Продолж. работы",
 "LangMin.":"Мин.",
 "LangDel":"Удалить",
 "LangMon":"Понедельник",
 "LangTue":"Вторник",
 "LangWed":"Среда",
 "LangThu":"Четверг",
 "LangFri":"Пятница",
 "LangSat":"Суббота",
 "LangSun":"Воскресенье",
 "LangAll":"Всегда",
 "LangSwitch.":"Перекл.",
 "LangMoreDevice":"Показать остальные устройства",
 "LangTime6":"Настраивая время перед одиночными цифрами пишите 0. Ячейку Мин(Продолж. работы) заполнять не обязательно.",

 "_comment": "---page.htm?relay---",
 "LangIfttt1":"С помощью сервиса ifttt.com Устройство может включатся по многим сценариев, например: новое сообщение в facebook, twitter, подробнее... задания в Google calendar, почта и многое другое. Подробней о том как это сделать вы можете посмотреть видео здесь.Локальная ссылка: Глобальная ссылка: ",
 "LangOnOff":"Включить/Выключить",
 "LangOn":"Включить",
 "LangOff":"Выключить",
 "LangPir1":"Датчик движения",
 "LangPir2":"Время в секундах как долго будет гореть LED от сенсора на движения. Если PIR сенсор не подключен, значение должно быть 0.",

 "_comment": "---page.htm?rgb---",
 "LangClose":"Закрыть",
 "LangTime5":"Время работы сигнала",
 "LangTime8":"На сколько минут включить?",
 "LangTime9":"минут",
 "LangColor1":"Красный",
 "LangColor2":"Зеленый",
 "LangColor3":"Синий",
 "LangSpeed":"Скорость",
 "LengBrightness":"Яркость",

 "_comment": "---page.htm?jalousie---",
 "LangOpenClose":"Закрыть / Открыть",
 "LangClose":"Закрыть",
 "LangOpen":"Открыть",
 "LangTurn":"Обороты мотора",

 "_comment": "---page.htm?chart---",
 "LangTemperature":"Температура",
 "LangHumidity":"Влажность",
 "LangChart":"График",
 "LangAnalog":"Освещенность"
}
```

