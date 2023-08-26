### ModelType

```python
ModelType = TypeVar("ModelType", bound=Model)
```

Type alias for any instance of a Django Model.
This generic type is bound to Django's base Model class.

### DetailQuerySetGetter

```python
DetailQuerySetGetter = Callable[[Any], QuerySet[ModelType]]
```

Alias for a callable expected to retrieve a QuerySet for a detail view.

**Arguments**:

- `id` _Any_ - The identifier of the detail instance.
  

**Returns**:

- `QuerySet[ModelType]` - The QuerySet of model instances.

### CollectionQuerySetGetter

```python
CollectionQuerySetGetter = Callable[[], QuerySet[ModelType]]
```

Alias for a callable expected to retrieve a QuerySet for a collection view.

**Arguments**:

  None
  

**Returns**:

- `QuerySet[ModelType]` - The QuerySet of model instances.

### DetailModelFactory

```python
DetailModelFactory = Callable[[Any], ModelType]
```

Alias for a callable that returns a new instance for a detail view.

**Arguments**:

- `id` _Any_ - The identifier of the detail instance.
  

**Returns**:

- `ModelType` - The instance of the model that was created.

### CollectionModelFactory

```python
CollectionModelFactory = Callable[[], ModelType]
```

Alias for a callable that returns a new instance for a collection view.

**Arguments**:

  None
  

**Returns**:

- `ModelType` - The instance of the model that was created.

### CreateDetailSaveHook

```python
CreateDetailSaveHook = Callable[[HttpRequest, Any, ModelType], None]
```

Alias for a callback/hook executed during a create operation on a detail view.

**Arguments**:

- `request` _HttpRequest_ - The request object associated with the create operation.
- `id` _Any_ - The identifier of the detail instance.
- `instance` _ModelType_ - The instance of the model that was created.

### CreateCollectionSaveHook

```python
CreateCollectionSaveHook = Callable[[HttpRequest, ModelType], None]
```

Alias for a callback/hook executed during a create operation on a collection view.

**Arguments**:

- `request` _HttpRequest_ - The request object associated with the create operation.
- `instance` _ModelType_ - The instance of the model that was created.

### UpdateSaveHook

```python
UpdateSaveHook = Callable[[HttpRequest, ModelType, ModelType], None]
```

Alias for a callback/hook executed during an update operation.

**Arguments**:

- `request` _HttpRequest_ - The request object associated with the update operation.
- `old_instance` _ModelType_ - The instance of the model before the update.
- `new_instance` _ModelType_ - The instance of the model after the update.

### PreDeleteHook

```python
PreDeleteHook = Callable[[HttpRequest, ModelType], None]
```

Alias for a callback/hook executed prior to a model deletion.

**Arguments**:

- `request` _HttpRequest_ - The request object associated with the delete operation.
- `instance` _ModelType_ - The instance of the model that is about to be deleted.

### PostDeleteHook

```python
PostDeleteHook = Callable[[HttpRequest, Any, ModelType], None]
```

Alias for a callback/hook executed after a model deletion.

**Arguments**:

- `request` _HttpRequest_ - The request object associated with the delete operation.
- `id` _Any_ - The identifier of the deleted instance.
- `deleted_instance` _ModelType_ - The instance of the model that was deleted from the database.
  

**Notes**:

  Be cautious when using `deleted_instance` as the object no longer resides in the database.

