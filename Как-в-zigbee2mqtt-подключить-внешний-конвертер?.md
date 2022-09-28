После того как в конфигураторе прошивки в разделе Эксперт вы создадите внешний конвертер и присвоите имя, то этот внешний конвертере нужно закинуть в папку zigbee2mqtt. Я использую в Home Assistant аддон zigbee2mqtt. Останавливаем аддон zigbee2mqtt, далее копируем наш файл(внешний конвертер) в папку zigbee2mqtt. Я именовал файл(внешний конвертер) 2_switch_and_1_counter.js. Далее открываем конфигурационный файл configuration.yaml, который находится в zigbee2mqtt и добавляем строки

```
external_converters:
  - 2_switch_and_1_counter.js
```

![image](https://user-images.githubusercontent.com/64090632/192893549-4e556d3f-115d-4d65-a00c-dc76ed77be25.png)

Наглядный вид файлов в папке zigbee2mqtt, где лежат внешние конвертеры и прочие файлы

![image](https://user-images.githubusercontent.com/64090632/192893961-85aa88e9-e6f1-4fb7-b9c0-980b17e51782.png)



Более подробно про внешние конвертеры можно прочитать [здесь](https://www.zigbee2mqtt.io/advanced/support-new-devices/01_support_new_devices.html#_3-adding-converter-s-for-your-device)