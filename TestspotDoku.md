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

### Example http-Request:

``` http
GET /api/scenarios/d4c6ac53-1074-4d3d-a243-a5a15b10b17e HTTP/1.1
Host: localhost:8080
```

#### Response

    {"scenarioId":"d4c6ac53-1074-4d3d-a243-a5a15b10b17e","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false}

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
Content-Length: 169
Host: localhost:8080

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false}
```

    {"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false}

``` http
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json;charset=UTF-8
Content-Length: 169

{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false}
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
Content-Length: 5371

[{"scenarioId":"8aa3194c-8b04-40b5-b33e-4b856a5f11da","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[{"isScope":true,"type":"scope","id":"1958651a-ee41-4ac6-b00f-326984506bb5","title":"describe view","testStartLine":"<!-- fiddle undefined / undefined -->","visitUrl":"dddd","testVisitUrl":"cy.visit('dddd')","testText":"<!-- fiddle undefined / undefined -->\nundefined\n```js\ncy.visit('dddd')"},{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"7db6763a-95a0-45e5-a865-efec35ee48e1","name":"xxs","inputType":"input","elementID":"input_xxs","testText":"cy.get('[data-cy=input_xxs]').as('xxs').should('be.visible')"}],"deployed":null},{"scenarioId":"16c91a3a-456f-48c6-a66e-4f49dd2847e9","featureId":"5ee382427abb510ed52189c7","title":"new name","description":"new desc","elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"2b206aa0-9038-41e0-a485-13135a14d4e1","name":"username","inputType":"input","elementID":"input_username","testText":"cy.get('[data-cy=input_username]').as('username').should('be.visible')"},{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"5c119a03-d304-4e28-90cb-6f3be1595c24","name":"password","inputType":"button","elementID":"button_username","testText":"cy.get('[data-cy=button_password]').as('password').should('be.visible')"}],"deployed":null},{"scenarioId":"308763a0-8488-4f0b-a8b4-b1783fdcde27","featureId":"5ee382427abb510ed52189c7","title":"ss","description":"username","elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"524fb422-1360-4376-a700-d7cc97421881","name":"dddd","inputType":"input","elementID":"input_dddd","testText":"cy.get('[data-cy=input_dddd]').as('dddd').should('be.visible')"}],"deployed":null},{"scenarioId":"a1efd1b3-da77-408e-9c3c-4c69d52ddece","featureId":"5ee382427abb510ed52189c7","title":"wak","description":null,"elementList":[{"isScope":true,"type":"scope","id":"fbfa9b62-bea1-4270-814c-3c9bf5d7f740","title":"describe view","name":"describe view","shortDescription":"describe view","longDescription":"waht i want to see","testStartLine":"<!-- fiddle describe view / describe view -->","visitUrl":"https://www.weareknitters.de/customer/account/login","testVisitUrl":"cy.visit('https://www.weareknitters.de/customer/account/login')","testText":"<!-- fiddle describe view / describe view -->\nwaht i want to see\n```js\ncy.visit('https://www.weareknitters.de/customer/account/login')"},{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"838fcd06-e328-4496-93b7-4293f2d9c71b","name":"login[username]","inputType":"input","elementID":"input_login[username]","testText":"cy.get('input[name='login[username]']).as('login[username]').should('be.visible')"},{"isConcat":true,"type":"concat","title":"End of Scope","testText":"```\n <!-- fiddle.end -->"}],"deployed":null},{"scenarioId":"e6ccddd0-3e34-4f69-8b2a-04f6a9a8c64e","featureId":"5ee382427abb510ed52189c7","title":"testWak","description":"testWAK Login","elementList":[{"isScope":true,"type":"scope","id":"368c92d2-fff7-4875-8be0-ce8ce7ffade7","title":"describe view","name":"viewLogin","shortDescription":"short des","longDescription":"test view login","testStartLine":"<!-- fiddle short des / viewLogin -->","visitUrl":"https://www.weareknitters.de/customer/account/login","testVisitUrl":"cy.visit('https://www.weareknitters.de/customer/account/login')","testText":"<!-- fiddle short des / viewLogin -->\ntest view login\n```js\ncy.visit('https://www.weareknitters.de/customer/account/login')"},{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"4f3523c8-7da6-41ee-8928-6d89c68f1aae","name":"login[username]","inputType":"input","elementID":"input_login[username]","testText":"cy.get('input[name=\"login[username]\"]).as('login[username]').should('be.visible')"},{"isConcat":true,"type":"concat","title":"End of Scope","testText":"```\n <!-- fiddle.end -->"}],"deployed":null},{"scenarioId":"79cb857b-5df8-40d8-9285-cc9c168efa87","featureId":"5ee382427abb510ed52189c7","title":"newScenario","description":"new scenario","elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"14e0b04e-7ffb-4502-9b31-0cff68aa2a33","name":"username","inputType":"input","elementID":"input_username","testText":"cy.get('input[name='username']').as('username').should('be.visible')"}],"deployed":null},{"scenarioId":"f5227d59-b98b-4323-8267-ad92439ecf01","featureId":"5ee382427abb510ed52189c7","title":"wewdweewr","description":"dfdf","elementList":[{"title":"Enter Name of element","isUi":true,"type":"uielement","id":"ac2b1c43-1e42-4f2b-b04f-5afc50aaeb5d","name":"ddd","inputType":"input","elementID":"input_ddd","testText":"cy.get('input[name='ddd']').as('ddd').should('be.visible')"}],"deployed":null},{"scenarioId":"otherFeature_testSAgain","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false},{"scenarioId":"aefeab6a-c8ca-4e08-8405-f3bebb10d587","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false},{"scenarioId":"e5e4f9a0-bfd5-4232-ac58-1699b9085d8f","featureId":"5ee382427abb510ed52189c7","title":"testS","description":"this is a test Scenario","elementList":[],"deployed":false}]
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

[{"featId":"5ee382427abb510ed52189c7","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7"},{"featId":"5ee382427abb510ed52189c7xxx","title":"otherFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5ee382427abb510ed52189c7xxx"},{"featId":"5f0358d7a6904573cca198ab","title":"firstFeature","description":"we want the app to do something special","appId":"appid_appName","appName":"appName","id":"5f0358d7a6904573cca198ab"}]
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
