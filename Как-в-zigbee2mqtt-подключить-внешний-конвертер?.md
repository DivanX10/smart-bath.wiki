После того как в конфигураторе прошивки в разделе Эксперт вы создадите внешний конвертер и присвоите имя, то этот внешний конвертер нужно закинуть в папку zigbee2mqtt. Я использую в Home Assistant аддон zigbee2mqtt. Останавливаем аддон zigbee2mqtt, далее копируем наш файл(внешний конвертер) в папку zigbee2mqtt. Я именовал файл(внешний конвертер) smart_bath.js. Далее открываем конфигурационный файл configuration.yaml, который находится в zigbee2mqtt и добавляем строки

```
external_converters:
  - smart_bath.js
```

![image](https://user-images.githubusercontent.com/64090632/195196063-c065b5fa-7657-4c61-86d2-e9acd986e195.png)

Наглядный вид файлов в папке zigbee2mqtt, где лежат внешние конвертеры и прочие файлы

![image](https://user-images.githubusercontent.com/64090632/195196218-be6ff4f3-b59a-45ec-bd93-53f36820dc3a.png)


Более подробно про внешние конвертеры можно прочитать [здесь](https://www.zigbee2mqtt.io/advanced/support-new-devices/01_support_new_devices.html#_3-adding-converter-s-for-your-device)