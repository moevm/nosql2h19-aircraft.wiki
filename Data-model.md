# Модель Данных
## Графическое представление
![](https://github.com/moevm/nosql2h19-aircraft/blob/master/data%20model.png)
![](https://github.com/moevm/nosql2h19-aircraft/blob/master/another%20model.png)
# Описание назначений коллекций, типов данных и сущностей.
В качестве СУБД используется Neo4j.
* Node - 15b
* Relationships - 34b

**Properties** 
* Engine:  Height(int 32B), Width(int 32B), Length(int 32B). Total = 32 + 32 + 32 
* Part1 :  Height(int 32B), Width(int 32B), Length(int 32B). Total = 32 + 32 + 32 
## Оценка удального объема информации, хранимой в модели.
Пусть N - Node, R -Relationship
R = 5*N
Общий объем V = (15N + 345N) * 96 = 9250N
## Избыточность модели
фактический объем V = 9250N

Чистый объем V = (N + R)*96 = 6N*96 = 576N

Избыточность V = 9250N / 576N = ~ 16
## Направление роста модели при увеличении количества объектов каждой сущности.
Модель линейна для каждой сущности
## Запросы 
1. Определить какие части принадлежат к  Wings.

`MATCH (:Planes{name:Wings})-[PartOf] -> (e:Planes) RETURN e.name`

2. Определить все части двигателя(до 2ух уровней).

`MATCH (:Planes {name:'Engine'})-[PartOF*1..2]->(e.Planes) RETURN e.name`

