Состояния
События
Сценарии
Действия

## GET /config.live.json

Запрос возвращает все текущие значения состояний активных модулей

```json
{"time":"07:15:34","voice":"go","weekday":"Thu","stateA0":98,"stateRelay1":1,"stateRelay2":0,"stateRelay3":0,"stateRelay4":1,"irReceived":"4b95f515","test":"relay  "}
```
## Событие
Если произошло событие и значение изменилось - происходит проверка сценариев. 

## Сценарии
У каждого устройства существует свой файл сценария - scenary.save.txt
Каждый сценарий состоит минимум из четырех строк:

if voice = Включи_ночник

then this rgb on

then SonoffRF relay on 1

id 196 