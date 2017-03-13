# Термины и определения

**Контекстно-свободные грамматики** - частный случай формальной грамматики (тип 2 по иерархии Хомского), где в каждом правиле слева стоит одиночный нетерминал, а справа - цепочка, содержащая как терминалы, так и нетерминалы.

**Нетермиал** - объект, обозначающий какую-либо сущность языка (например: формула, арифметическое выражение, команда) и не имеющий конкретного символьного значения.

**Терминал** - объект, присутствующий в словах языка и имеющий конкретное, неизменяемое значение (например: буква, цифры, лемма).

**S** - начальный символ грамматики.


# Пример КС-грамматики для распознавания адресов

**[abcd]** - между такими скобками идёт опциональная последовательность, т.е. последовательность abcd необязательно должна матчиться

**(a|b|abcd)** - группа из терминалов и/или нетерминалов, т.е.матчится либо a, либо b, либо abcd

**|** - альтернатива ("ИЛИ")

**/[0-9]+/** - regexp, распознаёт числа любой длины

Всё, заканчивающееся на Name/Type/Suffix/Special, является **терминальными типами**, остальные сущности - **нетерминалы**.

```
S -> (Address|AddressSpecial)
Address -> (Region [District] [Geoobject] [City] [District] [Geoobject] [Street [House]] |
            City [District] [Geoobject] [Street [House]] |
            Street [House])
AddressSpecial -> (House [в|на|по] Street [в] [City] |
                   Street House [District] City |
                   Street [в] [District] City |
                   HistoricalDistrict [City] |
                   [City] HistoricalDistrict |
                   Geoobject)
Region -> (RegionName [RegionName] RegionType |
          [RegionType] RegionName [RegionName])
RegionType -> (область|край|республика|автономный округ|АО...)
City -> [CityType [CityType]] CityName [CityName]
CityType -> (город|деревня|село|городское поселение|посёлок...)
District -> (DistrictName DistrictType |
             DistrictType DistrictName)
HistoricalDistrict -> [исторический район] HistoricalDistrictName
DistrictType -> (федеральный округ|район|микрорайон...)
Street -> ([StreetSuffix] StreetName [StreetName] [StreetType] [StreetSuffix] |
          [StreetSuffix] [StreetType] StreetName [StreetName] [StreetSuffix])
StreetSuffix -> (ПС|ВО|П.С.|В.О. |
                 Петроградская сторона |
                 Петроградка|Васька... |
                 П|B) [StreetSuffixAddition]
StreetSuffixAddition -> (С|О)
StreetType -> (улица|проспект|шоссе|аллея|дорога|бульвар|площадь|набережная...)
House -> (HouseNumber [Litera] [Corp [Building]]|HouseNumberSpecial)
HouseNumber -> ([д|дом] [№] Number |
                NumberSpecial (д|дом))
HouseNumberSpecial -> /^[1-9][0-9]*((/|дробь)[1-9][0-9]*)?([а-яА-Я]+)?([к|K][1-9][0-9]*)?[с|С][1-9][0-9]*$/
Building -> (строение|стр|ст|с) Number
Corp -> (корп|корпус|к) Number
Litera -> (литера|литер|лит|л) /^[а-яА-Я]+$/ 
Geoobject -> (GeoobjectType GeoobjectName [House] |
              GeoobjectName GeoobjectType [House])
GeoobjectType -> (парк|сад|станция|урочище|вокзал|пристань...)
Number -> /^[1-9][0-9]*(-([1-9][0-9]*)?$/
NumberSpecial -> /^[1-9][0-9]*(-й)$/
```

Для типов каждой составляющей адреса следует предусмотреть изменяющиеся окончания (улица - (на|по) улице, проспект - на проспекте - по проспекту и т. д.)
Предлоги в-на-по являются необязательными в грамматике, т.к. могут оказаться стоп-словами