# UpdateModelView

```python
class UpdateModelView(AbstractModelView)
```

A view class that handles updating a specific instance of a model.
It allows customization through pre- and post-save hooks and also supports decorators.

**Example**:

```python
from ninja_crud import views, viewsets

from examples.models import Department
from examples.schemas import DepartmentIn, DepartmentOut

class DepartmentViewSet(viewsets.ModelViewSet):
    model = Department

    # Usage: Update a department by id
    # PUT /departments/{id}/
    update_department_view = views.UpdateModelView(input_schema=DepartmentIn, output_schema=DepartmentOut)
```

### \_\_init\_\_

```python
def __init__(input_schema: Optional[Type[Schema]] = None,
             output_schema: Optional[Type[Schema]] = None,
             pre_save: Optional[UpdateSaveHook] = None,
             post_save: Optional[UpdateSaveHook] = None,
             method: HTTPMethod = HTTPMethod.PUT,
             path: Optional[str] = None,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the UpdateModelView.

**Arguments**:

- `input_schema` _Optional[Type[Schema]], optional_ - The schema used to deserialize the payload.
  Defaults to None. If not provided, the `default_input_schema` of the `ModelViewSet` will be used.
- `output_schema` _Optional[Type[Schema]], optional_ - The schema used to serialize the updated instance.
  Defaults to None. If not provided, the `default_output_schema` of the `ModelViewSet` will be used.
- `pre_save` _Optional[UpdateSaveHook], optional_ - A function that is called before saving the instance.
  Defaults to None.
  
  The function should have the signature:
  - (request: HttpRequest, old_instance: Model, new_instance: Model) -> None
  
  If not provided, the function will be a no-op.
- `post_save` _Optional[UpdateSaveHook], optional_ - A function that is called after saving the instance.
  Defaults to None.
  
  The function should have the signature:
  - (request: HttpRequest, old_instance: Model, new_instance: Model) -> None
  
  If not provided, the function will be a no-op.
- `method` _HTTPMethod, optional_ - The HTTP method for the view. Defaults to HTTPMethod.PUT.
- `path` _Optional[str], optional_ - The path to use for the view. Defaults to "/{id}".
- `decorators` _Optional[List[Callable]], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _Optional[dict], optional_ - Additional arguments to pass to the router. Defaults to {}.

