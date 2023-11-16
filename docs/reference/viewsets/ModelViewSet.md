# ModelViewSet

```python
class ModelViewSet()
```

A viewset offering CRUD operations for a Django model.

Subclasses should specify the Django model via the `model` class attribute. You
can then attach various views (subclasses of `AbstractModelView`) to the subclass to
define the CRUD behavior.

**Attributes**:

  - model (Type[Model]): The Django model class for CRUD operations.
  - default_input_schema (Optional[Type[Schema]], optional): The default schema to use for
  deserializing the request payload. Defaults to None.
  - default_output_schema (Optional[Type[Schema]], optional): The default schema to use for
  serializing the response payload. Defaults to None.
  
  Example Usage:
  1. Define your `ModelViewSet` and register its routes:
```python
# examples/views/department_views.py
from django.http import HttpRequest
from ninja import Router
from ninja_crud import views, viewsets

from examples.models import Department
from examples.schemas import DepartmentIn, DepartmentOut

router = Router()

class DepartmentViewSet(viewsets.ModelViewSet):
    model = Department

    list = views.ListModelView(output_schema=DepartmentOut)
    create = views.CreateModelView(input_schema=DepartmentIn, output_schema=DepartmentOut)
    retrieve = views.RetrieveModelView(output_schema=DepartmentOut)
    update = views.UpdateModelView(input_schema=DepartmentIn, output_schema=DepartmentOut)
    delete = views.DeleteModelView()

# The register_routes method must be called to register the routes with the router
DepartmentViewSet.register_routes(router)

# The router can then be used as normal
@router.get("/{name}", response=DepartmentOut)
def get_department_by_name(request: HttpRequest, name: str):
    return Department.objects.get(name=name)
```
  
  2. Include your router in your Ninja API configuration:
```python
# config/api.py
from ninja import NinjaAPI
from examples.views.department_views import router as department_router

api = NinjaAPI(...)
api.add_router("departments", department_router)
```

### \_\_init\_subclass\_\_

```python
def __init_subclass__(cls, **kwargs)
```

Special method in Python that is automatically called when a class is subclassed.

For `ModelViewSet` subclasses, this method validates the class attributes and binds
the views to the subclass. It should not be called directly.

### register\_routes

```python
@classmethod
def register_routes(cls, router: Router) -> None
```

Register the routes with the given Ninja Router.

This method should be called after all the views have been attached to the
ModelViewSet subclass.

**Arguments**:

- `router` _Router_ - The Ninja Router to register the routes with.

