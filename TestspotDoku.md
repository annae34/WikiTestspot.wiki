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
| `featureId`      | `String` | id of parent Feature       |
| `title`          | `String` | Scenario name              |
| `description`    | `String` | scenario description       |
| `elementList.[]` | `Array`  | list of saved selection    |

### Example http-Request:

``` http
GET /api/scenarios/9a21b5c4-7a08-4518-b254-b8bd470a3e41 HTTP/1.1
Host: localhost:8080
```

#### Response

    {"scenarioId":"9a21b5c4-7a08-4518-b254-b8bd470a3e41","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]}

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
Content-Length: 152
Host: localhost:8080

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]}
```

    {"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 152

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]}
```

### Example

## Get Scenarios by featureId

### Endpoint Path Parameter

| Parameter | Description                                    |
| --------- | ---------------------------------------------- |
| `featId`  | returns all scenarios matching this feature ID |

/api/features/{featId}/scenarios

### Example http-Request:

``` http
GET /api/features/5ee382427abb510ed52189c7/scenarios HTTP/1.1
Host: localhost:8080
```

### Example http-Request response body

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 1150

[{"scenarioId":"db57d8fd-2747-41c6-8dcb-3ad14a303bae","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]},{"scenarioId":"dc8a4b44-71b9-4be4-85fa-f0d3ec134632","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]},{"scenarioId":"0bc6b2f5-3c80-45c5-a893-0f7f9a32fea6","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]},{"scenarioId":"8aa3194c-8b04-40b5-b33e-4b856a5f11da","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]},{"scenarioId":"0a5b84c4-4773-42d4-84f0-c2d3158f1dca","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]},{"scenarioId":"931982c4-0e7a-4aff-a3df-0425df545b5f","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]},{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[]}]
```

# Features

## Get features by AppId

Each App consists of some features which are added by and by. To get all
existing features of an app, there is an Endpoint fetaures/{apiId}.

### Request:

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
Content-Length: 586

[{"featId":"5ee382427abb510ed52189c7","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7"},{"featId":"5ee382427abb510ed52189c7xxx","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7xxx"},{"featId":"5ef31b13e5c3502456fc83f9","title":"firstFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ef31b13e5c3502456fc83f9"}]
```

## Get features information its ID

### Request Response fields

| Path          | Type     | Description                                    |
| ------------- | -------- | ---------------------------------------------- |
| `title`       | `String` | Feature name                                   |
| `description` | `String` | Feature description                            |
| `appId`       | `String` | id used as reference to get association to app |
| `appName`     | `String` | name of related App                            |

### Request

``` http
GET /api/feature/5ee382427abb510ed52189c7xxx HTTP/1.1
Host: localhost:8080
```

### Request response

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 198

{"featId":"5ee382427abb510ed52189c7xxx","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7xxx"}
```
