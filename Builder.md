**Builder** - Отделяет конструирование сложного объекта от его представления, так что в результате одного и того же процесса конструирования могут получаться разные представления.

В примере рассмотрен вариант построения автомобилей на основе класса **Car**, но разной конфигурации и разных производителей. Тип определяется на основание конкретного строителя**(VazBuilder или UazBulder)**, которые передаются распорядителю**(Director)** и он оперируя переданным строителем, конструирует соответствующий объект **Car**

![builder](https://github.com/Antowka/patterns/blob/master/doc/Builder.jpeg?raw=true)

Пример шаблона: https://github.com/Antowka/patterns/tree/master/src/main/java/ru/antowka/patterns/builder

Пример запуска: https://github.com/Antowka/patterns/blob/master/src/test/java/ru/antowka/patterns/builder/TestBuilder.java