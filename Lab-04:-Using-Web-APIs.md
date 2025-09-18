## Activity

### Overview
In this assignment, you will demonstrate an understanding of how web APIs respond to requests, and how to use those responses in a program of your own.

### Procedure
1. The submission for this lab will be a lab report. Document all of your steps in a **Word** (`.docx`) file.
2. This assignment is free-form, however submissions for this lab that lack effort will not be accepted by the instructor.

## Part 1: Research
1. Find a web API -- any API will do. Choose something that interests you!
2. In your own words, explain the purpose of your chosen API. What does it do? What kind of information does it provide? How can you, as a developer, interact with it?

_Note: If your API requires an API key, I would suggest finding some alternative options just in case the API developer(s) do not give you one in a timely manner._

## Part 2: Software Planning
1. Create a plan in your report for a Python application that integrates the API you found. The API and its data should be the central focus of your application, but it can also include other elements. You should plan on making more than one call to the API.
2. Your plan can include flow charts, UML class diagrams, etc. so long as the entire intent of your application is captured.
3. In your plan, indicate EVERYWHERE an API call will be made.

## Part 3: API Use Documentation
For each endpoint you will be making a call to, document the following:
1. An example of the URL path for making the request.
2. If applicable, an example of the JSON (or other data format) you will receive from the API.
3. If applicable, an example of the JSON response you will send to the API. 
4. A short description of the example interaction.

See below for an example.

> URL: https://pokeapi.co/v2/encounter-method/walk

> JSON Response:
```json
{
  "id": 1,
  "name": "walk",
  "names": [
    {
      "language": {
        "name": "de",
        "url": "https://pokeapi.co/api/v2/language/6/"
      },
      "name": "Im hohen Gras oder in einer Höhle laufen"
    },
    {
      "language": {
        "name": "en",
        "url": "https://pokeapi.co/api/v2/language/9/"
      },
      "name": "Walking in tall grass or a cave"
    },
    {
      "language": {
        "name": "fr",
        "url": "https://pokeapi.co/api/v2/language/5/"
      },
      "name": "En marchant dans les herbes hautes ou une grotte"
    }
  ],
  "order": 1
}
```
> Interaction Description: This endpoint retrieves details about the encoutner method "walk." The response includes the method's ID, name, order, and localized names in different languages. This endpoint is useful for understanding how different encounter methods are represented within the Pokémon games. I plan to use it to allow users to simulate different encounter types in my application.

## Submission
You will submit your report as a Word (`.docx`) file to D2L by the specified due date. Note that this lab will have a "part two" in which you actually develop this application. 
