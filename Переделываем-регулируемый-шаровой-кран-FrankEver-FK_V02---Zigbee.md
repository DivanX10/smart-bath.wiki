### Регулируемый шаровой кран FrankEver FK_V02 Zigbee

![image](https://user-images.githubusercontent.com/64090632/213918231-4de35d1a-b8d9-40a0-87c3-9a74a73684aa.png)

### Зачем это нужно, если он и так умеет регулировать положение крана?

Все дело в том, что производитель не озаботился точным управлением положением крана и менять положение можно кратным 10, а что, если необходимо менять положение кратным 1? Вот тут и возникает проблема.

### Зачем такая высокая точность?
На дату написания статьи (22.01.2023) шаровой кран в оригинальной сборке не может регулировать воду от слова совсем, быть может производитель шарового крана внесет исправления в прошивку и не придется переделывать шаровой кран. Когда мы выставляем положение крана на 10, то напор воды идет сильный, а должен быть слабый напор, ниже пример работы шарового крана после переделки

* Позиция крана 46-49 - слабая струйка воды
* Позиция крана 53-55 - средне-слабая струйка воды
* Позиция крана 55-60 - средняя струйка воды
* Позиция крана 60-65 - средне-сильная струя воды
* Позиция крана от 66 - сильная струя воды

### Что переделывается?
Меняется только оригинальная плата на esp8266 mini wemos и драйвер двигателя L9110S, отпаиваем от платы подстроечный резистор. Все остальное сохраняется

### Шаровой кран FrankEver FK_V02 Zigbee в разборе до переделки
<details>
  <summary>Кликните чтобы увидеть фотографии</summary>

![image](https://user-images.githubusercontent.com/64090632/213915081-ee1ba726-7baf-475a-8571-6b35622de28b.png)
![image](https://user-images.githubusercontent.com/64090632/213915083-e7f0dbf7-aeff-4ece-9633-de0e0099d171.png)
![image](https://user-images.githubusercontent.com/64090632/213915092-200b2c25-043e-435d-887b-9a485d8b208c.png)
![image](https://user-images.githubusercontent.com/64090632/213915194-415b3bc9-2ca3-409d-9f30-1906a8e4445e.png)
![image](https://user-images.githubusercontent.com/64090632/213915098-87c6f1cd-0ec3-4610-8368-5983276c19ff.png)
![image](https://user-images.githubusercontent.com/64090632/213915150-4914c5fa-20c3-4a0f-984f-a344a7ffafac.png)
![image](https://user-images.githubusercontent.com/64090632/213915147-17ce5a4f-3341-4ad9-9da1-b1a91905d485.png)
![image](https://user-images.githubusercontent.com/64090632/213915159-bb90253d-3ffd-4b1a-8977-f74220dde842.png)
![image](https://user-images.githubusercontent.com/64090632/213915128-70becf4c-23b5-4b9f-b6e6-bd4bbf34169d.png)
![image](https://user-images.githubusercontent.com/64090632/213915335-730b00fe-7cd2-41ce-8808-dabb5695fdfe.png)
</details>

### Шаровой кран FrankEver FK_V02 Zigbee в разборе после переделки

<details>
  <summary>Кликните чтобы увидеть фотографии</summary>
  
![image](https://user-images.githubusercontent.com/64090632/213915311-a45e93fb-6007-46f2-9171-034ab59ad5bb.png)
![image](https://user-images.githubusercontent.com/64090632/213915316-7344ab4e-c5e7-4668-a9e7-e368600d3fa2.png)
![image](https://user-images.githubusercontent.com/64090632/213915323-fa8b0a6d-921a-45b7-bb58-03f4c2b1aff4.png)
![image](https://user-images.githubusercontent.com/64090632/213915347-fb9801c5-36b7-4648-bcb4-0466730b5c25.png)
![image](https://user-images.githubusercontent.com/64090632/213915356-5b4a6fca-5e6c-4872-a14d-127633734ae9.png)
![image](https://user-images.githubusercontent.com/64090632/213915364-68c657f7-eec9-4c1f-bc66-7ac76ec0245d.png)
![image](https://user-images.githubusercontent.com/64090632/213915371-3c3f8e54-e7df-4bdf-8db9-816def0ef00b.png)
![image](https://user-images.githubusercontent.com/64090632/213915401-6011783c-193e-4526-a0e2-d358b3dacd98.png)
  
</details>

### Схема подключения

![image](https://user-images.githubusercontent.com/64090632/214162145-e082fc8a-2cf5-4c57-af5c-a0215c390c80.png)


### Как это работает?
В шаровом кране установлен мотор постоянного тока, модель RF-320-1 3-6V 210903. Мотор вращает шаровой кран и в тоже время вращает подстроечный резистор. Именно подстроечный резистор является в качестве сенсора для обратной связи(подстроечный резистор нужно отпаять от платы), именно по нему определяется положение шарового крана. У ESPHome есть компонент [Resistance Sensor](https://esphome.io/components/sensor/resistance.html#resistance-sensor) который позволяет определять номинал сопротивления резистора. Зная номинал начального и конечного сопротивления, не сложно установить ограничитель который будет выключать мотор при достижении границ, а между диапазоном начальных и конечных границ можно регулировать любое положение вала. Очень важно использовать пины D6(GPIO 12) и D7(GPIO 13), так как они предназначены для вывода\ввода данных и при загрузки кода на esp, мотор не будет вращаться, а если вы подключите к контактам D3(GPIO 00) и D4(GPIO 02), то при загрузки прошивки, мотор будет вращаться, что недопустимо. 

<details>
  <summary><b>Для понимания смотрим таблицу ниже</b></summary>
  

![image](https://user-images.githubusercontent.com/64090632/213918017-c8847630-6230-4563-b45d-63297397874d.png)
  
</details>


### Можете скачать 3д модель [Платформа для монтажа плат и подстроечного резистора](https://www.thingiverse.com/thing:5804947) для принтера. Эта платформа используется вместо платы

![image](https://user-images.githubusercontent.com/64090632/213925139-b16bb383-c7f8-4c04-994b-559d2cf5896a.png)


### Создаем прошивку в ESPHome

Вид

![image](https://user-images.githubusercontent.com/64090632/213915559-39f6c482-2a07-4f92-9208-6296d573ff8b.png)

<details>
  <summary>Кликните чтобы развернуть код</summary>


```
substitutions:
  board_name: Smart Water Valve
  node_name: smart-water-valve

esphome:
  name: ${node_name}
  comment: WeMos D1 Mini Smart Water Valve

esp8266:
  board: d1_mini
  framework:
    version: recommended
  restore_from_flash: true #Сохраняем предустановленные настройки. После перезагрузки настройки не сбрасываются

#Сброс данных на флэш-накопитель для уменьшения износа флеш-накопителя
preferences:
  flash_write_interval: 1min

#Учетные данные Wi-Fi для подключения платы к домашней сети
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  fast_connect: on

#Если не будет связи с WiFi, то поднимется точка доступа
  ap:
    ssid: ESP Smart Water Valve
    password: !secret ap_esp_password

#Компонент captive portal в ESPHome является резервным механизмом на случай сбоя подключения к настроенному Wi-Fi.
captive_portal:

#Веб сервер
web_server:
  port: 80

#Журналирование
logger:
  level: ERROR

#OTA и API
ota:
  password: "esphome"
api:
  password: "esphome"

#####################################################################################
################################## Выключатель ######################################
switch:
- platform: gpio
  pin: D6
  id: id_close
  name: "close"
  icon: mdi:arrow-left-bold
  restore_mode: DISABLED
  internal: True #Скрыть - true \показать - false

- platform: gpio
  pin: D7
  id: id_open
  name: "open"
  icon: mdi:arrow-right-bold
  restore_mode: DISABLED
  internal: True #Скрыть - true \показать - false


#####################################################################################
##################################### Шторы #########################################
cover:
  - platform: feedback
    name: 'Valve threshold'
    icon: mdi:water-pump
    id: id_cover_threshold
    open_action:
      - switch.turn_off: id_close
      - switch.turn_on: id_open
    close_action:
      - switch.turn_off: id_open
      - switch.turn_on: id_close
    stop_action:
      - switch.turn_off: id_open
      - switch.turn_off: id_close
    open_duration: 10s
    close_duration: 10s
    has_built_in_endstop: true


#####################################################################################
################################## Сенсор ###########################################
sensor:
#Датчик сопротивления для замера сопротивления и определения баллона
#Компонент Analog To Digital Sensor
  - platform: adc
    pin: A0
    id: source_sensor
    name: ${board_name} ADS
    update_interval: 500ms
  - platform: resistance
    id: resistance_sensor
    sensor: source_sensor
    configuration: DOWNSTREAM
    resistor: 10kOhm
    reference_voltage: 3.3v
    name: ${board_name} Resistance
    filters:
      - calibrate_linear:
          - 6.0 -> 0.0
          - 4330.0 -> 100.0
      - lambda: |-
          if (x < 0.0)
            return 0;
          if (x > 100.0)
            return 100;
          return x;
    on_value:
      - if:
          condition:
            - lambda: |-
                return int(x) == 0;
          then:
            - switch.turn_off: id_close
      - if:
            condition:
              - lambda: |-
                  return int(x) == 100;
            then:
              - switch.turn_off: id_open

#Сенсор уровня сигнала WiFi
  - platform: wifi_signal
    name: ${board_name} RSSI WiFi
    icon: mdi:wifi
    update_interval: 60s

#Сенсор безотказной работы в секундах
  - platform: uptime
    name: ${board_name} Uptime sec
    icon: mdi:clock-outline
    id: uptime_sensor
    internal: False #Скрыть - true \показать - false


#####################################################################################
####################################### Кнопка ######################################
button:
#Перезагрузка
  - platform: restart
    name: ${board_name} Restart
    icon: mdi:restart
            
#####################################################################################
################################### Текстовый сенсор ################################
text_sensor:
  - platform: wifi_info
    ip_address:
      name: ${board_name} IP


#####################################################################################
####################################### Время #######################################
time:
  - platform: sntp
    id: sntp_time
    timezone: Europe/Moscow
```

</details>






