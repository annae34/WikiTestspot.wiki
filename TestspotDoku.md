# Scenarios

## Get Scenario by Id

Each Scenario belongs to a Feature and has its own Scneario ID. The
Endpont scenarios/{scnearioId} returns a single Scenario by ID

### Endpoint Path Parameter

| Parameter    | Description                                        |
| ------------ | -------------------------------------------------- |
| `scenarioId` | this API returns the Feature matching the given Id |

/api/scenarios/{scenarioId}

### Endpoint Response Fields

| Path             | Type     | Description                |
| ---------------- | -------- | -------------------------- |
| `scenarioId`     | `String` | unique id of each scenario |
| `featureId`      | `Null`   | id of parent Feature       |
| `title`          | `Null`   | Scenario name              |
| `description`    | `String` | scenario description       |
| `elementList.[]` | `Array`  | list of saved selection    |

### Example http-Request:

``` http
GET /api/scenarios/otherFeature_testS HTTP/1.1
Host: localhost:8080
```

#### Response

    {"scenarioId":"otherFeature_testS","featureId":null,"title":null,"description":"this is a test Sceario","elementList":[]}

## Save Scenario

sens scenario to the following Endpoint to save in Database: ====
Endpoint Path Parameter ./api/scenarios/{scenarioId}

| Parameter    | Description                                        |
| ------------ | -------------------------------------------------- |
| `scenarioId` | this API returns the Feature matching the given Id |

### Example http-Request and response:

``` http
POST /api/scenarios HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 153
Host: localhost:8080

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee37c29dd65c266eec5f405","title":"testS","description":"this is a test Sceario","elementList":null}
```

    {"scenarioId":"otherFeature_testSAgain","featureId":"5ee37c29dd65c266eec5f405","title":"testS","description":"this is a test Sceario","elementList":null}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 153

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee37c29dd65c266eec5f405","title":"testS","description":"this is a test Sceario","elementList":null}
```

### Example

# Features

## Get features by AppId

Each App consists of some features which are added by and by. To get all
existing features of an app, there is an Endpoint fetaures/{apiId}.

### Request Body:

``` http
GET /api/features/appid_appName HTTP/1.1
Host: localhost:8080
```

### Request response body:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 987

[{"featId":"5ee37bb010dbce627df2dff9","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"scenarioId":"otherFeature_scenario1","featureId":null,"title":"scenario1","description":null,"elementList":null},{"scenarioId":"otherFeature_scenario2","featureId":null,"title":"scenario2","description":null,"elementList":null},{"scenarioId":"demoScenario_id","featureId":null,"title":"demo scneario","description":null,"elementList":null}],"id":"5ee37bb010dbce627df2dff9"},{"featId":"5ee37c28dd65c266eec5f404","title":"firstFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"scenarioId":"firstFeature_scenario1","featureId":null,"title":"scenario1","description":null,"elementList":null},{"scenarioId":"firstFeature_scenario2","featureId":null,"title":"scenario2","description":null,"elementList":null}],"id":"5ee37c28dd65c266eec5f404"}]
```

## Get features information and scenarios by its ID

### Request Response fields

| Path                      | Type     | Description                                               |
| ------------------------- | -------- | --------------------------------------------------------- |
| `title`                   | `String` | Feature name                                              |
| `description`             | `String` | Feature description                                       |
| `appId`                   | `String` | id used as reference to get association to app            |
| `appName`                 | `String` | name of related App                                       |
| `scenarios[].scenarioId`  | `String` | id of scenario                                            |
| `scenarios[].featureId`   | `Null`   | id of scenario parent feature                             |
| `scenarios[].title`       | `String` | includes all added and related scenarios for that feature |
| `scenarios[].description` | `String` | includes all added and related scenarios for that feature |
| `scenarios[].elementList` | `Null`   | list of saved selection                                   |

### Request

``` http
GET /api/feature/5ee37c29dd65c266eec5f405 HTTP/1.1
Host: localhost:8080
```

### Request response

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 548

{"featId":"5ee37c29dd65c266eec5f405","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","scenarios":[{"scenarioId":"otherFeature_scenario1","featureId":null,"title":"scenario1","description":null,"elementList":null},{"scenarioId":"otherFeature_scenario2","featureId":null,"title":"scenario2","description":null,"elementList":null},{"scenarioId":"demoScenario_id","featureId":null,"title":"demo scneario","description":null,"elementList":null}],"id":"5ee37c29dd65c266eec5f405"}
```
