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
Меняется только оригинальная плата на esp8266 mini wemos и драйвер двигателя L9110S, все остальное сохраняется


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











