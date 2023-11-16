# Headers

```python
class Headers()
```

Manages HTTP request headers for various test scenarios.

The Headers class is designed to simplify the process of defining and using different sets of
headers for multiple test scenarios. It supports defining headers for successful requests (`ok`),
as well as headers expected to result in forbidden (`forbidden`) or unauthorized (`unauthorized`)
responses.

One of the key features is its ability to accept either a single dictionary (for testing a single
case) or a list of dictionaries (for testing multiple cases), providing a convenient way to test
various scenarios with minimal setup.

**Example**:

```python
from ninja_crud.testing.core.components import Headers

# Single case
single_headers = Headers(ok={"HTTP_AUTHORIZATION": "Bearer ok"})

# Multiple cases
multiple_headers = Headers(
    ok=[{"HTTP_AUTHORIZATION": "Bearer ok1"}, {"HTTP_AUTHORIZATION": "Bearer ok2"}],
    forbidden=[{"HTTP_AUTHORIZATION": "Bearer forbidden"}],
    unauthorized=[{}]
)
```

### \_\_init\_\_

```python
def __init__(ok: Union[dict, List[dict]],
             forbidden: Union[dict, List[dict], None] = None,
             unauthorized: Union[dict, List[dict], None] = None) -> None
```

Initializes the Headers instance, allowing for the specification of various header configurations.

**Arguments**:

- `ok` _Union[dict, List[dict]]_ - Headers for successful requests. Can be a single dictionary
  for one test case, or a list of dictionaries for multiple cases.
- `forbidden` _Union[dict, List[dict], None], optional_ - Headers expected to yield a 'forbidden'
  response. Accepts a single dictionary or a list of dictionaries. Defaults to `None`.
- `unauthorized` _Union[dict, List[dict], None], optional_ - Headers expected to yield an 'unauthorized'
  response. Like `ok` and `forbidden`, it accepts both a single dictionary or a list. Defaults to `None`.

