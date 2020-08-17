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

| Path          | Type      | Description                                             |
| ------------- | --------- | ------------------------------------------------------- |
| `id`          | `String`  | unique id of each scenario                              |
| `userStoryId` | `String`  | id of parent User Story                                 |
| `featureId`   | `String`  | id of parent Feature                                    |
| `appId`       | `String`  | id of parent App                                        |
| `title`       | `String`  | Scenario name                                           |
| `description` | `String`  | scenario description                                    |
| `role`        | `String`  | role for test execution                                 |
| `modules.[]`  | `Array`   | list of all scenario module, like actions or UIElemetns |
| `deployed`    | `Boolean` | shows, if webapp already is deployed                    |
| `tags`        | `Array`   | tags for search                                         |

### Example http-Request:

``` http
GET /api/scenarios/ThisIsATestScenario_ID_1 HTTP/1.1
Host: localhost:8080
```

#### Response

    {"id":"ThisIsATestScenario_ID_1","userStoryId":"ThisIsTestScenariosUS_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"ThisIsATestScenario","role":"User","tags":["wak","login"],"description":"this is a test Scenario within test get by id","modules":[],"deployed":false}

## Save Scenario

sends scenario to the following Endpoint to save in Database:

### Endpoint Path Parameter

| Parameter    | Description                                        |
| ------------ | -------------------------------------------------- |
| `scenarioId` | this API returns the Feature matching the given Id |

/api/scenarios/{scenarioId}

### Example http-Request and response:

``` http
POST /api/scenarios HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 329
Host: localhost:8080

{"id":"ThisIsATestScenario_ID_2","userStoryId":"ThisIsTestScenariosUS_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"ThisIsATestScenario_No2","role":"User","tags":["wak","login"],"description":"this is a test Scenario within test Save Scenario","modules":[],"deployed":false}
```

    {"id":"ThisIsATestScenario_ID_2","userStoryId":"ThisIsTestScenariosUS_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"ThisIsATestScenario_No2","role":"User","tags":["wak","login"],"description":"this is a test Scenario within test Save Scenario","modules":[],"deployed":false}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 329

{"id":"ThisIsATestScenario_ID_2","userStoryId":"ThisIsTestScenariosUS_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"ThisIsATestScenario_No2","role":"User","tags":["wak","login"],"description":"this is a test Scenario within test Save Scenario","modules":[],"deployed":false}
```

## Get Scenarios by UserStoryId

### Endpoint Path Parameter

| Parameter | Description             |
| --------- | ----------------------- |
| `id`      | Id of Parent User Story |

### Example http-Request:

``` http
GET /api/scenarios/userstory?id=ThisIsTestScenariosUS_ID_1 HTTP/1.1
Host: localhost:8080
```

### Example http-Request response body

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 323

[{"id":"ThisIsATestScenario_ID_1","userStoryId":"ThisIsTestScenariosUS_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"ThisIsATestScenario","role":"User","tags":["wak","login"],"description":"this is a test Scenario within test get by id","modules":[],"deployed":false}]
```

\==User Stories

## Get by feature

Each Feature consists of some User Stories which are added by and by. To
get all existing User Stories of the Feature, there is an Endpoint
/api/userstories/{featId}.

## Get User Story by FeatureID

### Endpoint Path Parameter

| Parameter | Description                                             |
| --------- | ------------------------------------------------------- |
| `id`      | this API returns the user stories matching the given Id |

### Example http-Request:

``` http
GET /api/userstories/feature?id=ThisIsATestScenariosFeatId_ID_1 HTTP/1.1
Host: localhost:8080
```

### Example http-Request response body

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 301

[{"id":"ThisIsTestScenariosUS_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","title":"Test User Story","role":"User","action":"wants to do somethinng","reason":"to get this result","scenarioRefList":["ThisIsATestScenario_ID_2","ThisIsATestScenario_ID_1"]}]
```

## Save User Story

### Example http-Request and response:

``` http
POST /api/userstories HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 299
Host: localhost:8080

{"id":"ThisIsTestScenariosUS_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","title":"Test User Story","role":"User","action":"wants to do somethinng","reason":"to get this result","scenarioRefList":["ThisIsATestScenario_ID_2","ThisIsATestScenario_ID_1"]}
```

    {"id":"ThisIsTestScenariosUS_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","title":"Test User Story","role":"User","action":"wants to do somethinng","reason":"to get this result","scenarioRefList":["ThisIsATestScenario_ID_2","ThisIsATestScenario_ID_1"]}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 299

{"id":"ThisIsTestScenariosUS_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","featureId":"ThisIsATestScenariosFeatId_ID_1","title":"Test User Story","role":"User","action":"wants to do somethinng","reason":"to get this result","scenarioRefList":["ThisIsATestScenario_ID_2","ThisIsATestScenario_ID_1"]}
```

## NOTE: App needs to be updated with the new UserStory id:

    WILL BE THERE SOON

# Features

## Get features by AppId

Each App consists of some features which are added by and by. To get all
existing features of an app, there is an Endpoint /api/features/{appId}.

### Endpoint Path Parameter

| Parameter | Description                                    |
| --------- | ---------------------------------------------- |
| `id`      | Id of Parent App to get all embedded Documents |

### Request:

``` http
GET /api/features/app?id=ThisIsATestScenarioAppId_ID_1 HTTP/1.1
Host: localhost:8080
```

### Request response body:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 309

[{"id":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosUS_ID_1"]},{"id":"ThisIsATestScenariosFeatId_ID_2","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosFeat2_US_ID_1"]}]
```

## save Feature

Is done with an App update Endpoint as the following: WILL BE THERE SOON

# App

## get all apps

### Request:

``` http
GET /api/apps HTTP/1.1
Host: localhost:8080
```

### Request response body:

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 383

[{"id":"ThisIsATestScenarioAppId_ID_1","title":"Test App","featureList":[{"id":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosUS_ID_1"]},{"id":"ThisIsATestScenariosFeatId_ID_2","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosFeat2_US_ID_1"]}]}]
```

## save app

``` http
POST /api/apps HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 224
Host: localhost:8080

{"id":"ThisIsATestScenarioAppId_ID_1","title":"Test App","featureList":[{"id":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosUS_ID_1"]}]}
```

    {"id":"ThisIsATestScenarioAppId_ID_1","title":"Test App","featureList":[{"id":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosUS_ID_1"]}]}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 224

{"id":"ThisIsATestScenarioAppId_ID_1","title":"Test App","featureList":[{"id":"ThisIsATestScenariosFeatId_ID_1","appId":"ThisIsATestScenarioAppId_ID_1","title":"Feature 1","userStoryRefList":["ThisIsTestScenariosUS_ID_1"]}]}
```

## update app

The app can be updated with the save endpoint. an Endpoint for dedicated
update will be there soon
