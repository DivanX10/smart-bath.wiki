## Встраиваем сервопривод MG945 к сифону


Рассверливаем ось втулки вала, чтобы рычаг сервопривода держался надежно. Рычаг для сервопривода идет в комплекте. Также нужен любой болт диаметром в 2 мм и длинной 1 см

![image](https://user-images.githubusercontent.com/64090632/197411718-69072249-ecbd-42a6-9b27-be05ec59f63a.png)


***

Примеряем мотор к сифону

![image](https://user-images.githubusercontent.com/64090632/197411777-e28ece66-3c57-4b33-a354-e280fa13da13.png)


***

Распечатываем на принтере корпус для сервопривода и надеваем на сифон. Модель скачиваем [здесь](https://www.thingiverse.com/thing:5816447)

![image](https://user-images.githubusercontent.com/64090632/215185893-9d0990bb-db54-4887-88b8-763851323e2b.jpg)

***

## Добавляем сервопривод в ESPHome

**Что реализовано?**
1) Ползунок для управления сервоприводом на все 180 градусов
2) Выставление стартовой и конечной позиции
3) Выключатель который включает стартовую и конечную позицию
4) Сенсор позиции

**Зачем это нужно?**

Ползунок для управления сервоприводом нам нужен, чтобы найти стартовую и конечную позицию, потом выставляем полученные стартовые и конечные позиции, а выключателем выставляем вал на стартовой и конечной позиции и нет необходимости в службах Home Assistant использовать автоматизацию для выставления позиции и у нас будет понимание того, что сливной клапан открыт или закрыт

Скопировать код в ESPHome. Обратите внимание на тип используемой платы и указываем соответствующую платформу

Если сервопривод подключите к ESP32, то указываем платформу вывода ledc

```
#Платформа вывода
output:
  - platform: ledc
    id: pwm_output
    pin: 13
    frequency: 50 Hz

```

Если сервопривод подключите к ESP8266, то указываем платформу esp8266_pwm

```
#Платформа вывода
output:
  - platform: esp8266_pwm
    id: pwm_output
    pin: 13
    frequency: 50 Hz

```


```
substitutions:
  board_name: servo_smartbath
  node_name: servo_smartbath

esphome:
  name: ${node_name}
  comment: D1 Mini Servo Smartbath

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
    ssid: !secret ap_esp_ssid
    password: !secret ap_esp_password

#Веб сервер
web_server:
  port: 80

#Журналирование
logger:


#OTA и API
ota:
  password: "esphome"
api:
  password: "esphome"
  services:
   - service: control_servo
     variables:
       level: float
     then:
       - servo.write:
           id: servo_control
           level: !lambda 'return level / 100.0;'
       - sensor.template.publish:
           id: servo_sensor
           state: !lambda 'return (float)level;'

#Платформа вывода
output:
  - platform: esp8266_pwm
    id: pwm_output
    pin: D6
    frequency: 50 Hz

#Переменные конфигурации: выход (обязательно, идентификатор): идентификатор выходного компонента, который будет использоваться для данного сервопривода
servo:
  - id: servo_control
    output: pwm_output
    auto_detach_time: 1s
    transition_length: 5s

#Сенсоры
sensor:
#Сенсор WiFi сигнала
  - platform: wifi_signal
    name: gateway wifi signal
    update_interval: 30s
    unit_of_measurement: "dBa"
    accuracy_decimals: 0

#Сенсор позиции сервомотора
  - platform: template
    name: servo sensor position
    id: servo_sensor
    on_value:
      then:
        - script.execute: script_servo

#Выключатели
switch:
#Перезагрузить esp
  - platform: restart
    name: gateway restart

#Выключатель сервопривода с начальной и конечной позицией
  - platform: template
    id: servo_control_switch
    name: servo start/end
    icon: mdi:bathtub
    restore_state: false
    turn_on_action:
      - sensor.template.publish:
          id: servo_sensor
          state: !lambda 'return id(servo_start).state;'
      - switch.template.publish:
         id: servo_control_switch
         state: true
      - servo.write:
         id: servo_control
         level: !lambda 'return (id(servo_start).state/100);'
    turn_off_action:
      - sensor.template.publish:
          id: servo_sensor
          state: !lambda 'return id(servo_stop).state;'
      - switch.template.publish:
         id: servo_control_switch
         state: false
      - servo.write:
         id: servo_control
         level: !lambda 'return (id(servo_stop).state/100);'


#Скрипт script_servo
script:
  - id: script_servo
    then:
      - if:
          condition:
            - lambda: 'return id(servo_sensor).state == id(servo_start).state;'
          then:
            - sensor.template.publish:
               id: servo_sensor
               state: !lambda 'return (id(servo_start).state/100);'
            - switch.turn_on: servo_control_switch
      - if:
          condition:
            and:
              - lambda: 'return id(servo_sensor).state == id(servo_stop).state;'
          then:
            - sensor.template.publish:
               id: servo_sensor
               state: !lambda 'return id(servo_stop).state;'
            - switch.turn_off: servo_control_switch

#Добавляем ползунок для управления сервоприводом
number:
  - platform: template
    name: servo position
    min_value: -100
    max_value: 100
    update_interval: 5s 
    mode: slider #slider/box
    lambda: 'return id(servo_sensor).state;' 
    step: 1
    set_action:
      then:
        - servo.write:
           id: servo_control
           level: !lambda 'return x / 100.0;'
        - sensor.template.publish:
           id: servo_sensor
           state: !lambda 'return x;'

#Указываем начальную позицию сервопривода  
  - platform: template
    name: servo start position
    id: servo_start
    min_value: -100
    max_value: 100
    mode: box #slider/box
    step: 1
    optimistic: true
    restore_value: true
 
#Указываем конечную позицию сервопривода  
  - platform: template
    name: servo end position
    id: servo_stop
    min_value: -100
    max_value: 100
    mode: box #slider/box
    step: 1
    optimistic: true
    restore_value: true



```

Вид в ESPHome
![image](https://user-images.githubusercontent.com/64090632/197412383-5e817ea8-b10f-4c24-bdc9-03ea47b4f306.png)

Вид в Home Assistant
![image](https://user-images.githubusercontent.com/64090632/197412329-8411892a-11cc-423a-a000-c02ccaa97ab3.png)



