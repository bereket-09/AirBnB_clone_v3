# AirBnB_clone_v3

**The third stage of the ALX Software Engineering AirBnB clone: a RESTful API (Flask, `api/v1`) on top of the console, file/MySQL storage engines and models.**

## What it does

- Exposes the AirBnB objects (states, cities, amenities, users, places, reviews) as JSON through a Flask blueprint mounted at `/api/v1`.
- Reuses the models and the two storage engines from earlier stages: `FileStorage` (JSON file) and `DBStorage` (SQLAlchemy / MySQL), selected by `HBNB_TYPE_STORAGE`.
- Returns a JSON `{"error": "Not found"}` with status 404 for unknown routes, and enables CORS through `flask_cors`.
- Keeps the `console.py` interpreter, the static `web_static/` pages, the `web_flask/` apps and the Fabric deployment scripts.

## Project layout

| Path | Description |
|------|-------------|
| `api/v1/app.py` | Flask application: registers the blueprint, CORS, 404 handler, storage teardown |
| `api/v1/views/` | API endpoints, one module per resource |
| `models/` | `BaseModel`, `State`, `City`, `Amenity`, `User`, `Place`, `Review` |
| `models/engine/` | `file_storage.py` and `db_storage.py` |
| `console.py` | Command interpreter |
| `web_flask/` | Flask apps serving HTML from the models (`0-hello_route.py` to `10-hbnb_filters.py`) |
| `web_static/` | Static HTML/CSS pages |
| `0-setup_web_static.sh`, `1-pack_web_static.py`, `2-do_deploy_web_static.py`, `3-deploy_web_static.py` | nginx setup and Fabric packing/deploy scripts |
| `setup_mysql_dev.sql`, `setup_mysql_test.sql` | Create the dev and test MySQL databases and users |
| `dev/` | Diagrams, the `init_test.sh` test runner and a W3C validator helper |
| `tests/` | `unittest` package (the API test cases live under `tests/` as they are added) |

## API endpoints

All routes are prefixed with `/api/v1`.

| Resource | Endpoints |
|----------|-----------|
| Status | `GET /status`, `GET /stats` (object counts per type) |
| States | `GET /states`, `GET /states/<state_id>`, `POST /states`, `PUT /states/<state_id>`, `DELETE /states/<state_id>` |
| Cities | `GET /states/<state_id>/cities`, `POST /states/<state_id>/cities`, `GET /cities/<city_id>`, `PUT /cities/<city_id>`, `DELETE /cities/<city_id>` |
| Amenities | `GET /amenities`, `GET /amenities/<amenity_id>`, `POST /amenities`, `PUT /amenities/<amenity_id>`, `DELETE /amenities/<amenity_id>` |
| Users | `GET /users`, `GET /users/<user_id>`, `POST /users`, `PUT /users/<user_id>`, `DELETE /users/<user_id>` |
| Places | `GET /cities/<city_id>/places`, `POST /cities/<city_id>/places`, `GET /places/<place_id>`, `PUT /places/<place_id>`, `DELETE /places/<place_id>` |
| Reviews | `GET /places/<place_id>/reviews`, `POST /places/<place_id>/reviews`, `GET /reviews/<review_id>`, `PUT /reviews/<review_id>`, `DELETE /reviews/<review_id>` |

## Configuration

| Variable | Used by | Meaning |
|----------|---------|---------|
| `HBNB_TYPE_STORAGE` | models | `db` selects `DBStorage`, anything else selects `FileStorage` |
| `HBNB_MYSQL_USER` | `DBStorage` | MySQL user, e.g. `<user>` |
| `HBNB_MYSQL_PWD` | `DBStorage` | MySQL password, e.g. `<password>` |
| `HBNB_MYSQL_HOST` | `DBStorage` | MySQL host, e.g. `localhost` |
| `HBNB_MYSQL_DB` | `DBStorage` | Database name, e.g. `<database>` |
| `HBNB_ENV` | `DBStorage` | When set to `test`, all tables are dropped on reload |
| `HBNB_API_HOST` | `api/v1/app.py` | Host to bind, e.g. `0.0.0.0` (Flask defaults to `127.0.0.1` if unset) |
| `HBNB_API_PORT` | `api/v1/app.py` | Port to bind, e.g. `5000` (Flask defaults to 5000 if unset) |

## Run it locally

Requires Python 3, Flask, `flask_cors`, and for database storage SQLAlchemy and a MySQL driver.

```bash
# API with file storage
HBNB_API_HOST=0.0.0.0 HBNB_API_PORT=5000 python3 -m api.v1.app

# API with database storage
HBNB_TYPE_STORAGE=db HBNB_MYSQL_USER=<user> HBNB_MYSQL_PWD=<password> \
HBNB_MYSQL_HOST=localhost HBNB_MYSQL_DB=<database> \
HBNB_API_HOST=0.0.0.0 HBNB_API_PORT=5000 python3 -m api.v1.app

# Try it
curl http://localhost:5000/api/v1/status

# Console
./console.py
```

The console supports `create`, `show`, `all`, `destroy`, `update`, `quit`, `EOF`, `help`, a cosmetic `airbnb` command that toggles the prompt, and the `<class>.<command>(...)` syntax for each model. `dev/init_test.sh` runs pep8, the unit tests and the W3C validators.

## Authors

- MJ Johnson
- David John Coleman II
- Kimberly Wong
- Carrie Ybay
- Elaine Yeung
- Bereket Zelalem
