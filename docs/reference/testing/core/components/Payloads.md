# Payloads

```python
class Payloads()
```

This class is used to manage payloads used in HTTP requests.

This class allows you to define sets of payloads for different test scenarios. Specifically,
it enables you to set up payloads that should result in successful requests ('ok'), payloads
that should result in 'bad request' responses, and payloads that should result in 'conflict'
responses.

**Example**:

  >>> from ninja_crud.testing.core.components import Payloads
  >>> payloads = Payloads(
  ...     ok=[{"name": "item 1"}, {"name": "item 2"}],
  ...     bad_request=[{"name": ""}],
  ...     conflict=[{"name": "existing item"}],
  ... )
  >>> payloads.ok
- `[{'name'` - 'item 1'}, {'name': 'item 2'}]
  >>> payloads.bad_request
- `[{'name'` - ''}]
  >>> payloads.conflict
- `[{'name'` - 'existing item'}]

