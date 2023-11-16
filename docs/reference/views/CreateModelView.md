# CreateModelView

```python
class CreateModelView(AbstractModelView)
```

A view class that handles creating instances of a model.
It allows customization through an model factory, pre- and post-save hooks,
and also supports decorators.

**Example**:

```python
from ninja_crud import views, viewsets

from examples.models import Department, Employee
from examples.schemas import DepartmentIn, DepartmentOut, EmployeeIn, EmployeeOut

class DepartmentViewSet(viewsets.ModelViewSet):
    model = Department

    # Basic usage: Create a department
    # POST /departments/
    create_department_view = views.CreateModelView(
        input_schema=DepartmentIn,
        output_schema=DepartmentOut
    )

    # Advanced usage: Create an employee for a specific department
    # POST /departments/{id}/employees/
    create_employee_view = views.CreateModelView(
        detail=True,
        model_factory=lambda id: Employee(department_id=id),
        input_schema=EmployeeIn,
        output_schema=EmployeeOut,
    )
```

### \_\_init\_\_

```python
def __init__(input_schema: Optional[Type[Schema]] = None,
             output_schema: Optional[Type[Schema]] = None,
             detail: bool = False,
             model_factory: Union[DetailModelFactory, CollectionModelFactory,
                                  None] = None,
             pre_save: Union[CreateDetailSaveHook, CreateCollectionSaveHook,
                             None] = None,
             post_save: Union[CreateDetailSaveHook, CreateCollectionSaveHook,
                              None] = None,
             path: Optional[str] = None,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the CreateModelView.

**Arguments**:

- `input_schema` _Optional[Type[Schema]], optional_ - The schema used to deserialize the payload.
  Defaults to None. If not provided, the `default_input_schema` of the `ModelViewSet` will be used.
- `output_schema` _Optional[Type[Schema]], optional_ - The schema used to serialize the created instance.
  Defaults to None. If not provided, the `default_output_schema` of the `ModelViewSet` will be used.
- `detail` _bool, optional_ - Whether the view is a detail or collection view. Defaults to False.
  
  If set to True, `model_factory` must be provided.
- `model_factory` _Union[DetailModelFactory, CollectionModelFactory, None], optional_ - A function
  that returns a new instance of a model. Defaults to None.
  
  The function should have one of the following signatures:
  - For `detail=False`: () -> Model
  - For `detail=True`: (id: Any) -> Model
  
  If not provided, the `model` specified in the `ModelViewSet` will be used.
- `pre_save` _Union[CreateDetailSaveHook, CreateCollectionSaveHook, None], optional_ - A function that
  is called before saving the instance. Defaults to None.
  
  The function should have one of the following signatures:
  - For `detail=False`: (request: HttpRequest, instance: Model) -> None
  - For `detail=True`: (request: HttpRequest, id: Any, instance: Model) -> None
  
  If not provided, the function will be a no-op.
- `post_save` _Union[CreateDetailSaveHook, CreateCollectionSaveHook, None], optional_ - A function that
  is called after saving the instance. Defaults to None.
  
  The function should have one of the following signatures:
  - For `detail=False`: (request: HttpRequest, instance: Model) -> None
  - For `detail=True`: (request: HttpRequest, id: Any, instance: Model) -> None
  
  If not provided, the function will be a no-op.
- `path` _Optional[str], optional_ - The path to use for the view. Defaults to:
  - For `detail=False`: "/"
  - For `detail=True`: "/{id}/{related_model_name_plural_to_snake_case}/"
  
  Where `related_model_name_plural_to_snake_case` refers to the plural form of the related model's name,
  converted to snake_case. For example, for a related model "ItemDetail", the path might look like
  "/{id}/item_details/". This format is particularly useful when querying related entities or
  sub-resources of a main resource.
- `decorators` _Optional[List[Callable]], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _Optional[dict], optional_ - Additional arguments to pass to the router. Defaults to {}.

