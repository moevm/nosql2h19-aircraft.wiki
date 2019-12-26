# Модель Данных
## Графическое представление
![](https://github.com/moevm/nosql2h19-aircraft/blob/master/Neo4jModel.png)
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
Общий объем V = (15N + 35N) * 96 = 4800N
## Избыточность модели
фактический объем V = 4800N

Чистый объем V = (N + R)*96 = 6N*96 = 576N

Избыточность V = 4800N / 576N = ~ 8.3
## Направление роста модели при увеличении количества объектов каждой сущности.

Количество объема не будет расти, так как все данные фиксированы.

## Запросы 
1. Определить какие части принадлежат к  Wings.

`MATCH (:Planes{name:Wings})-[PartOf] -> (e:Planes) RETURN e.name`

2. Определить все части двигателя(до 2ух уровней).

`MATCH (:Planes {name:'Engine'})-[PartOF*1..2]->(e.Planes) RETURN e.name`

# Модель SQL

![](https://github.com/moevm/nosql2h19-aircraft/blob/master/sql%20model.png)

## Оценка удельного объема информации, хранимой в модели.

"Чистый" объём: Средний размер записи для каждой таблицы (в байтах):

"plane_id" 2 byte
"id" - int 2 byte
"height" - int 2 byte
"length" - int 2 byte
"weight" - int 2 byte
"Date_of_lasT_check" - date 8 byte
"lifespan" - int 2 byte

Total1 = (2*6+8) * 9 = 180N

Фактический объем(+три самолета):

Total2 (2*6+8) * 9  = 180*3N = 540N

T2 / T1 = 540 / 180 = 3; T2 - T1 = 360

## Направление роста модели при увеличении количества объектов каждой сущности.

Количество объема не будет расти, так как все данные фиксированы.

## Запросы
`SELECT id1, id2 FROM Part1 LEFT JOIN Part2 ON Part1.id1 = Part2.id2`

`SELECT `

## Выводы

* Запросы на SQL-языке являются более громоздкими, чем на языке Cypher.
* В реализации реляционной модели данных пришлось бы создать слишком большое количество таблиц для свзязи все информации.



