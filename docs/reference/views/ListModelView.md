# ListModelView

```python
class ListModelView(AbstractModelView)
```

A view class that handles listing instances of a model.
It allows customization through a queryset getter and also supports decorators.

**Example**:

```python
from ninja_crud import views, viewsets

from examples.models import Department, Employee
from examples.schemas import DepartmentOut, EmployeeOut

class DepartmentViewSet(viewsets.ModelViewSet):
    model = Department

    # Basic usage: List all departments
    # GET /departments/
    list_departments_view = views.ListModelView(output_schema=DepartmentOut)

    # Advanced usage: List employees of a specific department
    # GET /departments/{id}/employees/
    list_employees_view = views.ListModelView(
        detail=True,
        queryset_getter=lambda id: Employee.objects.filter(department_id=id),
        output_schema=EmployeeOut,
    )
```

### \_\_init\_\_

```python
def __init__(output_schema: Optional[Type[Schema]] = None,
             filter_schema: Optional[Type[FilterSchema]] = None,
             detail: bool = False,
             queryset_getter: Union[DetailQuerySetGetter,
                                    CollectionQuerySetGetter, None] = None,
             pagination_class: Optional[
                 Type[PaginationBase]] = LimitOffsetPagination,
             path: Optional[str] = None,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the ListModelView.

**Arguments**:

- `output_schema` _Optional[Type[Schema]], optional_ - The schema used to serialize the retrieved objects.
  Defaults to None. If not provided, the `default_output_schema` of the `ModelViewSet` will be used.
- `filter_schema` _Optional[Type[FilterSchema]], optional_ - The schema used to validate the filters.
- `detail` _bool, optional_ - Whether the view is a detail or collection view. Defaults to False.
  
  If set to True, `queryset_getter` must be provided.
- `queryset_getter` _Union[DetailQuerySetGetter, CollectionQuerySetGetter, None], optional_ - A
  function to customize the queryset used for retrieving the objects. Defaults to None.
  The function should have one of the following signatures:
  - For `detail=False`: () -> QuerySet[Model]
  - For `detail=True`: (id: Any) -> QuerySet[Model]
  
  If not provided, the default manager of the `model` specified in the `ModelViewSet` will be used.
- `pagination_class` _Optional[Type[PaginationBase]], optional_ - The pagination class to use for the view.
  Defaults to LimitOffsetPagination.
- `path` _Optional[str], optional_ - The path to use for the view. Defaults to:
  - For `detail=False`: "/"
  - For `detail=True`: "/{id}/{related_model_name_plural_to_snake_case}/"
  
  Where `related_model_name_plural_to_snake_case` refers to the plural form of the related model's name,
  converted to snake_case. For example, for a related model "ItemDetail", the path might look like
  "/{id}/item_details/".
- `decorators` _Optional[List[Callable]], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _Optional[dict], optional_ - Additional arguments to pass to the router. Defaults to {}.

