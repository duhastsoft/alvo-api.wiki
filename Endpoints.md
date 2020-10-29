# Endpoints `/api/v1`
## Questions

### `GET /question` - returns list of all questions
- Responses
  - 200 - json
    `{ length: int, data: question[] }`

### `POST /question` - creates question

- Body - json
```jsonc
{
  text: "string", // required
  answer1: "string", //required
  answer2: "string", //required
  answer3: "string", //required
  answer4: "string", //required
  rightAnswer: 0, // required - int
  image: "url",
  categoryId: 0 // int
}
```
- Responses
  - 200 - Question model, including generated id
  - 400 - Validation errors
  - 404 - Category not found

### `PUT /question/{id}` - updates question

- Path
  - id - int
- Body - json
```jsonc
{
  text: "string", // required
  answer1: "string", //required
  answer2: "string", //required
  answer3: "string", //required
  answer4: "string", //required
  rightAnswer: 0, // required - int
  image: "url",
  categoryId: 0 // int
}
```

- Responses
  - 200 - Question model with updated 
  - 400 - Validation errors
  - 404 - Question or category not found 

### `DELETE /question/{id}` - deletes question

- Path
  - id - int

- Responses
  - 200 - Deletion successful message
  - 400 - Validation errors
  - 404 - Question not found

## User

### `POST /user/login` - logs to api

- Body - json
```jsonc
{
  account : string, // required
  password : string,// required
}
```

- Responses
  - 200 - Returns login token
  - 400 - Validation errors
  - 401 - Process error
  - 403 - Account blocked

### `POST /user/register` - register a user

- Body - json
```jsonc
{
  account : string, //  required
  password : string,// required
  email : string, // required
  role : string // required
}
```

- Responses
  - 200 - User created
  - 400 - Validation errors
  - 422 - Bad input data

### `POST /user/logout` - closes session

- Header - Authorization Token

- Responses
  - 200 - Token invalidated
  - 401 - Not verified user, bad JWT, or lack of permissions

## Role

### `POST /role` - Creates role

- Body - json
```jsonc
{
  {
    name : string, //required
    description: string, //required
    permissions : Array //required [
        {
            name: string, //required
            actions: Array [string //required] //required
        }
    ]
  }
}
```

- Responses
  - 201 - Role created
  - 400 - Validation errors

## Category

###  `GET /category` - List categories

- Responses
  - 200 - json


## Quiz

### `GET /quiz/category` - Generates a category-based quiz
- Query params
  - category (int) - category id to generate quiz from (default: 1)
  - limit (int) - number of questions the quiz will have (min: 5, max: 50, default: 20)

- Responses
  - 200 - json
  - 400 - errors in query params


### `GET /quiz/vmt` - Generates a VMT style quiz (10 questions per category)
- Responses
  - 200 - json

### `GET /quiz/free` - Generates a random quiz with specified limit of questions
- Query params
  - limit (int) - number of questions the quiz will have (min: 5, max: 50, default: 20)

- Responses
  - 200 - json
  - 400 - errors in query params

## Service-category

### `GET /all` - Returns list with all categories

- Responses
  - 200 - json

### `GET /expanded` - Returns a list with all categories containing an array of the services related to them
- Responses
  - 200 - json

### `GET /:id` - Returns a category with all it's details
- Params
  - id(integer) must be a positive integer 
- Responses
  - 200 - json

### `POST /` - Creates a service category
- Body - json
```jsonc
{
    name : string, // required
    description : string //required
}
```

- Responses
  - 201 - json record created
  - 400 - errors in query params

## Service

### `GET /all` - Returns a list with all services

- Responses
  - 200 - json


### `GET /search` - Returns a list of services with a name like the query param
- Query params
  - name (string) must be a string
- Responses
  - 200 - json
  - 400 - errors in query params

### `Post /` - Creates a service
- Body - json
```jsonc
{
    name : string, //required
    description : string, //required
    serviceHours: string, // required - format: "12:00-16:00"
    contactNumber: string, // required - format: "2033-3020"
    address: string, //required
    contactName: string, // can be blank ""
    image: string, // required url
    latitud: string, // can be blank ""
    longitude: string, // can be blank ""
    priceRange: string, // required - format: "$$", "$" 
    categoryId: string // required
}
```

- Responses
  - 201 - json record created
  - 400 - errors in query params
