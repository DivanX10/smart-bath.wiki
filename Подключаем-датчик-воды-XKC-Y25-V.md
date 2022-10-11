
<details>
  <summary>Схема подключения датчика воды XKC-Y25-V</summary>
  

![image](https://user-images.githubusercontent.com/64090632/195188493-2e39abd9-81ea-42e5-a896-7d1f17de791e.png)
  
</details>

<details>
  <summary>Собираем прошивку для водосчетчика в конфигураторе прошивки</summary>

Подключив датчики к 6 и 7 выходу реле, мы указываем на входе 6 GPIO P02 и на входе 7 GPIO P01, а на выходе 6 GPIO P35(любой свободный) и на выходе 7 GPIO P36(любой свободный). Выставляем как на скриншоте.
  
> После того как сконфигурируете свою прошивку, эту прошивку нужно залить в 8-ми канальное реле. Как это сделать, читаем [здесь](https://github.com/DivanX10/smart-bath/wiki/Как-залить-собранную-прошивку-в-8-ми-канальное-реле%3F). Также читаем [Как в zigbee2mqtt подключить внешний конвертер?](https://github.com/DivanX10/smart-bath/wiki/Как-в-zigbee2mqtt-подключить-внешний-конвертер%3F)

![image](https://user-images.githubusercontent.com/64090632/195188660-77bf9ba2-6346-4525-a3ac-f10d0831602d.png)
  
</details>