+++
title = "100% code coverage"
date = 2025-07-20
updated = 2026-12-23
+++

People often say 100% code coverage is possible, just way too time-consuming, so most projects compromise at 80-90%.

That is only true when the source code is messy.

On new projects, I now aim for 100% code coverage by default. It does not take extra time. Instead, it cuts down bugs and forces the codebase to stay clean enough that any new teammate can read it without getting lost. Here is a simplified Python example showing how that works.

---

## Why 100% feels painful on tangled code

Most real apps talk to external services. Take a simple app that does three things:

1. Fetch a user's posts from a REST API.
2. Convert the raw response into internal data models.
3. Filter posts by a keyword.

Written in one place, it looks simple enough:

```python
# complex_find.py
from dataclasses import dataclass

import requests


@dataclass(frozen=True)
class Post:
    id: int
    title: str
    body: str


def find_posts_with_keyword(user_id: int, keyword: str) -> list[Post]:
    # Get a list of posts with REST API
    base_url = "https://jsonplaceholder.typicode.com/posts"
    params: dict[str, int] = {"userId": user_id}
    response = requests.get(base_url, params)
    try:
        response.raise_for_status()
    except requests.HTTPError as e:
        raise RuntimeError(f"Failed to call API with params: {params}") from e

    # Filter posts with the keyword
    data_list = response.json()
    posts: list[Post] = []
    for data in data_list:
        if "id" not in data or "title" not in data or "body" not in data:
            raise ValueError(f"API data should contain 'id', 'title' and 'body': {data}")

        try:
            id = int(data["id"])
        except ValueError as e:
            raise ValueError(f"API data 'id' should be integer but got: {data['id']}") from e

        title = data["title"].strip()
        body = data["body"].strip()
        if keyword in title.lower() or keyword in body.lower():
            posts.append(Post(id=id, title=title, body=body))

    return posts
```

Now try hitting 100% code coverage on it:

```python
# tests/test_complex_find.py
import pytest
import requests
from pytest_mock import MockerFixture

from complex_find import find_posts_with_keyword


def test_find_posts_with_keyword() -> None:
    posts = find_posts_with_keyword(3, "quia")

    assert len(posts) == 5
    for post in posts:
        assert "quia" in post.title or "quia" in post.body


def test_find_posts_with_keyword_when_request_fails(mocker: MockerFixture) -> None:
    mock_response = mocker.create_autospec(requests.Response)
    mock_response.raise_for_status.side_effect = requests.HTTPError("fake error")
    mocker.patch.object(requests, "get", return_value=mock_response)

    with pytest.raises(RuntimeError, match="Failed to call API with params:"):
        find_posts_with_keyword(3, "quia")


def test_find_posts_with_keyword_when_required_fields_are_missing(
    mocker: MockerFixture,
) -> None:
    fake_data: list[dict[str, int]] = [{"id": 1}]

    mock_response = mocker.create_autospec(requests.Response)
    mock_response.json.return_value = fake_data
    mocker.patch.object(requests, "get", return_value=mock_response)

    with pytest.raises(
        ValueError, match="API data should contain 'id', 'title' and 'body':"
    ):
        find_posts_with_keyword(3, "quia")


def test_find_posts_with_keyword_when_id_is_not_integer(
    mocker: MockerFixture,
) -> None:
    fake_data: list[dict[str, str]] = [
        {"id": "x", "title": "some title", "body": "some body"}
    ]

    mock_response = mocker.create_autospec(requests.Response)
    mock_response.json.return_value = fake_data
    mocker.patch.object(requests, "get", return_value=mock_response)

    with pytest.raises(
        ValueError, match="API data 'id' should be integer but got: x"
    ):
        find_posts_with_keyword(3, "quia")
```

This hurts for two reasons:

1. **Slow and flaky CI.** Calling a real REST API makes tests slow and brittle. Every extra test slows down the pipeline and adds another chance for CI to fail because of the network.
2. **Mocking everywhere.** Reaching each error branch requires setting up mocks around `requests.get`.

So teams give up and settle for 90%. Notice the real problem though: we spent 3 test cases on error handling and only 1 test case on the actual business logic. Even without a 100% coverage target, developers will hesitate to add tests for important logic because they are testing a complex system.

---

## The fix: split by concern

Across many projects, the simplest way to make 100% coverage painless is the classic Clean Code rule:

> Split the code into smaller pieces.

Knowing _how_ to split a system is the real challenge. Similar to Clean Architecture, I usually split along boundaries like:

- **Stability:** The REST API is flaky, while core logic is stable.
- **Rate of change:** Business rules change often with user requests, while data parsing rarely moves.
- **Responsibility:** Fetching data and validating data are two different jobs.

In practice, you also end up splitting files for pragmatic reasons:

- Isolating an experimental feature as a beta toggle when you are unsure if users will keep it.
- Wrapping a third-party library that your linter hates into its own file with linter rules disabled.
- Extracting a suspected performance bottleneck so you can benchmark and test it in isolation.

So, it's definitely case by case and influenced heavily by team culture or members.

For the example above, I would split it into three modules:

1. REST API (`api_client.py`)
2. Data validation (`internal/validate.py`)
3. Application logic (`search.py`)

```python
# api_client.py
import requests

from internal.validate import to_posts
from models.post import Post


def find_posts(user_id: int) -> list[Post]:
    base_url = "[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)"
    params: dict[str, int] = {"userId": user_id}

    response = requests.get(base_url, params)
    try:
        response.raise_for_status()
    except requests.HTTPError as e:
        raise RuntimeError(f"Failed to call API with params: {params}") from e

    data_list = response.json()
    return to_posts(data_list)
```

```python
# internal/validate.py
from typing import Any

from models.post import Post


def to_posts(data_list: Any) -> list[Post]:
    posts: list[Post] = []
    for data in data_list:
        if "id" not in data or "title" not in data or "body" not in data:
            raise ValueError(
                f"API data should contain 'id', 'title' and 'body': {data}"
            )

        try:
            id = int(data["id"])
        except ValueError as e:
            raise ValueError(
                f"API data 'id' should be integer but got: {data['id']}"
            ) from e

        title = data["title"].strip()
        body = data["body"].strip()
        posts.append(Post(id=id, title=title, body=body))
    return posts
```

```python
# search.py
from models.post import Post


def find_posts_by_keyword(posts: list[Post], keyword: str) -> list[Post]:
    return list(
        filter(lambda x: keyword in x.title.lower() or keyword in x.body.lower(), posts)
    )
```

Before refactoring, I did not even realize how much mixing data validation with application logic hurt maintainability. If I only wanted to tweak validation later, I would have had to update application logic tests too.

Once split, the core application logic (`search.py`) stands out clearly. The REST API and validation layers are secondary details that only exist to adapt external data.

---

## Hitting 100% coverage is easy now

Now we just write straightforward **unit tests** for each source file:

```python
# tests/unit/test_api_client.py
import pytest
import requests
from pytest_mock import MockerFixture

from api_client import find_posts


def test_find_posts_with_successful_response(mocker: MockerFixture) -> None:
    mock_response = mocker.create_autospec(requests.Response)
    mock_response.json.return_value = [
        {"id": "1", "title": "some title", "body": "some body"}
    ]
    mocker.patch.object(requests, "get", return_value=mock_response)

    posts = find_posts(3)
    assert len(posts) > 0


def test_find_posts_with_failed_response(mocker: MockerFixture) -> None:
    mock_response = mocker.create_autospec(requests.Response)
    mock_response.raise_for_status.side_effect = requests.HTTPError("fake error")
    mocker.patch.object(requests, "get", return_value=mock_response)

    with pytest.raises(RuntimeError, match="Failed to call API with params:"):
        find_posts(3)
```

```python
# tests/unit/internal/test_validate.py
import pytest

from internal.validate import to_posts
from models.post import Post


def test_to_posts_with_valid_data() -> None:
    data_list: list[dict[str, int | str]] = [
        {"id": 1, "title": "some title", "body": "some body"}
    ]
    posts = to_posts(data_list)
    assert posts == [Post(id=1, title="some title", body="some body")]


def test_to_posts_with_missing_fields() -> None:
    data_list: list[dict[str, int | str]] = [{"id": 1, "body": "some body"}]
    with pytest.raises(
        ValueError, match="API data should contain 'id', 'title' and 'body':"
    ):
        to_posts(data_list)


def test_to_posts_with_wrong_id_type() -> None:
    data_list: list[dict[str, int | str]] = [
        {"id": "x", "title": "some title", "body": "some body"}
    ]
    with pytest.raises(ValueError, match="API data 'id' should be integer but got: x"):
        to_posts(data_list)
```

```python
# tests/unit/test_search.py
from models.post import Post
from search import find_posts_by_keyword


def test_find_posts_by_keyword_when_keyword_in_title_and_body() -> None:
    posts: list[Post] = [
        Post(id=1, title="some quia", body="quia some"),
        Post(id=2, title="something else", body="something else"),
    ]
    found_posts = find_posts_by_keyword(posts, "quia")

    assert found_posts == [posts[0]]


def test_find_posts_by_keyword_when_keyword_in_title_only() -> None:
    posts: list[Post] = [
        Post(id=1, title="some quia", body="x"),
        Post(id=2, title="something else", body="something else"),
    ]
    found_posts = find_posts_by_keyword(posts, "quia")

    assert found_posts == [posts[0]]


def test_find_posts_by_keyword_when_keyword_not_found() -> None:
    posts: list[Post] = [
        Post(id=1, title="x", body="x"),
        Post(id=2, title="something else", body="something else"),
    ]
    found_posts = find_posts_by_keyword(posts, "quia")

    assert found_posts == []
```

There is more code overall, but we can finally test the core search logic properly. Every test file is focused and easy to edit, and since the REST API is mocked in unit tests, the suite runs fast and never flakes.

We still want to verify the real REST API works, so we add a small **integration test**:

```python
# tests/integration/test_app.py
from api_client import find_posts
from search import find_posts_by_keyword


def test_app() -> None:
    posts = find_posts(3)
    filtered_posts = find_posts_by_keyword(posts, "minus")

    assert len(filtered_posts) == 1
    assert "minus" not in filtered_posts[0].title
    assert "minus" in filtered_posts[0].body
```

We would keep integration tests thin as their job is just to verify the real API integration works, not to re-test every failure path.

---

## Splitting small != tiny functions

Splitting code means isolating a **single concern**, not forcing every function to be 10 lines long. The REST API function only talks to the API, and the validator only validates.

If a function handles 100 rules within the same domain, it will naturally be at least 100 lines long. There is no reason to chop it into arbitrary tiny functions just to keep line counts down.

---

## 100% coverage != testing every single file

The goal is 100% on code that matters and 0% on code that does not.

On important code, any uncovered line that can execute in production is a hidden bug waiting to happen, no matter how rare. On the other hand, plenty of files should simply be excluded from your coverage tool:

- Pure interfaces (like a file containing only Python `Protocol` definitions).
- Generated files from third-party tools (like Qt's `moc`).
- Short-lived experimental features that change constantly.

---

## Best practices show up on their own

When you push for 100% coverage by splitting concerns, good habits happen automatically:

| Principle                            | How 100% coverage enforces it                                                                               |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **SRP** (Single Responsibility)      | Most files end up with 1-5 focused functions doing one job.                                                 |
| **DRY** (Don't Repeat Yourself)      | Shared logic naturally gets pulled into its own module when splitting files.                                |
| **KISS** (Keep It Simple)            | Descriptive function names replace the need for explanatory comments.                                       |
| **YAGNI** (You Aren't Gonna Need It) | Having to write a unit test for every "just in case" branch makes you delete what you do not actually need. |

---

## Takeaway

Modern projects are a mix of integrations and business logic. Splitting them by concern on a case-by-case basis gets you most of the way to 100% code coverage.

Treating 100% coverage as a design constraint forces you to rethink your architecture early, makes tests easy to write, and pays off every time you come back to maintain the code.
