# AbstractModelView

```python
class AbstractModelView(ABC)
```

An abstract base class for all model views.

Subclasses must implement the `register_route` method.

### \_\_init\_\_

```python
def __init__(method: HTTPMethod,
             path: str,
             detail: bool,
             decorators: Optional[List[Callable]] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the AbstractModelView with the given decorators and optional router keyword arguments.

**Arguments**:

- `method` _HTTPMethod_ - The HTTP method for the view.
- `path` _str_ - The path to use for the view.
- `detail` _bool_ - Whether the view is for a detail or collection route.
- `decorators` _Optional[List[Callable]], optional_ - A list of decorators to apply to the view. Defaults to [].
- `router_kwargs` _Optional[dict], optional_ - Additional arguments to pass to the router. Defaults to {}.

### register\_route

```python
@abstractmethod
def register_route(router: Router, model_class: Type[Model]) -> None
```

Abstract method to register the view's route with the given router and model class.

**Arguments**:

- `router` _Router_ - The router to register the route with.
- `model_class` _Type[Model]_ - The Django model class for which the route should be created.
  

**Raises**:

- `NotImplementedError` - This method must be implemented by a subclass.
  

**Notes**:

  This method should be called by the `register_routes` method of the `ModelViewSet` subclass.
  It should not be called directly.

