# PartialUpdateModelView

```python
class PartialUpdateModelView(UpdateModelView)
```

A view class that handles partially updating instances of a model.
It allows customization through pre- and post-save hooks and also supports decorators.

**Example**:

```python
from ninja_crud.views import ModelViewSet, PartialUpdateModelView
from example.models import Department
from example.schemas import DepartmentIn, DepartmentOut

class DepartmentViewSet(ModelViewSet):
    model_class = Department

    # Usage: Partially update a department by id
    # PATCH /departments/{id}/
    partial_update = PartialUpdateModelView(input_schema=DepartmentIn, output_schema=DepartmentOut)
```

### \_\_init\_\_

```python
def __init__(input_schema: Type[Schema],
             output_schema: Type[Schema],
             pre_save: UpdateSaveHook = None,
             post_save: UpdateSaveHook = None,
             decorators: List[Callable] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the PartialUpdateModelView.
All fields in the input schema are made optional, allowing clients to submit only
the fields they want to update.

**Arguments**:

- `input_schema` _Type[Schema]_ - The schema used to deserialize the payload.
- `output_schema` _Type[Schema]_ - The schema used to serialize the updated instance.
- `pre_save` _UpdateSaveHook, optional_ - A function that is called before saving the instance. Defaults to None.
  
  The function should have the signature:
  - (request: HttpRequest, old_instance: Model, new_instance: Model) -> None
  
  If not provided, the function will be a no-op.
- `post_save` _UpdateSaveHook, optional_ - A function that is called after saving the instance. Defaults to None.
  
  The function should have the signature:
  - (request: HttpRequest, old_instance: Model, new_instance: Model) -> None
  
  If not provided, the function will be a no-op.
- `decorators` _List[Callable], optional_ - A list of decorators to apply to the view. Defaults to None.
- `router_kwargs` _dict, optional_ - Additional arguments to pass to the router. Defaults to None.

