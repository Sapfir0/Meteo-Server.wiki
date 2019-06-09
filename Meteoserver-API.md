# Meteostation API

## `/meteostationData` POST 


### Параметры запроса


Учтем в дальнейшем сокращение:
`openweathermap.org/api = owm`

| Название параметра    | Тип данных    | Обязательный | Комментарий
| --------------------- |:-------------:| ---:|:--------------- 
| temperatureInHome     | double        | YES | Температура с dht11
| humidityInHome        | double        | YES | Влажность с dht11
| temperature           | double        | YES | Температура с owm
| humidity              | double        | YES | Влажность c owm
| pressure              | double        | YES | Давление c owm
| rusWeatherDescription | string        | NO  | Описание погоды(необходим urlencoded)
| engWeatherDescription | string        | NO  | Аналогично, но без urlencoded
| sansity               | double        | YES | Освещенность, пока берется странно, покупаю модуль освещенности
| sansityQuality        | integer       | NO  | Качество освещнности
| weatherId             | integer       | YES | 
| windSpeed             | integer       | YES | вжжж
| windDeg               | integer       | YES | вжжж
| icon                  | string        | YES | С помощью этого параметра ставим картинку погоды


Кидается POST запросом в строке урла(омагад) на указанный роут.
    

### Пример параметров запроса


    temperatureInHome=29.30&humidityInHome=39.00&temperature=21.47&humidity=49.00&pressure=766.92&weatherDescription=clear+sky

#### При успешном запросе, вернется "успешно".

#### Примечание
Хотелось бы подчеркнуть, что при добавлении записи, удаляются записи старее, чем N часов(в данный момент 12).

## `/meteostationData` GET

Вернет __последнюю__ запись, сделанную метеостанцией, объектом.


# Graphics API

## `/chartsValues` GET

Вернутся значения для построения графиков. На данный момент это значения дат, и значения, полученные с DHT11.