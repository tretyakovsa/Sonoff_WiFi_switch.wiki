# MQTT управление

MQTT управление рекомендуется использовать в связке мобильным приложением IoT Manager Скачать:
[Google Play](https://play.google.com/store/apps/details?id=ru.esp8266.iotmanager) или 
[Наш сервер](http://backup.privet.lv/esp/ru.esp8266.iotmanager.apk)

Работает на любом MQTT Broker, нам нравится: [www.cloudmqtt.com](https://www.cloudmqtt.com)

## Настройка
Регистрируемся на [www.cloudmqtt.com](https://www.cloudmqtt.com)
Создаем новый Instance (Рис.1 Ц1) Он появится ниже на главной странице (Рис.1 Ц2)
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/1.png)

Открываем созданный Instance копируем Сервер, Имя, Пароль, Порт (Рис.2 Ц1)
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/2.png)

Открываем наш ESP8266 модуль. И заполняем настройки MQTT на странице "Конфигурация" (Рис.3 Ц1)
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/3.png)

Теперь необходимо настроить мобильное приложение IoT Manager, Открываем, нажимаем в Верхний левый угол, Далее "Настройки" (Рис.4, Ц1) и "Настройки подключения" (Рис.4 Ц2)
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/4.png)

Заполняем все ячейки (Рис.5 Ц1).
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/5.png)

На этом все, все модули включенные в ESP8266 автоматически загрузятся в приложение. И теперь вы можете управлять устройствами вне локальной сети.
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/6.png)

Если хочется управлять устройством прямо с сайта [www.cloudmqtt.com](https://www.cloudmqtt.com), без приложения, заходим на главную страницу, далее в созданный Instance (Рис.1 Ц1) далее в Websocket UI (Рис.2 Ц2), далее перезагрузите модуль ESP8266, и через какое-то время на странице Websocket UI (Рис.7) вы увидите данные топиков ваших устройств (Обновлять страницу не надо).
Например:

`/IoTmanager/1849543-1327343/relay1/status`

Копируем, и вставляем в Topic (Рис.7) status необходимо заменить на control

`/IoTmanager/1824461-1458400/relay1/control`

Отправив в Message 1 реле включится, отправив 0 выключится.
![](https://raw.githubusercontent.com/tretyakovsa/Sonoff_WiFi_switch/master/tutorial/mqtt/7.png)