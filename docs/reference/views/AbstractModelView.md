# AbstractModelView

```python
class AbstractModelView(ABC)
```

An abstract base class for all model views.

Subclasses must implement the register_route and get_path methods.

### \_\_init\_\_

```python
def __init__(decorators: List[Callable] = None,
             router_kwargs: Optional[dict] = None) -> None
```

Initializes the AbstractModelView with the given decorators and optional router keyword arguments.

**Arguments**:

- `decorators` _List[Callable], optional_ - A list of decorators to apply to the view. Defaults to None.
- `router_kwargs` _dict, optional_ - Additional arguments to pass to the router. Defaults to None.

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

### get\_path

```python
@abstractmethod
def get_path() -> str
```

Returns the URL path for this view, used in routing.

**Returns**:

- `str` - The URL path.
  

**Raises**:

- `NotImplementedError` - This method must be implemented by a subclass.

