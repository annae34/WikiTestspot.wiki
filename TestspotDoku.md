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
Content-Length: 452

[{"featId":"5ecb8da9fc8ea678ebbeae3e","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"id":null,"name":"scenario1","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"},{"id":null,"name":"scenario2","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"}],"id":"5ecb8da9fc8ea678ebbeae3e"}]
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
GET /api/feature/5ecb8e0530741310ba5f61b9 HTTP/1.1
Host: localhost:8080
```

## Request response

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 450

{"featId":"5ecb8e0530741310ba5f61b9","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"id":null,"name":"scenario1","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"},{"id":null,"name":"scenario2","description":"scenario1 for userstory: User A wants to do this, becoause of some reasons"}],"id":"5ecb8e0530741310ba5f61b9"}
```
