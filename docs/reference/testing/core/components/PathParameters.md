# PathParameters

```python
class PathParameters()
```

This class is used to manage path parameters used in HTTP requests.

This class allows you to define sets of path parameters for different test scenarios. Specifically,
it enables you to set up parameters that should result in successful requests ('ok') and parameters
that should result in 'not found' responses.

**Example**:

```python
from ninja_crud.testing.core.components import PathParameters

path_parameters = PathParameters(
    ok=[{"id": 1}, {"id": 2}],
    not_found=[{"id": 3}, {"id": 4}],
)
```

