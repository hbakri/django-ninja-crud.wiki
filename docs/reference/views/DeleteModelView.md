# DeleteModelView

```python
class DeleteModelView(AbstractModelView)
```

A view class that handles deleting a specific instance of a model.
It allows customization through pre- and post-delete hooks and also supports decorators.

**Example**:

```python
from ninja_crud.views import ModelViewSet, DeleteModelView
from examples.models import Department, Employee
from examples.schemas import DepartmentOut, EmployeeOut

class DepartmentViewSet(ModelViewSet):
    model = Department

    # Usage: Delete a department by id
    # DELETE /departments/{id}/
    delete = DeleteModelView(output_schema=DepartmentOut)
```

### \_\_init\_\_

```python
def __init__(pre_delete: Optional[PreDeleteHook] = None,
             post_delete: Optional[PostDeleteHook] = None,
             path: Optional[str] = None,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the DeleteModelView.

**Arguments**:

- `pre_delete` _Optional[PreDeleteHook], optional_ - A function that is called before deleting the instance.
  Defaults to None.
  
  Should have the signature (request: HttpRequest, instance: Model) -> None.
  
  If not provided, the function will be a no-op.
- `post_delete` _Optional[PostDeleteHook], optional_ - A function that is called after deleting the instance.
  Defaults to None.
  
  Should have the signature (request: HttpRequest, id: Any, deleted_instance: Model) -> None.
  
  If not provided, the function will be a no-op.
- `path` _Optional[str], optional_ - The path to use for the view. Defaults to "/{id}".
- `decorators` _Optional[List[Callable]], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _Optional[dict], optional_ - Additional arguments to pass to the router. Defaults to {}.

