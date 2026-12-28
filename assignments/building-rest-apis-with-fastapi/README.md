# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a RESTful API using the FastAPI framework and learn how to define routes, validate request data, and return structured JSON responses.

## 📝 Tasks

### 🛠️ Set Up the FastAPI Application

#### Description
Create a FastAPI application that serves a collection of resources and starts with an interactive API development server.

#### Requirements
Completed program should:

- Import and initialize a `FastAPI` application
- Define a starting route for the root URL that returns a JSON welcome message
- Run the application locally with an appropriate FastAPI server command
- Make the automatic API documentation available at `/docs`


### 🛠️ Implement RESTful CRUD Routes

#### Description
Create API routes that allow a client to create, read, update, and delete items in an in-memory collection.

#### Requirements
Completed program should:

- Define a Pydantic model for item data
- Implement `GET /items` to return all items
- Implement `GET /items/{item_id}` to return one item or a suitable not-found response
- Implement `POST /items` to create and return a new item
- Implement `PUT /items/{item_id}` to update an existing item
- Implement `DELETE /items/{item_id}` to remove an item
- Use appropriate HTTP status codes for successful operations and missing resources


### 🛠️ Add Validation and Interactive Documentation

#### Description
Improve the API with input validation and confirm that users can understand and test the routes through FastAPI's generated documentation.

#### Requirements
Completed program should:

- Define clear field types and validation constraints in Pydantic models
- Return validation errors when request data is invalid
- Include meaningful route names, descriptions, or summary text
- Demonstrate at least one successful request and one error response using `/docs` or another API client
