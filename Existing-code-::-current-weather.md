The current weather data needs to be fetched once in 2hours for each location in db. 

### Link:

http://api.openweathermap.org/data/2.5/weather?lat=33&lon=-96&appid=659c58547457aff55894e298a3f85ac3   

The parameters in the link are
lat: latitude 2digits
lon: longitude 2digits
appid: PHTL subscription app id (to be kept confidential)

### Results:

```
{"coord":{"lon":-96,"lat":33},"weather":[{"id":804,"main":"Clouds","description":"overcast clouds","icon":"04d"}],"base":"stations","main":{"temp":51.69,"pressure":1017,"humidity":58,"temp_min":48.92,"temp_max":55.04},"visibility":16093,"wind":{"speed":11.41,"deg":140},"clouds":{"all":90},"dt":1547235300,"sys":{"type":1,"id":4287,"message":0.0035,"country":"US","sunrise":1547213251,"sunset":1547249829},"id":4680036,"name":"Center Point","cod":200}
```

The temp field gives the current temperature (note that temp_min and temp_max are variations for current temp (not day’s temperature range)
The id in weather field gives the type of weather (clody, rainy etc). Our interest is only 5 types of weather. We convert many IDs into our 5 types. Details of this code are at https://openweathermap.org/forecast16 . 

