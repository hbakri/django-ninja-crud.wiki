# DeleteModelView

```python
class DeleteModelView(AbstractModelView)
```

A view class that handles deleting a specific instance of a model.
It allows customization through pre- and post-delete hooks and also supports decorators.

**Example**:

```python
from ninja_crud.views import ModelViewSet, DeleteModelView
from example.models import Department, Employee
from example.schemas import DepartmentOut, EmployeeOut

class DepartmentViewSet(ModelViewSet):
    model_class = Department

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

- `pre_delete` _PreDeleteHook, optional_ - A function that is called before deleting the instance.
  Defaults to None.
  
  Should have the signature (request: HttpRequest, instance: Model) -> None.
  
  If not provided, the function will be a no-op.
- `post_delete` _PostDeleteHook, optional_ - A function that is called after deleting the instance.
  Defaults to None.
  
  Should have the signature (request: HttpRequest, id: Any, deleted_instance: Model) -> None.
  
  If not provided, the function will be a no-op.
- `path` _str, optional_ - The path to use for the view. Defaults to "/{id}".
- `decorators` _List[Callable], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _dict, optional_ - Additional arguments to pass to the router. Defaults to {}.

