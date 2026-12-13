# Pydantic Learning Guide

This guide explains how to learn Pydantic step by step using the examples in `main.ipynb`.

## 1. Set Up the Project

1. Open the project in VS Code.
2. Confirm that Python 3.10 or a newer version is available.
3. Install the project dependencies:

   ```powershell
   uv sync
   ```

4. Open `main.ipynb`.
5. Select the `pydantic-python` kernel.

## Using uv

`uv` is a Python package and project manager. This project uses it to create the
virtual environment, install dependencies, and keep dependency versions
consistent.

### Install uv on Windows

Choose one installation method in PowerShell:

**Using WinGet:**

```powershell
winget install --id=astral-sh.uv -e
```

**Using the official PowerShell installer:**

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

After installation, close and reopen the terminal, then verify it:

```powershell
uv --version
```

### Why use uv?

- Installs Python packages and project dependencies quickly.
- Creates and manages the project's virtual environment.
- Uses `uv.lock` to keep installed dependency versions reproducible.
- Reads project requirements from `pyproject.toml`.
- Runs tools and scripts inside the project environment without requiring
  manual activation.

### Common project operations

Run these commands from the project directory:

| Command | Purpose |
| --- | --- |
| `uv sync` | Create `.venv` if needed and install the dependencies recorded for this project. |
| `uv add package-name` | Add a dependency to `pyproject.toml` and update the lock file. |
| `uv remove package-name` | Remove a dependency and update the lock file. |
| `uv run python script.py` | Run a Python script using the project environment. |
| `uv run jupyter notebook` | Start Jupyter using the project environment (if Jupyter is installed there). |
| `uv tree` | Show the project's dependency tree. |
| `uv lock` | Update or validate the lock file without installing packages. |

For example, to add Jupyter to this project and start it:

```powershell
uv add jupyter
uv run jupyter notebook
```

Commit `pyproject.toml` and `uv.lock` with project changes so other developers
can install the same dependency versions using `uv sync`.

## 2. Import Pydantic

Start by importing `BaseModel`:

```python
from pydantic import BaseModel
```

`BaseModel` is the base class used to create validated data models.

## 3. Create a Basic Model

Create a `User` model with required fields and a default value:

```python
class User(BaseModel):
    id: int
    name: str
    email: str
    is_active: bool = True
```

Create a user instance:

```python
u = User(id=1, name="John Doe", email="john.doe@example.com")
```

Check the generated model and the field type:

```python
print(u)
print(type(u.id))
```

`id` should be an integer and `is_active` should use the default value `True`.

## 4. Convert a Model to a Dictionary

Use `model_dump()` to convert the Pydantic model into a plain dictionary:

```python
print(u.model_dump())
```

Expected result:

```python
{'id': 1, 'name': 'John Doe', 'email': 'john.doe@example.com', 'is_active': True}
```

## 5. Handle Validation Errors

Import `ValidationError`:

```python
from pydantic import ValidationError
```

Create a `Product` model:

```python
class Product(BaseModel):
    id: int
    name: str
    in_stock: bool
```

Wrap model creation in `try` and `except`:

```python
try:
    p = Product(id="AI", name="Widget", in_stock="yes")
except ValidationError as e:
    print(e)
```

Review the error details. Pydantic reports the field that failed, the invalid input, and the validation rule that was not satisfied.

## 6. Add Field Constraints

Import `Field`:

```python
from pydantic import Field
```

Create a sign-up model with string and number constraints:

```python
class SignUp(BaseModel):
    username: str = Field(min_length=3, max_length=12)
    age: int = Field(ge=18, le=60)
    score: float = Field(default=0.0, ge=0, le=100)
```

- `min_length=3` requires at least 3 characters.
- `max_length=12` allows at most 12 characters.
- `ge=18` means greater than or equal to 18.
- `le=60` means less than or equal to 60.
- `ge=0` and `le=100` keep `score` between 0 and 100.

Test invalid values:

```python
try:
    s = SignUp(username="ai", age=10, score=150)
except ValidationError as e:
    print(e)
```

Pydantic should report three validation errors:

1. The username is too short.
2. The age is below 18.
3. The score is above 100.

## 7. Create a Nested Model

Create an address model:

```python
class Address(BaseModel):
    city: str
    pincode: int
```

Use `Address` inside a `Customer` model:

```python
class Customer(BaseModel):
    name: str
    address: Address
```

Pass nested dictionary data:

```python
payload = {
    "name": "John Doe",
    "address": {
        "city": "New York",
        "pincode": 10001
    }
}
```

Create the customer:

```python
c = Customer(**payload)
print(c)
```

## 8. Access Nested Fields

Read fields from the nested model:

```python
print(c.address.city, type(c.address.pincode))
```

Expected output:

```text
New York <class 'int'>
```

This confirms that Pydantic created an `Address` object and converted the postal code into an integer.

## 9. Practice Checklist

Complete each step in `main.ipynb`:

- [ ] Import `BaseModel`.
- [ ] Create the `User` model.
- [ ] Instantiate `User` and inspect its fields.
- [ ] Print `u.id` and confirm its type.
- [ ] Convert `u` to a dictionary with `model_dump()`.
- [ ] Import `ValidationError`.
- [ ] Create the `Product` model.
- [ ] Catch an invalid `Product` with `try` and `except`.
- [ ] Import `Field`.
- [ ] Create `SignUp` with length and range constraints.
- [ ] Test invalid username, age, and score values.
- [ ] Create the `Address` and `Customer` models.
- [ ] Pass nested dictionary data using `Customer(**payload)`.
- [ ] Access `c.address.city`.
- [ ] Confirm that `c.address.pincode` is an integer.
