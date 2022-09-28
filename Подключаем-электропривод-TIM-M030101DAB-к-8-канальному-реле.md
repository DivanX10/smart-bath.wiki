<details>
  <summary>Схема электропривода TIM M030101DAB</summary>

![image](https://user-images.githubusercontent.com/64090632/192660987-9db90fa5-f89c-462b-b33d-c71e7b4713cd.png) 
</details>


<details>
  <summary>Подключаем электропривод TIM M030101DAB к 8 канальному реле</summary>
  
![image](https://user-images.githubusercontent.com/64090632/192661439-45a36bf8-7c3b-4d5f-8ef0-2a789d6cc8b5.png) 
</details>


<details>
  <summary>Собираем прошивку для управления электроприводом TIM M030101DAB в конфигураторе прошивки</summary>
  

Можно оставить настройки как есть, но нам не нужны все выключатели и будем постепенно редактировать прошивку и подгонять под свой функционал. Тут будет показана частичная настройка прошивки для 8-ми канального реле, а полная настройка будет опубликована после того, как проект будет завершен.

* Скачать конфигуратор прошивки можно [здесь](https://ptvo.info/download/ptvo-firmware-latest.zip)
* Открываем конфигуратор прошивки и делаем как на скриншоте 

![image](https://user-images.githubusercontent.com/64090632/192663142-34970249-6d93-4d03-b141-b818bb5c9879.png)
![image](https://user-images.githubusercontent.com/64090632/192664175-48cbaa59-25f4-4928-81d0-5d90feffbbc6.png)

**Пояснение**
1) Указываем 1 секунду для отправки отчетов. Когда мы подключим сенсоры, датчик температуры воды, датчик уровня воды, водосчетчик, то нужно получать данные оперативно, то для этого указываем 1 сек. Если укажем 0 сек, то данные не будут отправляться.

2) Создаем внешний конвертер для Z2M. Это делать обязательно, если не делали ранее или у вас нет готового конвертера. Это нужно для того, чтобы сформировать свое собственную панель управления, где вместо выключателей могут отображаться сенсоры. Если этого не сделать, то в zigbee2mqtt будут отображаться только выключатели созданные вами сенсоры не будут отображаться в панели управления

3) Сохраняем настройки в файл и присваиваем имя, например electric drive.hex

</details>

<details>
  <summary>Заливаем собранную прошивку в реле</summary>

* Скачать драйвер для программатора SmartRF04EB можно [здесь](https://github.com/DivanX10/smart-bath/blob/main/files/SmartRF04EB%20Driver.7z)  
* Скачать программу для перепрошивки реле можно [здесь](https://github.com/DivanX10/smart-bath/blob/main/files/Setup_SmartRF_Flash_Programmer-1.12.8.7z)
* Как собирать и заливать прошивку можете посмотреть на канале [Alex Kvazis - технологии умного дома](https://youtu.be/ytuvblyAoo0)

**1)** Если подключаете программатор SmartRF04EB к компьютеру первый раз, то нужно установить драйвер и в диспетчере устройств будет отображаться SmartRF04EB

![image](https://user-images.githubusercontent.com/64090632/192667273-d8d49f23-a05b-48fc-82cb-d064896e8659.png)


**2)** Обязательно перед заливкой прошивки отключить реле от сети на 220В. Подключаем программатор к реле как на фото

![image](https://user-images.githubusercontent.com/64090632/192666892-61afd7fc-ddee-4895-9e66-649d84383bc9.png)

Если подключили правильно, то в программе должен отобразиться чип вашего реле, на скриншоте отобразился чип **CC2530**. Далее выбираем нашу созданную прошивку **electric drive.hex** и выставляем как на скриншоте, а после, заливаем прошивку, нажав на кнопку Perform actions(выделил на скриншоте)

![image](https://user-images.githubusercontent.com/64090632/192667865-c13ecd4a-df53-4ef9-8618-b299a9129d4d.png)
  
</details>

<details>
  <summary>В Home Assistant создаем вспомогательные элементы "Число"</summary>
  

```
############################ Умная ванна ############################
#Умная ванна: Сервопривод. Целевая температура воды
#Объект: input_number.smart_bath_servo_target_water_temperature
smart_bath_servo_target_water_temperature:
  name: "Умная ванна: Сервопривод. Целевая температура воды"
  min: 0
  max: 100
  step: 1
  mode: box
  icon: mdi:coolant-temperature

#Умная ванна: Задержка включения сервопривода
#Объект: input_number.smart_bath_servo_start_delay
smart_bath_servo_start_delay:
  name: "Умная ванна: Задержка включения сервопривода"
  min: 0
  max: 1000
  step: 1
  mode: box
  icon: mdi:valve

#Умная ванна: Задержка выключения сервопривода
#Объект: input_number.smart_bath_servo_shutdown_delay
smart_bath_servo_shutdown_delay:
  name: "Умная ванна: Задержка выключения сервопривода"
  min: 0
  max: 1000
  step: 1
  mode: box
  icon: mdi:valve
```
  
</details>


<details>
  <summary>В Home Assistant создаем сенсор, который будет на основе целевой и текущей температуры воды показывать в какую сторону должен вращаться мотор и разницу температур воды</summary>
  

Я использую в Home Assistant packages и у меня это находится в отдельном файлике. У меня пока нет датчика температуры воды, то временно использую вспомогательный элемент число `input_number.smart_bath_servo_current_water_temperature`. Позже это будет заменено на сенсор датчика температуры воды. Вспомогательный элемент число для целевой температуры `input_number.smart_bath_servo_target_water_temperature` остается неизменным 

```
#Управление и сенсоры для умной ванны

#Документация
#Шаблоны https://www.home-assistant.io/docs/configuration/templating/
#Умная ванна: Сервопривод. Разница текущей и целевой температуры воды
#Объект: sensor.smart_bath_servo_difference_between_current_and_target_water_temperature
sensor:
  - platform: template
    sensors:
      smart_bath_servo_difference_between_current_and_target_water_temperature:
        friendly_name: "Умная ванна: Сервопривод. Разница текущей и целевой температуры воды"
        icon_template: mdi:coolant-temperature
        value_template: >
            {% set current_temperature = states('input_number.smart_bath_servo_current_water_temperature') %}
            {% set target_temperature = states('input_number.smart_bath_servo_target_water_temperature') %}
            {% set sum = current_temperature|int(0)|round(0) - target_temperature|int(0)|round(0) %}
            {{ sum | abs }}

#Умная ванна: Сервопривод. Уменьшение или увеличение температуры воды
#Объект: sensor.smart_bath_servo_decrease_or_increase_in_water_temperature
      smart_bath_servo_decrease_or_increase_in_water_temperature:
        friendly_name: "Умная ванна: Сервопривод. Уменьшение или увеличение температуры воды"
        icon_template: mdi:coolant-temperature
        value_template: >
            {% set current_temperature = states('input_number.smart_bath_servo_current_water_temperature') %}
            {% set target_temperature = states('input_number.smart_bath_servo_target_water_temperature') %}
            {% set sum = target_temperature|int(0)|round(0) - current_temperature|int(0)|round(0) %}
            {% if sum == 0 %} Стоп
            {% elif sum < 0 %} Влево
            {% elif sum > 0 %} Вправо
            {% endif %}
```
  
</details>


<details>
  <summary>В Home Assistant создаем автоматизацию, которая будет регулировать электропривод и смешивать воду опираясь на целевую и текущую температуру воды</summary>

Скопируйте этот код ниже и вставьте в свою созданную автоматизацию через GUI. Создать автоматизацию => 3 точки => Текстовый редактор

![image](https://user-images.githubusercontent.com/64090632/192662195-a7fd6921-9cea-4181-bfb9-02cfe99e428e.png)

Замените выключатели `switch.umnaia_vanna_rele_upravleniia_left` и `switch.umnaia_vanna_rele_upravleniia_right` на свои

```
alias: "Умная ванна: Сервопривод. Калибровка температуры"
description: >-
  Регулировка клапана сервоприводом опирается на текущую и целевую температуру
  воды. Если текущая температура воды будет ниже или выше установленной, то
  будет запущена калибровка температуры воды путем вращения клапана с
  задержкой   
trigger:
  - platform: state
    entity_id:
      - sensor.smart_bath_servo_decrease_or_increase_in_water_temperature
    alias: Запуск калибровки температуры
    id: Запуск калибровки температуры
    for:
      hours: 0
      minutes: 0
      seconds: 5
    from: Стоп
condition: []
action:
  - choose:
      - conditions:
          - condition: template
            value_template: >-
              {{
              is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Влево')
              }}
            alias: "Вращение мотора: Налево"
        sequence:
          - repeat:
              until:
                - condition: template
                  alias: Вращение клапана до тех пор, пока не будет стоп
                  value_template: >-
                    {{
                    is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Стоп')
                    }}
              sequence:
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Влево')
                        }}
                      alias: "Вращение мотора: Налево"
                    - condition: template
                      value_template: >-
                        {{ not
                        is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Вправо')
                        }}
                      alias: Сенсор вращения мотора не вправо
                  then:
                    - service: switch.turn_on
                      data: {}
                      target:
                        entity_id: switch.umnaia_vanna_rele_upravleniia_left
                      alias: Включить вращение мотора налево
                  alias: Если в сенсоре есть вращение, то запустить действие
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smart_bath_servo_shutdown_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка выключения сервопривода
                - service: switch.turn_off
                  data: {}
                  target:
                    entity_id: switch.umnaia_vanna_rele_upravleniia_left
                  alias: Выключить вращение мотора
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smart_bath_servo_start_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка включения сервопривода
            alias: Вращение клапана до тех пор, пока не будет стоп
      - conditions:
          - condition: template
            value_template: >-
              {{
              is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Вправо')
              }}
            alias: "Вращение мотора: Направо"
          - condition: template
            value_template: >-
              {{ not
              is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Влево')
              }}
            alias: Сенсор вращения мотора не влево
        sequence:
          - repeat:
              until:
                - condition: template
                  alias: Вращение клапана до тех пор, пока не будет стоп
                  value_template: >-
                    {{
                    is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Стоп')
                    }}
              sequence:
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('sensor.smart_bath_servo_decrease_or_increase_in_water_temperature','Вправо')
                        }}
                      alias: "Вращение мотора: Направо"
                  then:
                    - service: switch.turn_on
                      data: {}
                      target:
                        entity_id: switch.umnaia_vanna_rele_upravleniia_right
                      alias: Включить вращение мотора направо
                  alias: Если в сенсоре есть вращение, то запустить действие
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smart_bath_servo_shutdown_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка выключения сервопривода
                - service: switch.turn_off
                  data: {}
                  target:
                    entity_id: switch.umnaia_vanna_rele_upravleniia_right
                  alias: Выключить вращение мотора
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smart_bath_servo_start_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка включения сервопривода
            alias: Вращение клапана до тех пор, пока не будет стоп
    alias: "Выбор: Вращение мотора налево или направо"
mode: single

```
  
</details>