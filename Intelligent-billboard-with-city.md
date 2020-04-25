**Request**
```
https://beezybackendtestapi20200425164353.azurewebsites.net/api/managers/billboards/intelligent?timePeriod=1&bigRooms=1&smallRooms=1&city=barcelona&api-version=1.0
```
**cURL Request**
```
curl -X GET "https://beezybackendtestapi20200425164353.azurewebsites.net/api/managers/billboards/intelligent?timePeriod=1&bigRooms=1&smallRooms=1&city=barcelona&api-version=1.0" -H "accept: text/plain"
```
**Response**
```
[
  {
    "bigScreenMovies": [
      {
        "screen": 1,
        "movie": {
          "title": "??? Fate/stay night [Heaven's Feel] II. lost butterfly",
          "overview": "",
          "genres": [
            "Action",
            "Adventure"
          ],
          "language": "ja",
          "releaseDate": "2019-01-12T00:00:00",
          "webSite": "",
          "keywords": []
        }
      }
    ],
    "smallScreenMovies": [
      {
        "screen": 1,
        "movie": {
          "title": "Avengers: Endgame",
          "overview": "",
          "genres": [
            "Action",
            "Adventure"
          ],
          "language": "en",
          "releaseDate": "2019-04-26T00:00:00",
          "webSite": "",
          "keywords": []
        }
      }
    ],
    "startDate": "2020-04-25T00:00:00Z"
  }
]
```