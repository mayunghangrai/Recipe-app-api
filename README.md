# Recipe App API

A REST API for managing recipes, built with Django REST Framework and PostgreSQL and run with Docker. Each user signs up, gets a token, and manages their own recipes, tags and ingredients.

## Features

- Email-based user accounts with token authentication
- Create, read, update and delete recipes
- Tags and ingredients that can be added while creating or updating a recipe
- Image upload for recipes
- Users can only see and change their own data
- Interactive API documentation with Swagger UI
- Django admin for managing data

## Tech stack

Python 3.9, Django 3.2, Django REST Framework, PostgreSQL 13, Docker, drf-spectacular (OpenAPI/Swagger), flake8

## Getting started

You need Docker and Docker Compose.

```bash
git clone https://github.com/mayunghangrai/Recipe-app-api.git
cd Recipe-app-api
docker compose up --build
```

The app waits for the database, applies the migrations and starts on port 8000. Open the API documentation at http://localhost:8000/api/docs/

The settings and passwords in `docker-compose.yml` are for local development only.

## Endpoints

| Endpoint | Methods | Description |
|---|---|---|
| `/api/user/create/` | POST | Register a new user |
| `/api/user/token/` | POST | Get an authentication token |
| `/api/user/me/` | GET, PUT, PATCH | View or update your account |
| `/api/recipe/recipes/` | GET, POST | List or create recipes |
| `/api/recipe/recipes/{id}/` | GET, PUT, PATCH, DELETE | View, update or delete a recipe |
| `/api/recipe/recipes/{id}/upload-image/` | POST | Upload an image for a recipe |
| `/api/recipe/tags/` | GET | List your tags |
| `/api/recipe/tags/{id}/` | PUT, PATCH, DELETE | Update or delete a tag |
| `/api/recipe/ingredients/` | GET | List your ingredients |
| `/api/recipe/ingredients/{id}/` | PUT, PATCH, DELETE | Update or delete an ingredient |
| `/api/docs/` | GET | Swagger UI |

Send your token in the `Authorization` header:

```
Authorization: Token <your-token>
```

## Tests

The project has 55 tests covering the models, admin, database startup check, and the user, recipe, tag and ingredient APIs.

```bash
docker compose run --rm app sh -c "python manage.py wait_for_db && python manage.py test"
```

Run the linter:

```bash
docker compose run --rm app sh -c "flake8"
```

## Project structure

```
app/
  app/      Project settings and URLs
  core/     Models, admin and the wait_for_db command
  recipe/   Recipe, tag and ingredient API
  user/     User registration and token API
```
