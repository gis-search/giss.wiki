# Термины и определения

**Контекстно-свободные грамматики** - частный случай формальной грамматики (тип 2 по иерархии Хомского), где в каждом правиле слева стоит одиночный нетерминал, а справа - цепочка, содержащая как терминалы, так и нетерминалы.

**Нетермиал** - объект, обозначающий какую-либо сущность языка (например: формула, арифметическое выражение, команда) и не имеющий конкретного символьного значения.

**Терминал** - объект, присутствующий в словах языка и имеющий конкретное, неизменяемое значение (например: буква, цифры, лемма).

**S** - начальный символ грамматики.


# Пример КС-грамматики для распознавания адресов

**[]** - между такими скобками идёт опциональная последовательность
**()** - группа терминаловнетерминалов
**|** - альтернатива ("ИЛИ")

```
S -> (Address|AddressSpecial)
Address -> (Region [District] [Geoobject] [City] [District] [Geoobject] [Street [House]] |
            City [District] [Geoobject] [Street [House]] |
            Street [House])
AddressSpecial -> (House (в|на|по) Street [в] [City] |
                   Street в City |
                   Geoobject)
Region -> (RegionName RegionType|RegionType RegionName)
RegionType -> (область|край|республика|автономный округ|АО...)
City -> [CityType] CityName
CityType -> (город|деревня|село|посёлок...)
District -> (DistrictName DistrictType|DistrictType DistrictName)
DistrictType -> (район|микрорайон...)
Street -> (StreetName StreetType|StreetType StreetName)
StreetType -> (улица|проспект|шоссе|аллея|дорога|бульвар|площадь|набережная...)
House -> (HouseNumber [Building] [Corp] [Litera]|HouseNumberSpecial)
HouseNumber -> [д|дом] [№] /^[1-9][0-9]*-?([1-9][0-9]*)?$/
HouseNumberSpecial -> /^[1-9][0-9]*/?([1-9][0-9]*)?([к|K][1-9][0-9]*|[а-яА-Я]+)$/
Building -> (строение|стр|ст|с) Number
Corp -> (корп|корпус|к) Number
Litera -> (литера|л) /^[а-яА-Я]+$/ 
Geoobject -> (станция|урочище|вокзал...)
Number -> /^[1-9][0-9]*+$/
```