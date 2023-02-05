## Именование объектов 8-канального реле zigbee

Используем customize для именования объектов. Подробнее про customize читаем [здесь](https://www.home-assistant.io/docs/configuration/customizing-devices#manual-customization)
> Важно! Необходимо переименовать объекты там, где указано в комментариях

<details>
  <summary>Настройка объектов</summary>
  
```
#Умная ванна
#Настройка объектов https://www.home-assistant.io/docs/configuration/customizing-devices#reloading-customize
#Необходимо переименовать объекты там, где указано в комментариях
##################################################################################
#################### Настройка объектов для 8 канального реле ####################
#Объект L1 переименовать в switch.smartbath_electric_drive_left
switch.smartbath_electric_drive_left:
  friendly_name: 'Электропривод: Налево'
  icon: mdi:arrow-left-bold

#Объект L2 переименовать в switch.smartbath_electric_drive_right
switch.smartbath_electric_drive_right:
  friendly_name: 'Электропривод: Направо'
  icon: mdi:arrow-right-bold

#Объект temperature_l4 переименовать в sensor.smartbath_current_water_temperature
sensor.smartbath_current_water_temperature:
  friendly_name: 'Текущая температура воды'
  icon: mdi:coolant-temperature

#Объект water_leak_l6 переименовать в binary_sensor.smartbath_water_level_1
binary_sensor.smartbath_water_level_1:
  friendly_name: 'Уровень воды 1'
  icon: mdi:waves-arrow-up

#Объект water_leak_l7 переименовать в binary_sensor.smartbath_water_level_2
binary_sensor.smartbath_water_level_2:
  friendly_name: 'Уровень воды 2'
  icon: mdi:waves-arrow-up

#Объект occupancy_l8 переименовать в binary_sensor.smartbath_occupancy
binary_sensor.smartbath_occupancy:
  friendly_name: 'Человек в ванне'
  icon: mdi:motion-sensor

#Объект number.umnaia_vanna_kontroller_l13 переименовать в number.smartbath_water_meter_1
number.smartbath_water_meter_1:
  friendly_name: 'Водосчетчик 1'
  icon: mdi:counter

#Объект number.umnaia_vanna_kontroller_l14 переименовать в number.smartbath_water_meter_1
number.smartbath_water_meter_2:
  friendly_name: 'Водосчетчик 2'
  icon: mdi:counter


#############################################################################
#################### Настройка объектов для сервопривода ####################
#Сервопривод для управления сливным клапаном
number.servo_start_position:
  friendly_name: 'Стартовая позиция'

number.servo_end_position:
  friendly_name: 'Конечная позиция'

number.servo_position:
  friendly_name: 'Позиция'

switch.servo_start_end:
  friendly_name: 'Стартовая/конечная позиция'

sensor.servo_sensor_position:
  friendly_name: 'Позиция'

switch.gateway_restart:
  friendly_name: 'Перезагрузить'

sensor.gateway_wifi_signal:
  friendly_name: 'Уровень WiFI сигнала'

#############################################################################################
#################### Настройка объектов для регулируемого шарового крана ####################
#Регулируемый шаровой кран Zigbee smart water valve (FK_V02) FrankEver
#Объект switch.umnaia_vanna_reguliruemyi_sharovoi_kran переименовать в switch.smartbath_water_valve
switch.smartbath_water_valve:
  friendly_name: 'Вода'
  icon: mdi:water-pump

#Объект number.umnaia_vanna_reguliruemyi_sharovoi_kran_threshold переименовать в number.smartbath_water_pressure_adjustment
number.smartbath_water_pressure_adjustment:
  friendly_name: 'Напор воды'
  icon: mdi:water-pump

#Объект sensor.umnaia_vanna_reguliruemyi_sharovoi_kran_threshold переименовать в sensor.smartbath_water_pressure_adjustment
sensor.smartbath_water_pressure_adjustment:
  friendly_name: 'Напор воды'
  icon: mdi:water-pump

#Объект number.umnaia_vanna_reguliruemyi_sharovoi_kran_timer переименовать в number.smartbath_water_valve_timer
number.smartbath_water_valve_timer:
  friendly_name: 'Таймер'
  icon: mdi:timer

#Объект number.umnaia_vanna_reguliruemyi_sharovoi_kran_timer переименовать в sensor.smartbath_water_valve_timer
sensor.smartbath_water_valve_timer:
  friendly_name: 'Таймер'
  icon: mdi:timer



```
  
</details>

## Внешний вид панели управление умной ванной

![image](https://user-images.githubusercontent.com/64090632/198380609-ce603a05-1940-4fbd-b22f-bf2949327132.png)
![image](https://user-images.githubusercontent.com/64090632/216819692-f9567986-587b-494f-a0e8-7bc26df382b8.png)


> Создаем любую карточку и переключаем карточку в текстовый редактор, далее копируем код. Кто не знает как это сделать, читаем "Пошагово как создать карточку в Lovelace и добавить код для панели управления" или пропускаем этот шаг

<details>
  <summary>Пошагово как создать карточку в Lovelace и добавить код для панели управления</summary>

**1) Нажимаем на 3 точки справа и выбираем "Изменить панель"**

![image](https://user-images.githubusercontent.com/64090632/198382192-f9d81bde-8b01-454b-8379-dbf0e7b4c52f.png)

**2) Добавляем карточку**

![image](https://user-images.githubusercontent.com/64090632/198381746-80731115-d7be-44bb-81a5-539d67c5e6c3.png)

**3) Выбираем любую карточку, например кнопка**

![image](https://user-images.githubusercontent.com/64090632/198382062-38ff0703-c832-4264-943e-c6b046294b8b.png)

**4) В открывшейся карточке выбираем "Текстовый редактор"**

![image](https://user-images.githubusercontent.com/64090632/198382406-3a3a1e1a-7957-48a9-a95e-eb32f5885b76.png)

**5) Стираем код полностью, потом копируем код ниже, вставляем и сохраняем **

![image](https://user-images.githubusercontent.com/64090632/198382532-4843b29f-8030-499d-b7bb-a7ca21ab293a.png)
![image](https://user-images.githubusercontent.com/64090632/198383001-0d3d5647-0f01-4727-a5ff-4507012db0f0.png)


</details>


<details>
  <summary>Код панели управления</summary>
  

```
type: horizontal-stack
cards:
  - type: vertical-stack
    cards:
      - square: false
        columns: 2
        type: grid
        cards:
          - type: custom:flex-horseshoe-card
            entities:
              - entity: sensor.smartbath_current_water_temperature
                attribute: temperature
                decimals: 1
                unit: °C
                area: Текущая °C воды
            show:
              horseshoe_style: lineargradient
            layout:
              states:
                - id: 0
                  entity_index: 0
                  xpos: 50
                  ypos: 60
                  styles:
                    - font-size: 4.5em;
              areas:
                - id: 0
                  entity_index: 0
                  xpos: 50
                  ypos: 35
                  styles:
                    - font-size: 1em;
                    - opacity: 0.8;
            horseshoe_scale:
              min: -10
              max: 40
            color_stops:
              '10': red
              '18': blue
          - type: custom:flex-horseshoe-card
            entities:
              - entity: >-
                  sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
                attribute: temperature
                decimals: 1
                unit: °C
                area: Целевая °C воды
            show:
              horseshoe_style: lineargradient
            layout:
              states:
                - id: 0
                  entity_index: 0
                  xpos: 50
                  ypos: 60
                  styles:
                    - font-size: 4.5em;
              areas:
                - id: 0
                  entity_index: 0
                  xpos: 50
                  ypos: 35
                  styles:
                    - font-size: 1em;
                    - opacity: 0.8;
            horseshoe_scale:
              min: -10
              max: 40
            color_stops:
              '10': red
              '18': blue
      - square: false
        columns: 3
        type: grid
        cards:
          - type: custom:mushroom-template-card
            primary: Уровень воды 1
            secondary: ''
            icon: >-
              {{ is_state("binary_sensor.smartbath_water_level_1","on") |
              iif("mdi:waves", "mdi:wave") }}
            multiline_secondary: true
            fill_container: true
            hold_action:
              action: none
            double_tap_action:
              action: none
            icon_color: >-
              {{ is_state("binary_sensor.smartbath_water_level_1","on") |
              iif("red", "green") }}
            layout: vertical
            tap_action:
              action: more-info
            entity: binary_sensor.smartbath_water_level_1
            card_mod:
              style: |
                ha-card {
                  --icon-size: 50px;
                  --icon-symbol-size: 0.7em;
                }
          - type: custom:mushroom-template-card
            primary: Уровень воды 2
            secondary: ''
            icon: >-
              {{ is_state("binary_sensor.smartbath_water_level_2","on") |
              iif("mdi:waves", "mdi:wave") }}
            layout: vertical
            multiline_secondary: true
            fill_container: true
            hold_action:
              action: none
            double_tap_action:
              action: none
            icon_color: >-
              {{ is_state("binary_sensor.smartbath_water_level_2","on") |
              iif("red", "green") }}
            entity: binary_sensor.smartbath_water_level_2
            tap_action:
              action: more-info
            card_mod:
              style: |
                ha-card {
                  --icon-size: 50px;
                  --icon-symbol-size: 0.7em;
                }
          - hours_to_show: 24
            graph: none
            type: sensor
            detail: 1
            entity: number.smartbath_water_meter_1
            icon: mdi:counter
            name: Водосчетчик
            unit: L
          - type: custom:mushroom-template-card
            primary: Человек в ванне
            secondary: ''
            icon: >-
              {{ is_state("binary_sensor.smartbath_occupancy","on") |
              iif("mdi:motion-sensor", "mdi:motion-sensor-off") }}
            layout: vertical
            multiline_secondary: true
            fill_container: true
            hold_action:
              action: none
            double_tap_action:
              action: none
            icon_color: >-
              {{ is_state("binary_sensor.smartbath_occupancy","on") | iif("red",
              "green") }}
            entity: binary_sensor.smartbath_occupancy
            tap_action:
              action: more-info
            card_mod:
              style: |
                ha-card {
                  --icon-size: 50px;
                  --icon-symbol-size: 0.7em;
                }
          - type: custom:mushroom-template-card
            primary: >-
              {% if
              is_state("input_boolean.smartbath_electric_drive_delay_on_off",
              "on") %}

              Задержка

              {% else %}

              Без задержки

              {% endif %}
            secondary: >-
              {% if
              is_state("input_boolean.smartbath_electric_drive_delay_on_off",
              "on") %}

              {{ states('input_number.smartbath_electric_drive_start_delay') }}
              сек

              {% else %}

              {% endif %}
            icon: mdi:camera-timer
            multiline_secondary: true
            fill_container: true
            hold_action:
              action: none
            double_tap_action:
              action: call-service
              service: input_boolean.toggle
              data: {}
              target:
                entity_id: input_boolean.smartbath_electric_drive_delay_on_off
            icon_color: >-
              {{
              is_state("input_boolean.smartbath_electric_drive_delay_on_off","on")
              | iif("green", "red") }}
            entity: input_number.smartbath_electric_drive_start_delay
            tap_action:
              action: more-info
            layout: vertical
            card_mod:
              style: |
                ha-card {
                  --icon-size: 50px;
                  --icon-symbol-size: 0.7em;
                }
          - type: custom:mushroom-template-card
            primary: |-
              {% if is_state("switch.servo_start_end", "on") %}
              Клапан открыт
              {% else %}
              Клапан закрыт
              {% endif %}
            secondary: 'Позиция: {{ states(''sensor.servo_sensor_position'')}}'
            icon: mdi:bathtub
            layout: vertical
            entity: switch.servo_start_end
            multiline_secondary: true
            fill_container: true
            hold_action:
              action: more-info
            double_tap_action:
              action: none
            icon_color: >-
              {{ is_state("switch.servo_start_end","on") | iif("green", "red")
              }}
            card_mod:
              style: |
                ha-card {
                  --icon-size: 50px;
                  --icon-symbol-size: 0.7em;
                }
      - type: custom:mushroom-light-card
        entity: light.smartbath_water_pressure_adjustment
        show_brightness_control: true
        show_color_control: true
        collapsible_controls: false
        primary_info: name
        name: Подача воды
        use_light_color: true
        show_color_temp_control: true
        secondary_info: state
        fill_container: false
        icon_type: icon
  - type: vertical-stack
    cards:
      - type: custom:thermostat-card
        entity: climate.smartbath_electric_drive_target_water_temperature
        step: 1
        pending: 2
        title: ''
      - square: true
        columns: 3
        type: grid
        cards:
          - type: custom:mushroom-template-card
            primary: Холоднее
            secondary: ''
            icon: mdi:arrow-left-bold
            layout: vertical
            fill_container: true
            multiline_secondary: true
            badge_icon: ''
            icon_color: >-
              {{ is_state("switch.smartbath_electric_drive_left","on") |
              iif("blue") }}
            badge_color: ''
            entity: switch.smartbath_electric_drive_left
            hold_action:
              action: more-info
            double_tap_action:
              action: none
            tap_action:
              action: toggle
            card_mod:
              style: |
                ha-card {
                  --icon-size: 60px;
                  --icon-symbol-size: 0.8em;
                }
          - type: custom:mushroom-template-card
            primary: Авто
            secondary: >-
              {{
              states('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature')
              }}
            icon: mdi:coolant-temperature
            layout: vertical
            entity: switch.smartbath_electric_drive_mixing_water
            fill_container: true
            multiline_secondary: true
            badge_icon: ''
            icon_color: >
              {% set temp =
              states('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature')
              %}

              {% if
              is_state("switch.smartbath_electric_drive_mixing_water","on") %}
                {% if temp == 'Комфорт' %} green
                {% elif temp == 'Холоднее' %} blue
                {% elif temp == 'Горячее' %} red
                {% endif %}
              {% endif %}
            badge_color: ''
            card_mod:
              style: |
                ha-card {
                  --icon-size: 60px;
                  --icon-symbol-size: 0.8em;
                }
          - type: custom:mushroom-template-card
            primary: Горячее
            secondary: ''
            icon: mdi:arrow-right-bold
            layout: vertical
            fill_container: true
            multiline_secondary: true
            badge_icon: ''
            icon_color: >-
              {{ is_state("switch.smartbath_electric_drive_right","on") |
              iif("red") }}
            badge_color: ''
            entity: switch.smartbath_electric_drive_right
            double_tap_action:
              action: none
            tap_action:
              action: toggle
            hold_action:
              action: more-info
            card_mod:
              style: |
                ha-card {
                  --icon-size: 60px;
                  --icon-symbol-size: 0.8em;
                }


```
  
</details>


## Lovelace
Необходимо скачать и установить интеграции:
* **Thermostat Card:** https://github.com/fineemb/lovelace-thermostat-card
* **Mushroom:** https://github.com/piitaya/lovelace-mushroom
* **Mushroom Themes:** https://github.com/piitaya/lovelace-mushroom-themes
* **Flex horseshoe card:** https://github.com/AmoebeLabs/flex-horseshoe-card
* **Lovelace layout card:** https://github.com/thomasloven/lovelace-layout-card
* **Card mod:** https://github.com/thomasloven/lovelace-card-mod




## Сенсоры и вспомогательные элементы

> Создаем файлик `smartbath_control.yaml` и вставляем в него код ниже как есть

<details>
  <summary>Сущности</summary>
  

```
#Умная ванна: Управление и сенсоры
#Шаблоны https://www.home-assistant.io/docs/configuration/templating/
#MQTT HVAC https://www.home-assistant.io/integrations/climate.mqtt/
#MQTT Switch https://www.home-assistant.io/integrations/switch.mqtt/
#Template Light https://www.home-assistant.io/integrations/light.template/
#Lovelace Thermostat Card https://github.com/fineemb/lovelace-thermostat-card
#Lovelace Mushroom https://github.com/piitaya/lovelace-mushroom
#Lovelace Flex horseshoe card https://github.com/AmoebeLabs/flex-horseshoe-card
#Lovelace Lovelace layout card https://github.com/thomasloven/lovelace-layout-card


################################ Сенсоры ################################
sensor:
#Целевая температура
#Объект: sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
  - platform: template
    sensors:
      smartbath_electric_drive_difference_between_current_and_target_water_temperature:
        friendly_name: "Сенсор: Целевая температура"
        icon_template: mdi:coolant-temperature
        value_template: >
            {% set current_temperature = states('sensor.smartbath_water_temperature') %}
            {% set target_temperature = state_attr('climate.smartbath_electric_drive_target_water_temperature','temperature') %}
            {% set sum = current_temperature|int(0)|round(0) - target_temperature|int(0)|round(0) %}
            {{ sum | abs }}

#Вращение мотора
#Объект: sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
      smartbath_electric_drive_decrease_or_increase_in_water_temperature:
        friendly_name: "Сенсор: Смешивание воды"
        icon_template: mdi:poker-chip
        value_template: >
            {% set current_temperature = states('sensor.smartbath_current_water_temperature') %}
            {% set target_temperature = state_attr('climate.smartbath_electric_drive_target_water_temperature','temperature') %}
            {% set sum = target_temperature|int(0)|round(0) - current_temperature|int(0)|round(0) %}
            {% if sum + 1 == 0 or sum - 1 == 0 or sum == 0 %} Комфорт
            {% elif sum + 1 < 0 %} Холоднее
            {% elif sum - 1 > 0 %} Горячее
            {% endif %}


################################ MQTT HVAC ################################
#Электропривод: Температура воды
#Объект: climate.smartbath_electric_drive_target_water_temperature
mqtt:
  climate:
    - unique_id: climate smartbath electric drive target water temperature
      object_id: smartbath electric drive target water temperature
      name: "Термостат: Температура воды"
      modes:
        - "off"
        - "auto"
      mode_command_topic: "custom_entities/bathroom/smartbath/mode/set"
      temperature_command_topic: "custom_entities/bathroom/smartbath/temperature/target"
      current_temperature_topic: "custom_entities/bathroom/smartbath/temperature/current"
      min_temp: 20
      max_temp: 50
      temp_step: 1
      precision: 0.1
      qos: 0
      retain: true
      icon: mdi:thermostat

################################ MQTT Switch ################################
#Электропривод: Смешивание воды
#Объект: switch.smartbath_electric_drive_mixing_water
  switch:
    - unique_id: switch smartbath electric drive mixing water
      object_id: smartbath electric drive mixing water
      name: "Выключатель: Смешивание воды"
      command_topic: "custom_entities/bathroom/smartbath/mode/set"
      state_topic: "custom_entities/bathroom/smartbath/mode/set"
      payload_on: "auto"
      payload_off: "off"
      qos: 0
      retain: true
      icon: mdi:poker-chip


################################ Вспомогательные элементы ################################
input_boolean:
#Задержка включения электропривода
#Объект: input_boolean.smartbath_electric_drive_delay_on_off
  smartbath_electric_drive_delay_on_off:
    name: "Задержка включения электропривода"
    icon: mdi:camera-timer

#Текущая температура воды
#Объект: input_number.smartbath_electric_drive_target_water_temperature
input_number:
  smartbath_electric_drive_target_water_temperature:
    name: "Текущая температура воды"
    min: 0
    max: 100
    step: 1
    mode: box
    unit_of_measurement: °C
    icon: mdi:coolant-temperature

#Задержка включения сервопривода
#Объект: input_number.smartbath_electric_drive_start_delay
  smartbath_electric_drive_start_delay:
    name: "Задержка включения сервопривода"
    min: 0
    max: 1000
    step: 1
    mode: box
    icon: mdi:camera-timer

#Напор воды. История
#Объект: input_number.smartbath_water_pressure_adjustment_history
  smartbath_water_pressure_adjustment_history:
    name: "Напор воды. История"
    min: 0
    max: 100
    step: 1
    mode: box
    icon: mdi:water-pump

#Напор воды. Выбор цвета h
#Объект: input_number.smartbath_color_h_input
  smartbath_color_h_input:
    name: "Напор воды. Выбор цвета h"
    min: 0
    max: 1000
    step: 1
    mode: box
    icon: mdi:palette

#Напор воды. Выбор цвета h
#Объект: input_number.smartbath_color_s_input
  smartbath_color_s_input:
    name: "Напор воды. Выбор цвета s"
    min: 0
    max: 1000
    step: 1
    mode: box
    icon: mdi:palette


################################ Template Light ################################
#Умная ванна: Напор воды
#Объект: light.smartbath_water_pressure_adjustment
light:
  - platform: template
    lights:
      smartbath_water_pressure_adjustment:
        friendly_name: "Умная ванна: Напор воды"
        icon_template: mdi:water-pump
        level_template: "{{ states('number.smartbath_water_pressure_adjustment')|int*2.55 }}"
        color_template: "({{states('input_number.smartbath_color_h_input') | int}}, {{states('input_number.smartbath_color_s_input') | int}})"
        turn_on:
          service: number.set_value
          data:
            value: "{{ states('input_number.smartbath_water_pressure_adjustment_history')|int }}"
          target:
            entity_id: number.smartbath_water_pressure_adjustment
        turn_off:
          - service: input_number.set_value
            data:
              value: "{{ states('number.smartbath_water_pressure_adjustment') }}"
            target:
              entity_id: input_number.smartbath_water_pressure_adjustment_history
          - service: number.set_value
            data:
              value: 0
            target:
              entity_id: number.smartbath_water_pressure_adjustment
        set_level:
          service: number.set_value
          data:
            value: "{{ (brightness|float /2.55) | int }}"
          target:
            entity_id: number.smartbath_water_pressure_adjustment
        set_color:
          - service: input_number.set_value
            data:
              value: "{{ h }}"
              entity_id: input_number.smartbath_color_h_input
          - service: input_number.set_value
            data:
              value: "{{ s }}"
              entity_id: input_number.smartbath_color_s_input


```
  
</details>




## Автоматизация

> Создаем автоматизации через веб интерфейс. Создать новую автоматизацию, справа вверху нажать на 3 точки, выбрать текстовый редактор, копируем код ниже, вставляем и сохраняем, у вас будут создавать автоматизации. Ничего не меняем. Там все привязано к сенсорам и выключателям

<details>
  <summary>Автоматизация №1: Умная ванна: Смешивание воды. Синхронное управление</summary>
  

```
alias: "Умная ванна: Смешивание воды. Синхронное управление"
description: >-
  Синхронное включение и выключение режима авто между выключателем и
  термостатом 
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: Смешивание воды включено
    from: "off"
    to: "on"
    id: Смешивание воды включено
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: Смешивание воды выключено
    from: "on"
    to: "off"
    id: Смешивание воды выключено
condition: []
action:
  - choose:
      - conditions:
          - condition: trigger
            id: Смешивание воды включено
            alias: Смешивание воды включено
        sequence:
          - service: climate.set_hvac_mode
            data:
              hvac_mode: auto
            target:
              entity_id: climate.smartbath_electric_drive_target_water_temperature
      - conditions:
          - condition: trigger
            id: Смешивание воды выключено
            alias: Смешивание воды выключено
        sequence:
          - service: climate.set_hvac_mode
            data:
              hvac_mode: "off"
            target:
              entity_id: climate.smartbath_electric_drive_target_water_temperature
mode: single


```
  
</details>

<details>
  <summary>Автоматизация №2: Умная ванна: Передача текущей температуры воды в mqtt climate</summary>
  
```
alias: "Умная ванна: Передача текущей температуры воды в mqtt climate"
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.smartbath_current_water_temperature
    alias: Текущая температура воды
condition: []
action:
  - service: mqtt.publish
    data:
      topic: custom_entities/bathroom/smartbath/temperature/current
      payload_template: "{{ states('sensor.smartbath_current_water_temperature') }}"
      qos: "0"
      retain: true
mode: single

```

  
</details>

<details>
  <summary>Автоматизация №3: Умная ванна: Смешивание воды без таймера. Холоднее</summary>
  
```
alias: "Умная ванна: Смешивание воды без таймера. Холоднее"
description: >-
  Смешивание воды делается с помощью трехходового клапана с электроприводом.
  Если включено смешивание воды и текущая температура воды будет ниже или выше
  установленной, то будет запущено смешивание воды. Смешивание воды работает без
  таймера
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Выключатель: Смешивание воды. Авто"
    id: "Выключатель: Смешивание воды. Авто"
    from: "off"
    to: "on"
  - platform: state
    entity_id:
      - climate.smartbath_electric_drive_target_water_temperature
    from: "off"
    to: auto
    alias: "Климат: Смешивание воды. Авто"
    id: "Климат: Смешивание воды. Авто"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
    alias: "Сенсор: Целевая температура"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    alias: "Сенсор: Вращение мотора"
  - platform: state
    entity_id:
      - input_boolean.smartbath_electric_drive_delay_on_off
    alias: Задержка включения сервопривода выключена
    from: "on"
    to: "off"
    for:
      hours: 0
      minutes: 0
      seconds: 2
condition:
  - condition: template
    value_template: >-
      {{
      is_state('climate.smartbath_electric_drive_target_water_temperature','auto')
      }}
    alias: Авто смешивание воды включено
  - condition: template
    alias: Задержка включения сервопривода выключена
    value_template: >-
      {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off', 'off')
      }}
action:
  - choose:
      - conditions:
          - condition: template
            value_template: >-
              {{
              is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature',
              'Холоднее') }}
            alias: Увеличить подачу холодной воды
        sequence:
          - service: switch.turn_off
            data: {}
            target:
              entity_id:
                - switch.smartbath_electric_drive_right
            alias: Выключить вращение мотора вправо
          - delay:
              hours: 0
              minutes: 0
              seconds: 1
              milliseconds: 0
            alias: Задержка 1 секунда
          - service: switch.turn_on
            data: {}
            alias: Включить вращение мотора влево
            target:
              entity_id: switch.smartbath_electric_drive_left
      - conditions:
          - condition: template
            value_template: >-
              {{
              is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature',
              'Комфорт') }}
            alias: Комфортная температура воды
        sequence:
          - service: switch.turn_off
            data: {}
            target:
              entity_id: switch.smartbath_electric_drive_left
            alias: Выключить вращение мотора влево
mode: restart


```
  
</details>

<details>
  <summary>Автоматизация №4: Умная ванна: Смешивание воды без таймера. Горячее</summary>
  
```
alias: "Умная ванна: Смешивание воды без таймера. Горячее"
description: >-
  Смешивание воды делается с помощью трехходового клапана с электроприводом.
  Если включено смешивание воды и текущая температура воды будет ниже или выше
  установленной, то будет запущено смешивание воды. Смешивание воды работает без
  таймера
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Выключатель: Смешивание воды. Авто"
    id: "Выключатель: Смешивание воды. Авто"
    from: "off"
    to: "on"
  - platform: state
    entity_id:
      - climate.smartbath_electric_drive_target_water_temperature
    from: "off"
    to: auto
    alias: "Климат: Смешивание воды. Авто"
    id: "Климат: Смешивание воды. Авто"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
    alias: "Сенсор: Целевая температура"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    alias: "Сенсор: Вращение мотора"
  - platform: state
    entity_id:
      - input_boolean.smartbath_electric_drive_delay_on_off
    alias: Задержка включения сервопривода выключена
    from: "on"
    to: "off"
    for:
      hours: 0
      minutes: 0
      seconds: 2
condition:
  - condition: template
    value_template: >-
      {{
      is_state('climate.smartbath_electric_drive_target_water_temperature','auto')
      }}
    alias: Авто смешивание воды включено
  - condition: template
    alias: Задержка включения сервопривода выключена
    value_template: >-
      {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off', 'off')
      }}
action:
  - choose:
      - conditions:
          - condition: template
            value_template: >-
              {{
              is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature',
              'Горячее') }}
            alias: Увеличить подачу горячей воды
        sequence:
          - service: switch.turn_off
            data: {}
            target:
              entity_id: switch.smartbath_electric_drive_left
            alias: Выключить вращение мотора влево
          - delay:
              hours: 0
              minutes: 0
              seconds: 1
              milliseconds: 0
            alias: Задержка 1 секунда
          - service: switch.turn_on
            data: {}
            target:
              entity_id:
                - switch.smartbath_electric_drive_right
            alias: Включить вращение мотора вправо
      - conditions:
          - condition: template
            value_template: >-
              {{
              is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature',
              'Комфорт') }}
            alias: Комфортная температура воды
        sequence:
          - service: switch.turn_off
            data: {}
            target:
              entity_id: switch.smartbath_electric_drive_right
            alias: Выключить вращение мотора вправо
mode: restart


```
  
</details>

<details>
  <summary>Автоматизация №5: Умная ванна: Смешивание воды с таймером. Холоднее </summary>
  
```
alias: "Умная ванна: Смешивание воды с таймером. Холоднее"
description: >-
  Смешивание воды делается с помощью трехходового клапана с электроприводом.
  Если включено смешивание воды и текущая температура воды будет ниже или выше
  установленной, то будет запущено смешивание воды.
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Выключатель: Смешивание воды"
  - platform: state
    entity_id:
      - climate.smartbath_electric_drive_target_water_temperature
    from: "off"
    to: auto
    alias: "Термостат: Температура воды"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    from: Стоп
    alias: "Сенсор: Смешивание воды"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
    alias: "Сенсор: Целевая температура"
  - platform: state
    entity_id:
      - input_boolean.smartbath_electric_drive_delay_on_off
    alias: Задержка включения электропривода
condition:
  - condition: template
    value_template: >-
      {{
      is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Холоднее')
      }}
    alias: Увеличить подачу холодной воды
  - condition: template
    value_template: >-
      {{
      is_state('climate.smartbath_electric_drive_target_water_temperature','auto')
      }}
    alias: Авто смешивание воды включено
  - condition: template
    value_template: >-
      {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off', 'on')
      }}
    alias: Задержка включения электропривода включена
action:
  - choose:
      - conditions:
          - condition: template
            value_template: >-
              {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off',
              'on') }}
            alias: Задержка включения электропривода включена
        sequence:
          - repeat:
              until:
                - condition: or
                  conditions:
                    - condition: template
                      alias: >-
                        Вращение клапана до тех пор, пока не будет достигнута
                        комфортная температура воды
                      value_template: >-
                        {{
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Комфорт')
                        }}
                    - condition: template
                      alias: Задержка включения электропривода выключена
                      value_template: >-
                        {{
                        is_state('input_boolean.smartbath_electric_drive_delay_on_off',
                        'off') }}
                  alias: Условие или
              sequence:
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Холоднее')
                        }}
                      alias: Увеличивается подача холодной воды
                    - condition: template
                      value_template: >-
                        {{ not
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Горячее')
                        }}
                      alias: Уменьшается подача горячей воды
                    - condition: template
                      value_template: >-
                        {{
                        is_state('switch.smartbath_electric_drive_mixing_water','on')
                        }}
                      alias: Смешивание воды включено
                  then:
                    - service: switch.turn_on
                      data: {}
                      alias: Включить вращение мотора электропривода налево
                      target:
                        entity_id: switch.smartbath_electric_drive_left
                  alias: Если смешивание воды включено, то запустить действие
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smartbath_electric_drive_start_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка выключения электропривода
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('input_boolean.smartbath_electric_drive_delay_on_off',
                        'on') }}
                      alias: Задержка включения электропривода включена
                  then:
                    - service: switch.turn_off
                      data: {}
                      target:
                        entity_id:
                          - switch.smartbath_electric_drive_left
                      alias: Выключить вращение мотора электропривода налево
                  alias: >-
                    Если задержка включения электропривода включена, то
                    выключить вращение мотора электропривода налево
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smartbath_electric_drive_start_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка включения электропривода
            alias: >-
              Вращение клапана до тех пор, пока не будет достигнута комфортная
              температура воды
      - conditions:
          - condition: template
            value_template: >-
              {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off',
              'off') }}
            alias: Задержка включения электропривода выключена
        sequence:
          - repeat:
              until:
                - condition: template
                  alias: >-
                    Вращение клапана до тех пор, пока не будет достигнута
                    комфортная температура воды
                  value_template: >-
                    {{
                    is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Комфорт')
                    }}
              sequence:
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Холоднее')
                        }}
                      alias: Увеличивается подача холодной воды
                    - condition: template
                      value_template: >-
                        {{ not
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Горячее')
                        }}
                      alias: Уменьшается подача горячей воды
                    - condition: template
                      value_template: >-
                        {{
                        is_state('switch.smartbath_electric_drive_mixing_water','on')
                        }}
                      alias: Смешивание воды включено
                  then:
                    - service: switch.turn_on
                      data: {}
                      target:
                        entity_id:
                          - switch.smartbath_electric_drive_left
                      alias: Включить вращение электропривода налево
                  alias: Если смешивание воды включено, то запустить действие
            alias: >-
              Вращение клапана до тех пор, пока не будет достигнута комфортная
              температура воды
mode: restart

```
  
</details>

<details>
  <summary>Автоматизация №6: Умная ванна: Смешивание воды с таймером. Горячее</summary>
  
```
alias: "Умная ванна: Смешивание воды с таймером. Горячее"
description: >-
  Смешивание воды делается с помощью трехходового клапана с электроприводом.
  Если включено смешивание воды и текущая температура воды будет ниже или выше
  установленной, то будет запущено смешивание воды.
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Выключатель: Смешивание воды"
  - platform: state
    entity_id:
      - climate.smartbath_electric_drive_target_water_temperature
    from: "off"
    to: auto
    alias: "Термостат: Температура воды"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    from: Стоп
    alias: "Сенсор: Смешивание воды"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
    alias: "Сенсор: Целевая температура"
  - platform: state
    entity_id:
      - input_boolean.smartbath_electric_drive_delay_on_off
    alias: Задержка включения электропривода
condition:
  - condition: template
    value_template: >-
      {{
      is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Горячее')
      }}
    alias: Увеличить подачу горячей воды
  - condition: template
    value_template: >-
      {{
      is_state('climate.smartbath_electric_drive_target_water_temperature','auto')
      }}
    alias: Авто смешивание воды включено
  - condition: template
    value_template: >-
      {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off', 'on')
      }}
    alias: Задержка включения электропривода включена
action:
  - choose:
      - conditions:
          - condition: template
            value_template: >-
              {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off',
              'on') }}
            alias: Задержка включения электропривода включена
        sequence:
          - repeat:
              until:
                - condition: or
                  conditions:
                    - condition: template
                      alias: >-
                        Вращение клапана до тех пор, пока не будет достигнута
                        комфортная температура воды
                      value_template: >-
                        {{
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Комфорт')
                        }}
                    - condition: template
                      alias: Задержка включения электропривода выключена
                      value_template: >-
                        {{
                        is_state('input_boolean.smartbath_electric_drive_delay_on_off',
                        'off') }}
                  alias: Условие или
              sequence:
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Горячее')
                        }}
                      alias: Увеличивается подача горячей воды
                    - condition: template
                      value_template: >-
                        {{ not
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Холоднее')
                        }}
                      alias: Уменьшается подача холодной воды
                    - condition: template
                      value_template: >-
                        {{
                        is_state('switch.smartbath_electric_drive_mixing_water','on')
                        }}
                      alias: Смешивание воды включено
                  then:
                    - service: switch.turn_on
                      data: {}
                      target:
                        entity_id:
                          - switch.smartbath_electric_drive_right
                      alias: Включить вращение мотора электропривода направо
                  alias: Если смешивание воды включено, то запустить действие
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smartbath_electric_drive_start_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка выключения электропривода
                - service: switch.turn_off
                  data: {}
                  target:
                    entity_id:
                      - switch.smartbath_electric_drive_right
                  alias: Выключить вращение мотора электропривода направо
                - delay:
                    hours: 0
                    minutes: 0
                    seconds: >-
                      {{
                      states('input_number.smartbath_electric_drive_start_delay')|round(0)
                      }}
                    milliseconds: 0
                  alias: Задержка включения электропривода
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('input_boolean.smartbath_electric_drive_delay_on_off',
                        'on') }}
                      alias: Задержка включения электропривода включена
                  then:
                    - service: switch.turn_off
                      data: {}
                      target:
                        entity_id:
                          - switch.smartbath_electric_drive_right
                      alias: Выключить вращение мотора электропривода направо
                  alias: >-
                    Если задержка включения электропривода включена, то
                    выключить вращение мотора электропривода направо
            alias: >-
              Вращение клапана до тех пор, пока не будет достигнута комфортная
              температура воды
      - conditions:
          - condition: template
            value_template: >-
              {{ is_state('input_boolean.smartbath_electric_drive_delay_on_off',
              'off') }}
            alias: Задержка включения электропривода выключена
        sequence:
          - repeat:
              until:
                - condition: template
                  alias: >-
                    Вращение клапана до тех пор, пока не будет достигнута
                    комфортная температура воды
                  value_template: >-
                    {{
                    is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Комфорт')
                    }}
              sequence:
                - if:
                    - condition: template
                      value_template: >-
                        {{
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Горячее')
                        }}
                      alias: Увеличивается подача горячей воды
                    - condition: template
                      value_template: >-
                        {{ not
                        is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Холоднее')
                        }}
                      alias: Уменьшается подача холодной воды
                    - condition: template
                      value_template: >-
                        {{
                        is_state('switch.smartbath_electric_drive_mixing_water','on')
                        }}
                      alias: Смешивание воды включено
                  then:
                    - service: switch.turn_on
                      data: {}
                      target:
                        entity_id:
                          - switch.smartbath_electric_drive_right
                      alias: Включить вращение электропривода направо
                  alias: Если смешивание воды включено, то запустить действие
            alias: >-
              Вращение клапана до тех пор, пока не будет достигнута комфортная
              температура воды
mode: restart

```
  
</details>

<details>
  <summary>Автоматизация №7: Умная ванна: Смешивание воды выключено</summary>
  
```
alias: "Умная ванна: Смешивание воды выключено"
description: >-
  При выключении авто режима смешивания холодной и горячей воды, вращение
  электропривода выключается
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Выключатель: Смешивание воды. Выключено"
    from: "on"
    to: "off"
    id: Смешивание воды выключено
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    to: Комфорт
    alias: "Сенсор: Смешивание воды. Комфорт"
    id: Комфортная температура воды
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_left
    alias: "Электропривод: Налево"
    id: "Электропривод: Налево"
    from: "off"
    to: "on"
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_right
    alias: "Электропривод: Направо"
    id: "Электропривод: Направо"
    from: "off"
    to: "on"
  - platform: state
    entity_id:
      - input_boolean.smartbath_electric_drive_delay_on_off
    alias: Задержка включения сервопривода выключена
    from: "on"
    to: "off"
    id: Задержка включения сервопривода выключена
    for:
      hours: 0
      minutes: 0
      seconds: 0
condition: []
action:
  - choose:
      - conditions:
          - condition: or
            conditions:
              - condition: trigger
                id: Смешивание воды выключено
                alias: Смешивание воды выключено
              - condition: trigger
                id: Комфортная температура воды
                alias: Комфортная температура воды
              - condition: trigger
                id: Задержка включения сервопривода выключена
                alias: Задержка включения сервопривода выключена
            alias: Условие или
        sequence:
          - service: switch.turn_off
            data: {}
            target:
              entity_id:
                - switch.smartbath_electric_drive_left
                - switch.smartbath_electric_drive_right
            alias: Выключить электропривод
      - conditions:
          - condition: trigger
            id: "Электропривод: Налево"
            alias: "Электропривод: Налево"
        sequence:
          - if:
              - condition: template
                value_template: "{{ is_state('switch.smartbath_electric_drive_right','on') }}"
                alias: "Электропривод: Направо включено"
            then:
              - service: switch.turn_off
                data: {}
                target:
                  entity_id: switch.smartbath_electric_drive_right
                alias: Выключить выключатель электропривода направо
            alias: >-
              Если включен электропривод направо, то выключить выключатель
              направо
      - conditions:
          - condition: trigger
            id: "Электропривод: Направо"
            alias: "Электропривод: Направо"
        sequence:
          - if:
              - condition: template
                value_template: "{{ is_state('switch.smartbath_electric_drive_left','on') }}"
                alias: "Электропривод: Налево включено"
            then:
              - service: switch.turn_off
                data: {}
                target:
                  entity_id: switch.smartbath_electric_drive_left
                alias: Выключить выключатель электропривода налево
            alias: Если включен электропривод налево, то выключить выключатель налево
mode: parallel
max: 10

```
  
</details>