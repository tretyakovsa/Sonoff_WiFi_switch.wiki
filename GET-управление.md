# Многие модули управляются отправляя простые GET запросы

## Relay
Примеры:
- [http://ip/cmd?command=relay on 1](#) Включить реле под номером 1
- [http://ip/cmd?command=relay off 1](#) Выключить реле под номером 1
- [http://ip/cmd?command=relay not 1](#) Переключить реле под номером 1

## RGB (WS2811/WS2812/NeoPixel LEDs.)
Примеры:
- [http://ip/cmd?command=rgb on](#) Включить RGB
- [http://ip/cmd?command=rgb off](#) Выключить RGB
- [http://ip/cmd?command=rgb not](#) Переключить RGB
- [http://ip/cmd?command=rgb set ff0000](#) Включить RGB, цвет
- [http://ip/cmd?command=rgb set ff0000 100 255 9](#) Включить RGB, цвет, скорость, яркость, динамический режим
- [http://ip/cmd?command=rgb set - - 100 -](#) В таком случае вы измените только яркость на 100. Те параметры которые вы не хотите менять необходимо ставить -


## RF-TRANSMITTER
Примеры:
- [http://ip/cmd?command=rfsend 23422](#)


## RF-LIVOLO 
Примеры:
- [http://ip/cmd?command=lvsend 6400 0](#) Кнопка 1
- [http://ip/cmd?command=lvsend 6400 96](#) Кнопка 2
- [http://ip/cmd?command=lvsend 6400 120](#) Кнопка 3
- [http://ip/cmd?command=lvsend 6400 24](#) Кнопка 4
- [http://ip/cmd?command=lvsend 6400 80](#) Кнопка 5
- [http://ip/cmd?command=lvsend 6400 48](#) Кнопка 6
- [http://ip/cmd?command=lvsend 6400 108](#) Кнопка 7
- [http://ip/cmd?command=lvsend 6400 12](#) Кнопка 8
- [http://ip/cmd?command=lvsend 6400 72](#) Кнопка 9
- [http://ip/cmd?command=lvsend 6400 40](#) Кнопка 0
- [http://ip/cmd?command=lvsend 6400 106](#) Выключить все лампы


## IR-TRANSMITTER
Примеры:
- [http://ip/cmd?command=irsend 23422](#)


## Голосовое управление
Примеры:
- [http://ip/voice?command=lamp_on](#)


## Buzzer
Примеры:
- [http://ip/cmd?command=tone 35000 1000](#) частота, длительность работы в мс.

## ПУЛЬСАЦИЯ 
### (ВКЛЮЧИТЬ\ВЫКЛЮЧИТЬ, ВКЛЮЧИТЬ НА ОПРЕДЕЛЕННОЕ ВРЕМЯ)
Примеры:
- [http://ip/cmd?command=pulse on relay_3 400 400 9000](#) Включить, реле под номером 3(можно писать rgb обязательно через нижнее подчеркивание), включено мс, выключено мс, время работы в мс.
- [http://ip/cmd?command=pulse on relay_3 400 400 10i](#) Включить, реле под номером 3, включено мс, выключено мс, сделать 10 импульсов.
- [http://ip/cmd?command=pulse on relay_3 400 400 5s](#) Включить, реле под номером 3, включено мс, выключено мс, работать 5 секунд.
- [http://ip/cmd?command=pulse on relay_3 400](#) Включить, реле под номером 3, включить на 400 мс. и выключить
- [http://ip/cmd?command=pulse on relay_3 400 -](#) Включить, реле под номером 3, включить на 400 мс., постоянно переключать
- [http://ip/cmd?command=pulse on relay_3 400 200](#) Включить, реле под номером 3, включить на 400 мс., выключить на 200 (постоянно переключать)
- [http://ip/cmd?command=pulse off relay_3](#) Выключить пульсацию, реле под номером 3
 
