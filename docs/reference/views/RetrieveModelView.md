# RetrieveModelView

```python
class RetrieveModelView(AbstractModelView)
```

A view class that handles retrieving a specific instance of a model.
It allows customization through a queryset getter and also supports decorators.

**Example**:

```python
from ninja_crud.views import ModelViewSet, RetrieveModelView
from example.models import Department
from example.schemas import DepartmentOut

class DepartmentViewSet(ModelViewSet):
    model_class = Department

    # Usage: Retrieve a department by id
    # GET /departments/{id}/
    retrieve = RetrieveModelView(output_schema=DepartmentOut)
```

### \_\_init\_\_

```python
def __init__(output_schema: Type[Schema],
             queryset_getter: Optional[DetailQuerySetGetter] = None,
             path: Optional[str] = None,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the RetrieveModelView.

**Arguments**:

- `output_schema` _Type[Schema]_ - The schema used to serialize the retrieved object.
- `queryset_getter` _DetailQuerySetGetter, optional_ - A function to customize the queryset used
  for retrieving the object. Defaults to None. Should have the signature (id: Any) -> QuerySet[Model].
  
  If not provided, the default manager of the `model_class` specified in the
  `ModelViewSet` will be used.
- `path` _str, optional_ - The path to use for the view. Defaults to "/{id}".
- `decorators` _List[Callable], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _dict, optional_ - Additional arguments to pass to the router. Defaults to {}.

