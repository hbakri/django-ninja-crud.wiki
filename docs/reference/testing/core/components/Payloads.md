# Payloads

```python
class Payloads()
```

Manages HTTP request payloads for various test scenarios.

The Payloads class is designed to simplify the process of defining and using different sets of
payloads for multiple test scenarios. It supports defining payloads for successful requests (`ok`),
as well as payloads expected to result in bad request (`bad_request`) or conflict (`conflict`)
responses.

One of the key features is its ability to accept either a single dictionary (for testing a single
case) or a list of dictionaries (for testing multiple cases), providing a convenient way to test
various scenarios with minimal setup.

**Example**:

```python
from ninja_crud.testing.core.components import Payloads

# Single case
single_payloads = Payloads(ok={"name": "ok"})

# Multiple cases
multiple_payloads = Payloads(
    ok=[{"name": "ok1"}, {"name": "ok2"}],
    bad_request=[{"name": "bad_request"}],
    conflict=[{"name": "conflict"}]
)
```

### \_\_init\_\_

```python
def __init__(ok: Union[dict, List[dict]],
             bad_request: Union[dict, List[dict], None] = None,
             conflict: Union[dict, List[dict], None] = None) -> None
```

Initializes the Payloads instance, allowing for the specification of various payload configurations.

**Arguments**:

- `ok` _Union[dict, List[dict]]_ - Payloads for successful requests. Can be a single dictionary
  for one test case, or a list of dictionaries for multiple cases.
- `bad_request` _Union[dict, List[dict], None], optional_ - Payloads expected to yield a 'bad request'
  response. Accepts a single dictionary or a list of dictionaries. Defaults to `None`.
- `conflict` _Union[dict, List[dict], None], optional_ - Payloads expected to yield a 'conflict'
  response. Like `ok` and `bad_request`, it accepts both a single dictionary or a list.
  Defaults to `None`.

