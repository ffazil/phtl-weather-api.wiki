

We will be using two separate APIs, first current weather data gives current temperature and type of weather. The second forecast API will give max and min temperature for the day. 

## Forecast:
Forecast needs to be fetched once a day, ideally before 6am. 

Link:
http://api.openweathermap.org/data/2.5/forecast/daily?lat=33&lon=-96&cnt=2&units=imperial&appid=659c58547457aff55894e298a3f85ac3 

The parameters in the link are
lat: latitude 2digits
lon: longitude 2digits
cnt: number of days (2 in our case as we have to decide between 0th or 1st index)
units: imperial (get data in F)
appid: PHTL subscription app id (to be kept confidential)


Results:
```{"city":{"id":4680036,"name":"Center Point","coord":{"lon":-96.0611,"lat":33.0923},"country":"US","population":0},"cod":"200","message":10.3994411,"cnt":2,
"list":
[{"dt":1547229600,"temp":{"day":50.95,"min":47.08,"max":52.65,"night":47.08,"eve":50.59,"morn":50.95},"pressure":1014.54,"humidity":67,"weather":[{"id":501,"main":"Rain","description":"moderate rain","icon":"10d"}],"speed":15.01,"deg":144,"clouds":80,"rain":6.7},
{"dt":1547316000,"temp":{"day":48.18,"min":38.34,"max":54.21,"night":38.34,"eve":46.35,"morn":54.21},"pressure":1009.69,"humidity":87,"weather":[{"id":500,"main":"Rain","description":"light rain","icon":"10d"}],"speed":22.66,"deg":273,"clouds":24,"rain":1.11}]}```

The result gives min and max temp for 2 days (today and tomorrow). The dt filed gives the time in epoch seconds at 12pm (noon) for these 2 days. First a decision has to be made to select between 2 days based on the time at the location. Openweathermap gives yesterday noon time here till today noon is passed
Once day is decided, min and max temperatures are extracted. 

