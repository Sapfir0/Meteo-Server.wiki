
## Параметры запроса

На 07.06.19 запись в бд происходит по таким параметрам:


    {
        temperatureInHome
        humidityInHome
        temperature
        humidity
        pressure
        weatherDescription
    }

Кидается POST запросом в строке урла(омагад) на роут:

    /arduinoData

## Пример параметров запроса


    temperatureInHome=29.30&humidityInHome=39.00&temperature=21.47&humidity=49.00&pressure=766.92&weatherDescription=clear+sky



Т.е. в итоге получается подобный запрос:

    https://meteo-server.herokuapp.com/arduinoData?temperatureInHome=29.4&humidityInHome=40&temperature=40&humidity=55&pressure=780&weatherDescription=clear+sky