# Get features by AppId

Each App consists of some features which are added by and by. To get all
existing features of an app, there is an Endpoint fetaures/{apiId}.

## Request Body:

``` http
GET /api/features/appid_appName HTTP/1.1
Host: localhost:8080
```

## Request response body:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 983

[{"featId":"5ecbddbb4c8360748494073c","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"id":"otherFeature_scenario1","name":"scenario1","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"},{"id":"otherFeature_scenario2","name":"scenario2","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"}],"id":"5ecbddbb4c8360748494073c"},{"featId":"5ecbe191c9919b77e1046473","title":"firstFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"id":"firstFeature_scenario1","name":"scenario1","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"},{"id":"firstFeature_scenario2","name":"scenario2","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"}],"id":"5ecbe191c9919b77e1046473"}]
```

# Get features information and scenarios by its ID

## Request Response fields

| Path                      | Type     | Description                                               |
| ------------------------- | -------- | --------------------------------------------------------- |
| `title`                   | `String` | Feature name                                              |
| `description`             | `String` | Feature description                                       |
| `appId`                   | `String` | id used as reference to get association to app            |
| `appName`                 | `String` | name of related App                                       |
| `scenarios[].name`        | `String` | includes all added and related scenarios for that feature |
| `scenarios[].description` | `String` | includes all added and related scenarios for that feature |

## Request

``` http
GET /api/feature/5ecbe192c9919b77e1046474 HTTP/1.1
Host: localhost:8080
```

## Request response

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 490

{"featId":"5ecbe192c9919b77e1046474","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"id":"otherFeature_scenario1","name":"scenario1","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"},{"id":"otherFeature_scenario2","name":"scenario2","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"}],"id":"5ecbe192c9919b77e1046474"}
```
