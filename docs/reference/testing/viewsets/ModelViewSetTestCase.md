# ModelViewSetTestCase

```python
class ModelViewSetTestCase(django.test.TestCase)
```

A base class for testing `ModelViewSet` subclasses in Django.

Provides automated validation, binding, and test method registration for subclasses,
ensuring comprehensive and consistent testing of `ModelViewSet` instances.

**Attributes**:

- `model_viewset_class` _Type[ModelViewSet]_ - The ModelViewSet subclass to test.
- `base_path` _str_ - The base path for the model views.
  

**Example**:

  1. Define your `ModelViewSet` and register its routes:
```python
# examples/views/department_views.py
from ninja import Router
from ninja_crud import views, viewsets

from examples.models import Department
from examples.schemas import DepartmentIn, DepartmentOut

router = Router()

class DepartmentViewSet(viewsets.ModelViewSet):
    model = Department
    default_input_schema = DepartmentIn
    default_output_schema = DepartmentOut

    list_view = views.ListModelView()
    create_view = views.CreateModelView()
    retrieve_view = views.RetrieveModelView()
    update_view = views.UpdateModelView()
    delete_view = views.DeleteModelView()

DepartmentViewSet.register_routes(router)
```
  
  2. Include your router in your Ninja API configuration:
```python
# config/api.py
from ninja import NinjaAPI
from examples.views.department_views import router as department_router

api = NinjaAPI(urls_namespace="examples")
api.add_router("departments", department_router)
```
  
  3. Create your test class by subclassing `ModelViewSetTestCase`:
```python
# examples/tests/test_department_views.py
from ninja_crud.testing.core.components import PathParameters, Payloads
from ninja_crud.testing.views import (
    CreateModelViewTest,
    DeleteModelViewTest,
    ListModelViewTest,
    RetrieveModelViewTest,
    UpdateModelViewTest,
)
from ninja_crud.testing.viewsets import ModelViewSetTestCase

from examples.models import Department
from examples.views.department_views import DepartmentViewSet

class TestDepartmentViewSet(ModelViewSetTestCase):
    model_viewset_class = DepartmentViewSet
    base_path = "examples/departments"

    @classmethod
    def setUpTestData(cls):
        super().setUpTestData()
        cls.department_1 = Department.objects.create(title="department-1")
        cls.department_2 = Department.objects.create(title="department-2")

    def get_path_parameters(self):
        return PathParameters(ok={"id": self.department_1.id}, not_found={"id": 9999})

    payloads = Payloads(
        ok={"title": "department-3"},
        bad_request={"wrong_field": "wrong_value"},
        conflict={"title": "department-2"},
    )

    test_list_view = ListModelViewTest()
    test_create_view = CreateModelViewTest(payloads=payloads)
    test_retrieve_view = RetrieveModelViewTest(path_parameters=get_path_parameters)
    test_update_view = UpdateModelViewTest(path_parameters=get_path_parameters, payloads=payloads)
    test_delete_view = DeleteModelViewTest(path_parameters=get_path_parameters)
```
  

**Notes**:

  This class should not be instantiated directly. Instead, it should be subclassed.
  It utilizes the `__init_subclass__` method to perform automatic validation,
  binding of `AbstractModelViewTest` instances, and registration of test methods.

### \_\_init\_subclass\_\_

```python
def __init_subclass__(cls, **kwargs)
```

Special method in Python that is automatically called when a class is subclassed.

For `ModelViewSetTestCase` subclasses, this method is used to validate the class
attributes, bind the `AbstractModelViewTest` instances to the subclass and to
their corresponding model views, and register the test methods. It should not be
called directly.

