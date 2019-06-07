
## Параметры запроса

Запись в бд происходит по таким параметрам:

    {
        temperatureInHome: double
        humidityInHome: double
        temperature: double
        humidity: double
        pressure: double
        rusWeatherDescription: string
        engWeatherDescription: string
        sansity: double
        sansityQuality: double
        weatherId: integer 
        windSpeed: integer 
        windDeg: integer 
        icon: string
    }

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


Кидается POST запросом в строке урла(омагад) на роут:

    /arduinoData

## Пример параметров запроса


    temperatureInHome=29.30&humidityInHome=39.00&temperature=21.47&humidity=49.00&pressure=766.92&weatherDescription=clear+sky



Т.е. в итоге получается подобный запрос:

    https://meteo-server.herokuapp.com/arduinoData?temperatureInHome=29.4&humidityInHome=40&temperature=40&humidity=55&pressure=780&weatherDescription=clear+sky