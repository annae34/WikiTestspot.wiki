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

| Path             | Type      | Description                          |
| ---------------- | --------- | ------------------------------------ |
| `scenarioId`     | `String`  | unique id of each scenario           |
| `featureId`      | `String`  | id of parent Feature                 |
| `title`          | `String`  | Scenario name                        |
| `description`    | `String`  | scenario description                 |
| `elementList.[]` | `Array`   | list of saved selection              |
| `deployed`       | `Boolean` | shows, if webapp already is deployed |
| `tags`           | `Array`   | tags for search                      |

### Example http-Request:

``` http
GET /api/scenarios/83ff2b9f-70a9-4312-97b8-05ddc1b054b4 HTTP/1.1
Host: localhost:8080
```

#### Response

    {"scenarioId":"83ff2b9f-70a9-4312-97b8-05ddc1b054b4","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false,"tags":["wak","login"]}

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
Content-Length: 181
Host: localhost:8080

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false,"tags":null}
```

    {"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false,"tags":null}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 181

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false,"tags":null}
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

```` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 2498

[{"scenarioId":"2b331a82-780d-463d-b2b5-898851136595","featureId":"5ee382427abb510ed52189c7","title":"ewr","description":"sdfsdf","elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"e6eeb7a9-838a-4678-8026-0cead21fba6b","name":"iu","inputType":"input","elementID":"input_iu","testText":"cy.get('input[name=\"iu\"]').as('iu').should('be.visible')"}],"deployed":null,"tags":null},{"scenarioId":"92e59ee9-005e-4bd2-bc8b-2302a9ffd141","featureId":"5ee382427abb510ed52189c7","title":null,"description":null,"elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"46702dcf-1c54-4be8-909c-c49f0f2b4f09","name":"fgd","inputType":"input","elementID":"input_fgd","testText":"cy.get('[data-cy=input_fgd]').as('fgd').should('be.visible')"}],"deployed":null,"tags":null},{"scenarioId":"f92ec406-8bb8-497e-9d5d-9cfece55c3e0","featureId":"5ee382427abb510ed52189c7","title":"fddfsdsdfsd","description":"sdfsdf","elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"19d8db61-9c30-42bb-9c91-0cb41c0ff505","name":"dgdfg","inputType":"input","elementID":"input_dgdfg","testText":"cy.get('input[name=\"dgdfg\"]').as('dgdfg').should('be.visible')"}],"deployed":null,"tags":null},{"scenarioId":"6983e323-379a-4c72-98c2-a684ef106f86","featureId":"5ee382427abb510ed52189c7","title":"fewefsdfsdf","description":"sdf","elementList":[{"isScope":true,"type":"scope","id":"c64a099d-9060-496c-ae3e-a6bf363fa16e","title":"describe view","name":"ssss","shortDescription":"ssss","longDescription":"sssssssss","testStartLine":"<!-- fiddle ssss / ssss -->","visitUrl":"https://www.weareknitters.de/customer/account/login","testVisitUrl":"cy.visit('https://www.weareknitters.de/customer/account/login')","testText":"<!-- fiddle ssss / ssss -->\nsssssssss\n```js\ncy.visit('https://www.weareknitters.de/customer/account/login')"},{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"fe97de9c-0d84-49de-be53-9304dd214586","name":"login[username]","inputType":"input","elementID":"input_username","testText":"cy.get('input[name=\"login[username]\"]').as('login[username]').should('be.visible')"},{"isConcat":true,"type":"concat","title":"End of Scope","testText":"```\n <!-- fiddle.end -->"}],"deployed":null,"tags":null},{"scenarioId":"c98c32ff-0c22-47c5-bb30-182787bdfee6","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false,"tags":["wak","login"]}]
````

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

[{"featId":"5ee382427abb510ed52189c7","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7"},{"featId":"5ee382427abb510ed52189c7xxx","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7xxx"},{"featId":"5f06f0372dc108721e5f779f","title":"firstFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5f06f0372dc108721e5f779f"}]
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
