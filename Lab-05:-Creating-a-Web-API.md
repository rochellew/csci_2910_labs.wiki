# Lab 05: Building a REST API with FastAPI

## Objective

In the last lab, you were on the *client* side of a REST API: you sent requests to the MLB Stats API and pulled data out of the JSON it sent back.
In this lab, you'll switch sides and build the *server*. You'll be working on the Cryptid API, a small FastAPI app that stores records of legedary creatures in a SQLite database. 
By the end, your API will support all CRRUD operations: creating, reading, updating, and deleting cryptids, each with the correct HTTP method and status code.

> [!NOTE]
> Starter code: `lab5_starter/`. Fill in the `TODO` comments based on the instructions below.
>
> Download or copy the starter code <a href="https://github.com/rochellew/csci_2910_labs/releases/download/lab-5-starter-code/lab5_starter.zip" target="_blank">here</a>.


The starter code already includes:

- A working **model** (`Cryptid` in `app/models.py`) that maps to the `cryptids` database table
- A working **reference endpoint** (`GET /cryptids/`) that returns every cryptid in the database
- A **pre-seeded database** (`cryptids.db`) with three cryptids: Mothman, Onryō, and the Dullahan

Your job is to write everything else.

## Before You Start

This project requires **Python 3.10 or newer**. Check your version with
`python --version` (or `python3 --version` on macOS/Linux).

Open a terminal **inside the `lab5_starter` folder**, then create a
virtual environment, activate it, and install the dependencies:

**Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> [!IMPORTANT]
> Y'all better read this!!! Once the virtual environment is active, you should see `(.venv)` at the start of your terminal prompt. If you don't see it, your packages are going somewhere else, and you'll get `ModuleNotFoundError` when you try to run the server. You'll need to re-run the `activate` line every time you open a new terminal.

Then start the server:

```bash
python -m uvicorn app.main:app --reload
```

That command tells **Uvicorn** (the web server) to load the `app` object from
`app/main.py`. Leave that terminal running. The `--reload` flag makes the server
automatically restart every time you save a `.py` file, so you don't need to
stop and start it while you work.

> [!NOTE]
> You'll also see a `pyproject.toml` in the starter code. That's for `uv`, a newer Python package manager. You don't need it. If you already use uv, `uv sync` and then `uv run dev` will do the same thing as the steps above.

> [!TIP]
> If you ever mess up the database and want the original three cryptids back, stop the server (Ctrl+C) and run:
> ```bash
> python -m app.scripts.populate_db
> ```

## Terms to Know

- **Resource** - the "thing" your API manages. Here, the resource is a
  `cryptid`. Every URL in this API starts with `/cryptids`.
- **Endpoint** - one combination of an HTTP method and a URL, like
  `GET /cryptids/` or `DELETE /cryptids/3`. Each endpoint is handled by one
  Python function.
- **CRUD** - Create, Read, Update, Delete. These are the four basic database
  operations, and in a REST API each one maps to an HTTP method:

<div align="center">

| CRUD | HTTP Method | Example URL | Success Code |
| --- | --- | --- | --- |
| Create | `POST` | `/cryptids/` | `201 Created` |
| Read (all) | `GET` | `/cryptids/` | `200 OK` |
| Read (one) | `GET` | `/cryptids/{id}` | `200 OK` |
| Update | `PUT` | `/cryptids/{id}` | `200 OK` |
| Delete | `DELETE` | `/cryptids/{id}` | `204 No Content` |

</div>

- **Path parameter** - a variable piece of the URL, like the `3` in
  `/cryptids/3`. In FastAPI you write it as `{cryptid_id}` in the route and
  as a `cryptid_id: int` parameter in the function.
- **Request body** - the JSON data a client sends along with a `POST` or
  `PUT` request (for example, the name and description of a new cryptid).
- **Status code** - the three-digit number at the top of every HTTP
  response. `2xx` means success, `4xx` means the *client* messed up (like
  `404 Not Found` or `422 Unprocessable Entity`), and `5xx` means the
  *server* messed up.
- **Model vs. schema** - this one trips people up, so read carefully:
  - A **model** (`app/models.py`, SQLAlchemy) describes what a row looks like
    *in the database*.
  - A **schema** (`app/schemas.py`, Pydantic) describes what data looks like
    *going into or coming out of the API*.

  They're kept separate on purpose. What you store and what you expose aren't
  always the same thing. For example, the database generates each cryptid's
  `id`, so `id` belongs in the *response* schema but **not** in the schema for
  creating a cryptid. The client has no business telling the database what ID
  to use.

## Part 1: Explore the Starter API

With the server running, visit these in your browser:

```
http://localhost:8000/cryptids/
http://localhost:8000/docs
```

The first URL calls the reference endpoint and returns the three seeded
cryptids as JSON. It should look familiar after the last lab. This time,
*your* code is the API on the other end.

The second URL is FastAPI's **interactive documentation**. FastAPI builds this
page automatically from your code. Click on `GET /cryptids/`, then
**Try it out**, then **Execute**. Try changing `skip` and `limit` and see what
happens.

> [!NOTE]
> Remember how the MLB Stats API had no public docs, and you had to rely on a community wiki? With FastAPI you get docs for free, and they stay up to date because they're generated from the code itself. Every endpoint you add in Part 3 will show up on this page automatically.

Now open `app/routers/cryptids.py` and look at the reference endpoint:

```python
@router.get("/", response_model=list[CryptidResponse])
def read_cryptids(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    cryptids = db.query(Cryptid).offset(skip).limit(limit).all()
    return cryptids
```

Here's what each piece is doing:

<div align="center">

| Part | What it means |
| --- | --- |
| `@router.get` | Register this function as the handler for `GET` requests |
| `"/"` | The URL pattern. The router adds the `/cryptids` prefix, so this is `/cryptids/` |
| `response_model=list[CryptidResponse]` | Use this Pydantic schema to shape and validate the response |
| `skip: int = 0, limit: int = 10` | Query parameters (`?skip=0&limit=10`) with default values |
| `db: Session = Depends(get_db)` | Dependency injection. FastAPI calls `get_db()` and passes in a database session as `db` |

</div>

The `@` syntax is a Python **decorator**. It wraps your function with extra
behavior. Here, it tells FastAPI: *"when a GET request comes in for this
URL, call this function."*

## Part 2: Write the Schemas

Open `app/schemas.py`. `CryptidBase` (the shared fields) and
`CryptidResponse` (what the API sends back) are done for you. Fill in the two
`TODO`s:

1. **`CryptidCreate`** - the shape of the request body for `POST`. A client
   creating a cryptid needs to send a `name`, `description`, and
   `image_url`, but **not** an `id`.
2. **`CryptidUpdate`** - the shape of the request body for `PUT`. For this
   lab, an update replaces all three fields.

> [!TIP]
> Look at how `CryptidResponse` is built. It *inherits* from `CryptidBase` and adds `id`. Your two schemas can inherit from `CryptidBase` too. If a class doesn't need to add anything, Python's `pass` keyword works fine as the body.

Once you have them, don't forget to import them at the top of
`app/routers/cryptids.py`.

## Part 3: Write the Endpoints

In `app/routers/cryptids.py`, fill in the four `TODO` endpoints. Each one
needs a decorator (`@router.get`, `@router.post`, etc.), a function, and a
docstring. The docstring shows up on the `/docs` page, so make it useful.

1. **`GET /cryptids/{cryptid_id}`** - return one cryptid by ID. Query the
   database the same way the reference endpoint does, but add a
   `.filter(Cryptid.id == cryptid_id)` and use `.first()` instead of
   `.all()`. If nothing matches, `.first()` returns `None`. In that case,
   raise an `HTTPException` with a `404` status code:

   ```python
   raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Cryptid not found")
   ```

2. **`POST /cryptids/`** - create a new cryptid. Take a `CryptidCreate` as a
   parameter, and FastAPI will automatically read it from the request body
   and validate it. Build a `Cryptid` model object from it, then:
   - `db.add(...)` to stage it,
   - `db.commit()` to save it,
   - `db.refresh(...)` to reload it from the database (this is how it gets
     its new `id`),
   - and return it.

   This endpoint should respond with **`201`**, not `200`. Set that with the
   `status_code=` argument in the decorator.

3. **`PUT /cryptids/{cryptid_id}`** - update an existing cryptid. This one
   combines the two above: look up the cryptid by ID (404 if it's missing),
   then copy the new values from the request body onto it, commit, refresh,
   and return it.

4. **`DELETE /cryptids/{cryptid_id}`** - delete a cryptid. Look it up (404
   if it's missing), then `db.delete(...)` and `db.commit()`. Respond with
   **`204 No Content`**. A 204 has no response body, so this function
   doesn't need to return anything.

> [!IMPORTANT]
> Every endpoint that takes a `cryptid_id` needs to handle the case where that ID doesn't exist. "Return a 404" is not optional. It's how the client knows the difference between "that cryptid doesn't exist" and "something broke."

## Part 4: Try Out Your API

Refresh `http://localhost:8000/docs`. Your new endpoints should be listed
there. Use **Try it out** to:

- create a new cryptid with `POST` (pick your favorite: Bigfoot, the
  Jersey Devil, the Loveland Frogman...),
- fetch it back by its new ID with `GET`,
- change its description with `PUT`,
- delete it with `DELETE`,
- and then try to `GET` it again. You should get a `404`.

Also try sending a `POST` with a missing field (delete `image_url` from the
example body). You should get a `422` without writing any validation code
yourself. That's Pydantic and your schema doing their job.

> [!NOTE]
> Watch out for a sneaky one: a `404` doesn't automatically mean your code worked. FastAPI returns a `404` for *any* URL it doesn't have a route for, so `GET /cryptids/9999` returns 404 even on the untouched starter code. To make sure the 404 is coming from *your* `HTTPException`, check the response body. It should say `{"detail": "Cryptid not found"}`, not `{"detail": "Not Found"}`.

## Expected Output

Once everything is filled in, visiting `http://localhost:8000/cryptids/1` in
your browser should return:

```json
{
  "name": "Mothman",
  "description": "A winged humanoid with glowing red eyes, reported around Point Pleasant, West Virginia, in 1966-67.",
  "image_url": "https://upload.wikimedia.org/wikipedia/commons/f/f6/Mothman_Artist%27s_Impression.png",
  "id": 1
}
```

Your `/docs` page should list all five endpoints under **cryptids**.

## Stretch Goal

Not required, but if you finish early:

- **Search by name:** add an optional `name` query parameter to
  `GET /cryptids/` so that `/cryptids/?name=moth` returns only cryptids whose
  name contains "moth". (Look up SQLAlchemy's `.ilike()`.)
- **Add a second resource:** add a `Sighting` model (with fields like
  `location`, `date`, and `cryptid_id`), its schemas, and a new router at
  `/sightings` with full CRUD. Register it in `app/main.py` the same way the
  cryptids router is registered. This is the whole lab again from scratch,
  without the reference endpoint.

## Submission

Zip up your completed `cryptid_api_starter` folder and turn it in to the drop
box on D2L by the specified due date.

> [!TIP]
> Delete the `.venv` folder before zipping. It's large, and I can recreate it with `pip install -r requirements.txt`.

## Reference Links

<!-- TODO: add reference code link here -->
- FastAPI tutorial: https://fastapi.tiangolo.com/tutorial/
- FastAPI - Path parameters: https://fastapi.tiangolo.com/tutorial/path-params/
- FastAPI - Request body: https://fastapi.tiangolo.com/tutorial/body/
- FastAPI - Handling errors (`HTTPException`): https://fastapi.tiangolo.com/tutorial/handling-errors/
- FastAPI - SQL databases: https://fastapi.tiangolo.com/tutorial/sql-databases/
- Pydantic models: https://docs.pydantic.dev/latest/concepts/models/
- SQLAlchemy ORM querying guide: https://docs.sqlalchemy.org/en/20/orm/queryguide/
- HTTP status codes (MDN): https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- Python virtual environments (`venv`): https://docs.python.org/3/library/venv.html
