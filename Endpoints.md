# Endpoints `/api/v1`
## Questions

### `PUT /question/{id}`

Updates question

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

### `DELETE /question/{id}`
Deletes question with provided id

- Path
  - id - int