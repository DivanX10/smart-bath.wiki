111


## Сенсоры и вспомогательные элементы

> Создаем файлик `smartbath_control.yaml` и вставляем в него код ниже как есть

<details>
  <summary>Сущности</summary>
  

```
#Умная ванна: Управление и сенсоры
#Шаблоны https://www.home-assistant.io/docs/configuration/templating/
#MQTT HVAC https://www.home-assistant.io/integrations/climate.mqtt/
#MQTT Switch https://www.home-assistant.io/integrations/switch.mqtt/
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
        friendly_name: "Целевая температура"
        icon_template: mdi:coolant-temperature
        value_template: >
            {% set current_temperature = states('sensor.smartbath_water_temperature') %}
            {% set target_temperature = state_attr('climate.smartbath_electric_drive_target_water_temperature','temperature') %}
            {% set sum = current_temperature|int(0)|round(0) - target_temperature|int(0)|round(0) %}
            {{ sum | abs }}

#Вращение мотора
#Объект: sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
      smartbath_electric_drive_decrease_or_increase_in_water_temperature:
        friendly_name: "Вращение мотора"
        icon_template: mdi:poker-chip
        value_template: >
            {% set current_temperature = states('sensor.smartbath_current_water_temperature') %}
            {% set target_temperature = state_attr('climate.smartbath_electric_drive_target_water_temperature','temperature') %}
            {% set sum = target_temperature|int(0)|round(0) - current_temperature|int(0)|round(0) %}
            {% if sum == 0 %} Стоп
            {% elif sum < 0 %} Влево
            {% elif sum > 0 %} Вправо
            {% endif %}


################################ MQTT HVAC ################################
#Электропривод: Температура воды
#Объект: climate.smartbath_electric_drive_target_water_temperature
mqtt:
  climate:
    - unique_id: climate smartbath electric drive target water temperature
      object_id: smartbath electric drive target water temperature
      name: "Электропривод: Температура воды"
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
      name: "Электропривод: Смешивание воды"
      command_topic: "custom_entities/bathroom/smartbath/mode/set"
      state_topic: "custom_entities/bathroom/smartbath/mode/set"
      payload_on: "auto"
      payload_off: "off"
      qos: 0
      retain: true
      icon: mdi:poker-chip


################################ Вспомогательные элементы ################################
#Целевая температура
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

#Целевая температура
#Объект: input_number.smartbath_electric_drive_start_delay
  smartbath_electric_drive_start_delay:
    name: "Задержка включения сервопривода"
    min: 0
    max: 1000
    step: 1
    mode: box
    icon: mdi:camera-timer
```
  
</details>




## Автоматизация

> Создаем автоматизации через веб интерфейс. Создать новую автоматизацию, справа вверху нажать на 3 точки, выбрать текстовый редактор, копируем код ниже, вставляем и сохраняем, у вас будут создавать автоматизации. Ничего не меняем. Там все привязано к сенсорам и выключателям

<details>
  <summary>Автоматизация №1: Умная ванна: Электропривод. Смешивание воды. Синхронное управление</summary>
  

```
alias: "Умная ванна: Электропривод. Смешивание воды. Синхронное управление"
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
  <summary>Автоматизация №2: Умная ванна: Электропривод. Смешивание воды выключено</summary>
  
```
alias: "Умная ванна: Электропривод. Смешивание воды выключено"
description: >-
  При выключении авто режима смешивания холодной и горячей воды, вращение
  электропривода выключается
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Электропривод: Смешивание воды выключено"
    from: "on"
    to: "off"
    id: Смешивание воды выключено
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    to: Стоп
    alias: "Сенсор: Вращение мотора стоп"
    id: Вращение мотора стоп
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
                id: Вращение мотора стоп
                alias: Вращение мотора стоп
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

<details>
  <summary>Автоматизация №3: Умная ванна: Электропривод. Смешивание воды. Горячее</summary>
  
```
alias: "Умная ванна: Электропривод. Смешивание воды. Горячее"
description: >-
  Смешивание воды делается с помощью трехходового клапана с электроприводом.
  Если включено смешивание воды и текущая температура воды будет ниже или выше
  установленной, то будет запущено смешивание воды.
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Электропривод: Смешивание воды. Все статусы"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    from: Стоп
    alias: "Сенсор: Вращение мотора"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
    alias: "Сенсор: Целевая температура"
  - platform: state
    entity_id:
      - climate.smartbath_electric_drive_target_water_temperature
    from: "off"
    to: auto
    alias: "Электропривод: Температура воды"
condition:
  - condition: template
    value_template: >-
      {{
      is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Вправо')
      }}
    alias: "Сенсор: Вращение мотора направо"
  - condition: template
    value_template: >-
      {{
      is_state('climate.smartbath_electric_drive_target_water_temperature','auto')
      }}
    alias: Авто смешивание воды включено
action:
  - repeat:
      until:
        - condition: template
          alias: Вращение клапана до тех пор, пока не будет стоп
          value_template: >-
            {{
            is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Стоп')
            }}
      sequence:
        - if:
            - condition: template
              value_template: >-
                {{
                is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Вправо')
                }}
              alias: "Сенсор: Вращение мотора направо"
            - condition: template
              value_template: >-
                {{ not
                is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Влево')
                }}
              alias: "Сенсор: Вращение мотора не влево"
            - condition: template
              value_template: >-
                {{ is_state('switch.smartbath_electric_drive_mixing_water','on')
                }}
              alias: Смешивание воды включено
          then:
            - service: switch.turn_on
              data: {}
              target:
                entity_id:
                  - switch.smartbath_electric_drive_right
              alias: Включить вращение мотора направо
          alias: Если в сенсоре есть вращение, то запустить действие
        - delay:
            hours: 0
            minutes: 0
            seconds: >-
              {{
              states('input_number.smartbath_electric_drive_start_delay')|round(0)
              }}
            milliseconds: 0
          alias: Задержка выключения сервопривода
        - service: switch.turn_off
          data: {}
          target:
            entity_id:
              - switch.smartbath_electric_drive_right
          alias: Выключить вращение мотора
        - delay:
            hours: 0
            minutes: 0
            seconds: >-
              {{
              states('input_number.smartbath_electric_drive_start_delay')|round(0)
              }}
            milliseconds: 0
          alias: Задержка включения сервопривода
    alias: Вращение клапана будет до тех пор, пока не будет стоп
mode: restart

```
  
</details>

<details>
  <summary>Автоматизация №4: Умная ванна: Электропривод. Смешивание воды. Холоднее</summary>
  
```
alias: "Умная ванна: Электропривод. Смешивание воды. Холоднее"
description: >-
  Смешивание воды делается с помощью трехходового клапана с электроприводом.
  Если включено смешивание воды и текущая температура воды будет ниже или выше
  установленной, то будет запущено смешивание воды.
trigger:
  - platform: state
    entity_id:
      - switch.smartbath_electric_drive_mixing_water
    alias: "Электропривод: Смешивание воды. Все статусы"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature
    from: Стоп
    alias: "Сенсор: Вращение мотора"
  - platform: state
    entity_id:
      - >-
        sensor.smartbath_electric_drive_difference_between_current_and_target_water_temperature
    alias: "Сенсор: Целевая температура"
  - platform: state
    entity_id:
      - climate.smartbath_electric_drive_target_water_temperature
    from: "off"
    to: auto
    alias: "Электропривод: Температура воды"
condition:
  - condition: template
    value_template: >-
      {{
      is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Влево')
      }}
    alias: "Сенсор: Вращение мотора налево"
  - condition: template
    value_template: >-
      {{
      is_state('climate.smartbath_electric_drive_target_water_temperature','auto')
      }}
    alias: Авто смешивание воды включено
action:
  - repeat:
      until:
        - condition: template
          alias: Вращение клапана до тех пор, пока не будет стоп
          value_template: >-
            {{
            is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Стоп')
            }}
      sequence:
        - if:
            - condition: template
              value_template: >-
                {{
                is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Влево')
                }}
              alias: "Сенсор: Вращение мотора налево"
            - condition: template
              value_template: >-
                {{ not
                is_state('sensor.smartbath_electric_drive_decrease_or_increase_in_water_temperature','Вправо')
                }}
              alias: "Сенсор: Вращение мотора не вправо"
            - condition: template
              value_template: >-
                {{ is_state('switch.smartbath_electric_drive_mixing_water','on')
                }}
              alias: Смешивание воды включено
          then:
            - service: switch.turn_on
              data: {}
              target:
                entity_id:
                  - switch.smartbath_electric_drive_left
              alias: Включить вращение мотора налево
          alias: Если в сенсоре есть вращение, то запустить действие
        - delay:
            hours: 0
            minutes: 0
            seconds: >-
              {{
              states('input_number.smartbath_electric_drive_start_delay')|round(0)
              }}
            milliseconds: 0
          alias: Задержка выключения сервопривода
        - service: switch.turn_off
          data: {}
          target:
            entity_id:
              - switch.smartbath_electric_drive_left
          alias: Выключить вращение мотора
        - delay:
            hours: 0
            minutes: 0
            seconds: >-
              {{
              states('input_number.smartbath_electric_drive_start_delay')|round(0)
              }}
            milliseconds: 0
          alias: Задержка включения сервопривода
    alias: Вращение клапана будет до тех пор, пока не будет стоп
mode: restart

```
  
</details>

<details>
  <summary>Автоматизация №5: Умная ванна: Передача текущей температуры воды в mqtt climate</summary>
  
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