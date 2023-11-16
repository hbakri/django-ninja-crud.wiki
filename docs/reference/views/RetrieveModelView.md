# RetrieveModelView

```python
class RetrieveModelView(AbstractModelView)
```

A view class that handles retrieving a specific instance of a model.
It allows customization through a queryset getter and also supports decorators.

**Example**:

```python
from ninja_crud import views, viewsets

from examples.models import Department
from examples.schemas import DepartmentOut

class DepartmentViewSet(viewsets.ModelViewSet):
    model = Department

    # Usage: Retrieve a department by id
    # GET /departments/{id}/
    retrieve_department_view = views.RetrieveModelView(output_schema=DepartmentOut)
```

### \_\_init\_\_

```python
def __init__(output_schema: Optional[Type[Schema]] = None,
             queryset_getter: Optional[DetailQuerySetGetter] = None,
             path: Optional[str] = None,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the RetrieveModelView.

**Arguments**:

- `output_schema` _Optional[Type[Schema]], optional_ - The schema used to serialize the retrieved object.
  Defaults to None. If not provided, the `default_output_schema` of the `ModelViewSet` will be used.
- `queryset_getter` _Optional[DetailQuerySetGetter], optional_ - A function to customize the queryset used
  for retrieving the object. Defaults to None. Should have the signature (id: Any) -> QuerySet[Model].
  
  If not provided, the default manager of the `model` specified in the `ModelViewSet` will be used.
- `path` _Optional[str], optional_ - The path to use for the view. Defaults to "/{id}".
- `decorators` _Optional[List[Callable]], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _Optional[dict], optional_ - Additional arguments to pass to the router. Defaults to {}.

