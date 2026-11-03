# Lab 06: Testing a Web API

## Objective

In the last lab, you built the Cryptid API and tested it by hand: clicking **Try it out** on the `/docs` page, reading the response, and deciding whether it looked right. That works for five endpoints on one afternoon. It doesn't work when there are fifty endpoints, or when you change one line of code and need to know you didn't break the other forty-nine.

In this lab, you'll write **automated tests** with **pytest**: code that checks your code, the same way every time, in under a second. You'll be testing the Art API, a small FastAPI app that stores famous paintings (Monet, da Vinci, Vermeer, and friends) in a SQLite database. **The app is already finished and working.** You won't change it except in Part 7, when you'll break it on purpose to see whether your tests notice.

> [!NOTE]
> Starter code: `lab6_starter/`. All your work goes in the `tests/` folder (plus one short file in Part 7).
>
> Download or copy the starter code <a href="https://github.com/rochellew/csci_2910_labs/releases/download/lab-6-starter-code/lab6_starter.zip" target="_blank">here</a>.

The starter code already includes:

- A **finished API** with all five CRUD endpoints for `/artworks`, plus filtering, pagination, validation, and duplicate checking
- A **pre-seeded database** (`artworks.db`) with 11 real paintings
- An **empty `tests/` folder**, and the settings pytest needs in `pyproject.toml`
- **pytest** already listed in `requirements.txt`

Your job is to write the tests.

## Before You Start

This project requires **Python 3.10 or newer**. Check your version with `python --version` (or `python3 --version` on macOS/Linux).

Open a terminal **inside the `lab6_starter` folder**, then create a virtual environment, activate it, and install the dependencies:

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
> Same deal as last time: once the virtual environment is active, you should see `(.venv)` at the start of your terminal prompt. No `(.venv)`, no pytest. You'll get `command not found` or `ModuleNotFoundError`. Re-run the `activate` line every time you open a new terminal.

Now make sure pytest is installed and can find the (empty) `tests/` folder:

```bash
pytest
```

You should see something like this:

```
collected 0 items

============================ no tests ran in 0.01s =============================
```

"No tests ran" is correct since you haven't written any yet.

> [!TIP]
> You do **not** need the server running to run your tests. pytest talks to the app directly (more on that in Part 3). You'll only start the server in Part 1 to look around. To start it, use `python -m uvicorn app.main:app --reload` which is tthe same command as last lab.

> [!NOTE]
> If you use uv, `uv sync` installs everything, `uv run dev` starts the server, and `uv run pytest` runs the tests.

## Terms to Know

- **Test** - a function whose name starts with `test_`, in a file whose name starts with `test_`. pytest finds and runs these automatically. You don't register them anywhere.
- **Assertion** - a line like `assert response.status_code == 200`. If the expression is true, the test keeps going. If it's false, the test **fails**, and pytest shows you both sides of the comparison.
- **Arrange, Act, Assert** - the shape of almost every test:
  - **Arrange**: set up what the test needs (data in the database, a request body)
  - **Act**: do the one thing you're testing (send the request)
  - **Assert**: check the result
- **Fixture** - a function that prepares something a test needs. You ask for a fixture by **naming it as a parameter** of your test function, and pytest calls it and passes in the result. Fixtures can use other fixtures.
- **`conftest.py`** - a special file name. Fixtures defined in `tests/conftest.py` are available to every test file automatically, with no import.
- **`TestClient`** - FastAPI's fake browser. It sends HTTP requests straight to your app, in the same process, without starting a server.
- **Test isolation** - every test should start from a known, clean state and should not depend on any other test running first. Tests should **never** touch real data.
- **Happy path / unhappy path** - the happy path is valid input getting the expected result. Unhappy paths are everything else: missing records, bad input, duplicates. There's one way to succeed and many ways to fail, so most of your tests will be unhappy-path tests.
- **Parametrize** - running one test function several times with different inputs, using `@pytest.mark.parametrize`.

## Part 1: Explore the Art API

Start the server and visit:

```
http://localhost:8000/artworks/
http://localhost:8000/docs
```

Then **stop the server** (Ctrl+C). You won't need it again.

Open `README.md` in the starter code. It lists the 11 seeded artworks, every endpoint, and every rule the API enforces. **That README is your spec.** A good test checks that the code does what the spec says, not just whatever the code happens to do. Here's the short version:

<div align="center">

| Method | URL | Success | Can also return |
| --- | --- | --- | --- |
| `GET` | `/artworks/` | `200 OK` | `422` (bad `skip` / `limit`) |
| `GET` | `/artworks/{id}` | `200 OK` | `404`, `422` |
| `POST` | `/artworks/` | `201 Created` | `409`, `422` |
| `PUT` | `/artworks/{id}` | `200 OK` | `404`, `409`, `422` |
| `DELETE` | `/artworks/{id}` | `204 No Content` | `404`, `422` |

</div>

`GET http://localhost:8000/artworks/1` returns:

```json
{
  "title": "Mona Lisa",
  "artist": "Leonardo da Vinci",
  "year": 1503,
  "medium": "Oil on poplar panel",
  "museum": "Louvre",
  "image_url": "https://upload.wikimedia.org/wikipedia/commons/e/ec/Mona_Lisa%2C_by_Leonardo_da_Vinci%2C_from_C2RMF_retouched.jpg",
  "id": 1
}
```

Before writing tests, it helps to know **who** returns each error, because that tells you where a bug could hide:

<div align="center">

| Situation | Status | Who handles it |
| --- | --- | --- |
| Missing body field, or wrong type (`"year": "a long time ago"`) | `422` | **FastAPI**, automatically, from the Pydantic schema |
| Empty `title`, future `year` | `422` | **FastAPI**, from the rules in `app/schemas.py` |
| `/artworks/mona-lisa` (not an int) | `422` | **FastAPI**, from the `artwork_id: int` type hint |
| `limit=500`, `skip=-1` | `422` | **FastAPI**, from the `Query(...)` limits in the router |
| Artwork 9999 doesn't exist | `404` | **The router's code**, with `raise HTTPException` |
| Same title and artist as another artwork | `409` | **The router's code**, with `raise HTTPException` |

</div>

Open `app/routers/artworks.py` and find `get_artwork_or_404` and `check_for_duplicate`. Those two helpers are where every `404` and `409` comes from.

## Part 2: Your First Test

Create `tests/test_basics.py`:

```python
def test_addition():
    assert 1 + 1 == 2
```

Run `pytest` again. You should see `1 passed`. Now run it with `-v` (verbose) to see each test by name:

```bash
pytest -v
```

Now **break it on purpose**. Change the `2` to a `3` and run `pytest` again. Read the failure output carefully. pytest tells you the file, the line, and both sides of the comparison (`assert 2 == 3`). You'll be reading a lot of these. Change it back before moving on.

> [!TIP]
> Handy flags: `pytest -x` stops at the first failure, `pytest -k duplicate` only runs tests whose names contain "duplicate", and `pytest tests/test_artworks.py::test_create_artwork` runs one specific test.

## Part 3: Set Up `conftest.py`

Your tests need two things before they can talk to the API:

1. A **client** that can send requests to the app.
2. A **separate database**, so your tests never change `artworks.db`. If your `DELETE` test deleted the real Mona Lisa, that would be bad.

Create `tests/conftest.py` and add this. Type it in rather than pasting it, and read the comments as you go:

```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.database import Base, get_db
from app.main import app
from app.models import Artwork
from app.scripts.populate_db import artworks_data

# A throwaway database that lives in memory (RAM) and disappears when the tests finish.
test_engine = create_engine(
    "sqlite:///:memory:",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=test_engine)


def get_test_db():
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()


@pytest.fixture(scope="session")
def client():
    """A fake browser that sends requests straight to the app, using the test database."""
    app.dependency_overrides[get_db] = get_test_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()


@pytest.fixture(autouse=True)
def reset_db():
    """Runs before EVERY test: start each one with empty tables."""
    Base.metadata.drop_all(bind=test_engine)
    Base.metadata.create_all(bind=test_engine)
    yield


@pytest.fixture
def seeded_db():
    """Fill the test database with the same 11 artworks the real one starts with."""
    with TestingSessionLocal() as db:
        db.add_all(Artwork(**artwork) for artwork in artworks_data)
        db.commit()
    return artworks_data
```

Here's what the important pieces do:

<div align="center">

| Piece | What it does |
| --- | --- |
| `"sqlite:///:memory:"` | Creates the database in RAM instead of in a file |
| `StaticPool` | Makes every connection share that one in-memory database (otherwise each connection would get its own empty one) |
| `app.dependency_overrides[get_db] = get_test_db` | Remember `Depends(get_db)` from Lab 5? This swaps it out, so every endpoint gets the **test** database instead of the real one |
| `scope="session"` | Create one client and share it across all the tests, instead of building a new one for every test |
| `yield` | Everything before `yield` is setup, and everything after is cleanup |
| `autouse=True` | Run `reset_db` before every test automatically, even though no test asks for it by name |
| `seeded_db` | Tests that ask for this fixture get the 11 real artworks. Tests that don't start with an **empty** table. |

</div>

> [!IMPORTANT]
> Because of `reset_db`, the order your tests run in doesn't matter, and no test can see data left over from another test. If a test only passes when some other test runs first, that's a bug in your tests.

Now add three more fixtures to `conftest.py` yourself:

1. **`sample_artwork`** - returns a dictionary you can send as a `POST` body. Use this real painting, which is **not** in the seed data:

   ```python
   {
       "title": "The Kiss",
       "artist": "Gustav Klimt",
       "year": 1907,
       "medium": "Oil and gold leaf on canvas",
       "museum": "Belvedere",
       "image_url": "https://upload.wikimedia.org/wikipedia/commons/4/40/The_Kiss_-_Gustav_Klimt_-_Google_Cultural_Institute.jpg",
   }
   ```

2. **`updated_artwork`** - returns a dictionary you can send as a `PUT` body:

   ```python
   {
       "title": "The Scream",
       "artist": "Edvard Munch",
       "year": 1893,
       "medium": "Oil, tempera and pastel on cardboard",
       "museum": "National Museum of Norway",
       "image_url": "https://upload.wikimedia.org/wikipedia/commons/c/c5/Edvard_Munch%2C_1893%2C_The_Scream%2C_oil%2C_tempera_and_pastel_on_cardboard%2C_91_x_73_cm%2C_National_Gallery_of_Norway.jpg",
   }
   ```

3. **`created_artwork`** - uses the `client` and `sample_artwork` fixtures to `POST` the sample artwork, asserts the response was `201`, and returns `response.json()` (the new artwork, including its `id`). This saves you from writing "create an artwork first" at the top of every update and delete test.

> [!TIP]
> A fixture asks for other fixtures the same way a test does, as parameters: `def created_artwork(client, sample_artwork):`. Don't forget the `@pytest.fixture` decorator above each one.

## Part 4: Happy-Path Tests

Create `tests/test_artworks.py`. Here's the first test, written for you as a model. Notice the Arrange, Act, Assert shape, and that it asks for `seeded_db` so the database has data in it:

```python
def test_get_seeded_artwork(client, seeded_db):
    # Arrange: seeded_db has already loaded the 11 artworks (the Mona Lisa is first)
    expected = {"id": 1, **seeded_db[0]}

    # Act
    response = client.get("/artworks/1")

    # Assert
    assert response.status_code == 200
    assert response.json() == expected
```

Now write the rest. Use these names so it's easy to check your work:

1. **`test_list_artworks_empty`** - with **no** seed data, `GET /artworks/` returns `200` and an empty list.
2. **`test_get_seeded_artwork`** - the one above.
3. **`test_create_artwork`** - `POST` the sample artwork. Assert the status is `201`, the response has an `id` that is an `int`, and every other field matches what you sent.
4. **`test_create_artwork_is_saved`** - use `created_artwork`, then `GET` it by its `id` and assert you get the same thing back. (Test 3 proves the API *said* it saved it. This one proves it really did.)
5. **`test_update_artwork`** - use `created_artwork`, `PUT` the `updated_artwork` body to its URL, and assert the status is `200` and the response matches. Then `GET` it again and check that the change was **saved**, not just echoed back.
6. **`test_delete_artwork`** - use `created_artwork`, `DELETE` it, and assert the status is `204` and the body is empty (`response.content == b""`). Then `GET` it again and assert `404`.

> [!IMPORTANT]
> **Assert the result, not just the status code.** This test passes even if the update saved nothing:
> ```python
> response = client.put(f"/artworks/{artwork_id}", json=updated_artwork)
> assert response.status_code == 200
> ```
> For every test, ask yourself: *"If the code were broken, would this test fail?"* If the answer is no, the test isn't checking enough.

> [!TIP]
> `{"id": artwork_id, **updated_artwork}` builds a new dictionary with an `id` plus everything in `updated_artwork`. It's a quick way to write "the expected response".

## Part 5: Unhappy-Path Tests

Keep these in the **same file**, near the happy-path tests for the same endpoint. Test files are organized by *what* they test, not by pass/fail.

7. **`test_artwork_not_found`** - `GET`, `PUT`, and `DELETE` on `/artworks/9999` should all return `404` with the body `{"detail": "Artwork not found"}`. Write this as **one parametrized test** with three cases (see the example below).
8. **`test_non_integer_id`** - `GET /artworks/mona-lisa` returns `422`.
9. **`test_create_duplicate`** - use `created_artwork`, then `POST` the same `sample_artwork` again. Assert `409` and the exact `detail` message from `app/routers/artworks.py`.
10. **`test_create_duplicate_ignores_case`** - same idea, but change the title to all caps and the artist to all lowercase. It should still be a `409`.
11. **`test_update_into_duplicate`** - with `seeded_db`, try to `PUT` artwork 2 (Lady with an Ermine) so it has the Mona Lisa's title and artist. Assert `409`, then `GET` artwork 2 and assert it's still Lady with an Ermine.
12. **`test_update_same_title_and_artist_is_allowed`** - use `created_artwork` and `PUT` it back with the **same** title and artist but a different `museum`. This should be `200`, not `409`. An artwork can't be a duplicate of itself.

Here's how a parametrized test is put together, using test 7:

```python
import pytest


@pytest.mark.parametrize(
    "method, use_body",
    [
        ("get", False),
        ("put", True),
        ("delete", False),
    ],
    ids=["get", "put", "delete"],
)
def test_artwork_not_found(client, sample_artwork, method, use_body):
    kwargs = {"json": sample_artwork} if use_body else {}
    response = client.request(method, "/artworks/9999", **kwargs)
    assert response.status_code == 404
    assert response.json() == {"detail": "Artwork not found"}
```

pytest runs it three times and reports each one separately:

```
tests/test_artworks.py::test_artwork_not_found[get] PASSED
tests/test_artworks.py::test_artwork_not_found[put] PASSED
tests/test_artworks.py::test_artwork_not_found[delete] PASSED
```

> [!NOTE]
> Why does the `PUT` case need a body? Without one, FastAPI rejects the request with a `422` (missing body) **before** the router code ever looks up artwork 9999, and you'd never reach the `404`. Try it and see.

> [!NOTE]
> Last lab's sneaky one applies here too: FastAPI returns `{"detail": "Not Found"}` for any URL that has no route at all. Checking for `"Artwork not found"` proves the `404` came from the router's code, not from a typo in your URL.

## Part 6: Parametrize Everything Else

When several tests would differ only in their inputs, parametrize instead of copy-pasting. Write these four:

13. **`test_create_missing_field`** - remove one field at a time from `sample_artwork` and `POST` it. Every case should be `422`. Parametrize over all six field names. Also check *which* field the error is about:

    ```python
    assert response.json()["detail"][0]["loc"] == ["body", missing_field]
    ```

14. **`test_create_invalid_value`** - `POST` with one bad value at a time. At least these three cases, all `422`:
    - a `year` in the future (like `3000`)
    - a `year` that isn't a number (like `"nineteen-oh-seven"`)
    - an empty `title` (`""`)

15. **`test_pagination_counts`** - with `seeded_db`, send different `skip` / `limit` query parameters and check how many artworks come back. At least four cases, including `limit=0` and a `skip` past the end of the data. Use `client.get("/artworks/", params={"limit": 3})` to send query parameters.

16. **`test_pagination_invalid`** - at least two cases that should be `422` (look at the `Query(...)` limits in the router).

17. **`test_filter_by_artist`** - with `seeded_db`, filter with `?artist=...` and check the **titles** that come back, in order. At least three cases:
    - a full name (`"Claude Monet"`)
    - part of a name, in lowercase (`"monet"` or `"da vinci"`)
    - an artist who isn't in the data (no results)

> [!TIP]
> Use `ids=` to give each case a readable name, like `ids=["future-year", "year-not-int", "empty-title"]`. Without it, pytest names them `[field0-bad_value0]`, `[field1-bad_value1]`, and so on, which doesn't help much when one fails.

## Part 7: Would Your Tests Catch a Bug?

A test suite that passes is only useful if it **fails** when something breaks. Time to find out.

Below are five bugs. For each one:

1. Make the change in `app/routers/artworks.py`.
2. Run `pytest`.
3. Write down which test(s) failed.
4. **Undo the change** before trying the next one.

<div align="center">

| # | Bug | Change this... | ...to this |
| --- | --- | --- | --- |
| 1 | `POST` returns the wrong status | `status_code=status.HTTP_201_CREATED,` | `status_code=status.HTTP_200_OK,` |
| 2 | Duplicate check is case-sensitive | `func.lower(Artwork.title) == title.lower(),`<br>`func.lower(Artwork.artist) == artist.lower(),` | `Artwork.title == title,`<br>`Artwork.artist == artist,` |
| 3 | An artwork counts as a duplicate of itself | `if ignore_id is not None:` | `if False:` |
| 4 | `DELETE` doesn't delete | `db.delete(db_artwork)` | `pass` |
| 5 | Artist filter only matches the start of a name | `f"%{artist}%"` | `f"{artist}%"` |

</div>

Create a file called `bug_report.md` in the `lab6_starter` folder with a table like this, filled in:

```markdown
| Bug | Test(s) that failed |
| --- | --- |
| 1 | ... |
| 2 | ... |
| 3 | ... |
| 4 | ... |
| 5 | ... |
```

If **none** of your tests fail for a bug, that's a gap in your suite. Write a test that catches it, then add it to the table.

> [!IMPORTANT]
> Run `pytest` one last time when you're done to make sure everything passes. If something fails, you probably left one of the bugs in.

## Expected Output

When you're done, `pytest -v` should end with something like:

```
tests/test_artworks.py::test_filter_by_artist[exact] PASSED              [ 95%]
tests/test_artworks.py::test_filter_by_artist[lowercase-partial] PASSED  [ 97%]
tests/test_artworks.py::test_filter_by_artist[no-match] PASSED           [100%]

============================== 33 passed in 0.35s ==============================
```

Your exact number depends on how many cases you parametrize, but with tests 1 through 17 plus `test_addition`, you should have **at least 30 passing**, and **zero** failing.

Your `tests/` folder should look like this:

```
tests/
├── __init__.py
├── conftest.py
├── test_basics.py
└── test_artworks.py
```

And your tests should not have changed the real database. Start the server, visit `http://localhost:8000/artworks/?limit=100`, and you should still see the same 11 artworks.

## Submission

Commit and push your code to a **public** GitHub repository and submit the link to the Lab 6 drop box on D2L by the specified due date.

> [!TIP]
> Note that `.venv`, `.pytest_cache` and `__pycache__` are in a file named `.gitignore`. This means that when you push, none of the virtual enviornments or cached python files/folders will be pushed.