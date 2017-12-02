A field holds the value of an attribute of your python object.  
Its goal is to know how to dump, and load this attribute.  
It can also be used to validate the data that is loaded with the help of validators. Be carefull validations only takes place upon loading.  

Be careful, lupin does not convert the type of your attribute to the field type (except `Date` and `DateTime` fields, which convert date to string and vice-versa).  
In other words if your python object is of type `float` and you use an `Int` field, then you will get a float.  
To actually do this you will have to code a custom `FloatToInt` field.


## Fields

Here is the list of the fields provided by lupin.

### Bool

Field used to dump and load boolean values.  
A `Type(bool)` validator is automatically added to the validators option.

```python
from lupin.fields import Bool

field = Bool()
assert field.load(True) == True
assert field.dump(True) == True
```

### Constant

Field used to show a static value.  
An `Equal` validator with the specified value, is automatically added to the validators option.

```python
from lupin.fields import Constant

field = Constant("something")
assert field.load("something else") == "something"
assert field.dump("something else") == "something"
```

### Date

Field used to dump date objects.  
You can pass a `format` option to this field, default format is `%Y-%m-%d`.

```python
from datetime import date
from lupin.fields import Date

day = date(2017, 1, 1)
field = Date()
assert field.load("2017-01-01") == day
assert field.dump(day) == "2017-01-01"
```

### DateTime

Field used to dump datetime objects.  
You can pass a `format` option to this field, default format is `%Y-%m-%dT%H:%M:%S`.

```python
from datetime import datetime
from lupin.fields import DateTime

time = datetime(2017, 1, 1, 6, 30, 0)
field = DateTime()
assert field.load("2017-01-01T06:30:00") == time
assert field.dump(time) == "2017-01-01T06:30:00"
```

### Float

Field used to dump and load float number.  
A `Type(float)` validator is automatically added to the validators option.

```python
from lupin.fields import Float

field = Float()
assert field.load(1.0) == 1.0
assert field.dump(1.0) == 1.0
```

### Int

Field used to dump and load int number.  
A `Type(int)` validator is automatically added to the validators option.

```python
from lupin.fields import Int

field = Int()
assert field.load(1) == 1
assert field.dump(1) == 1
```

### List

Field used to dump and load list of objects.  
You must pass another field to the constructor for handling loading, dumping and validating items from the list.  
A `Type(list)` validator is automatically added to the validators option.

```python
from lupin.fields import Int, List

field = List(Int())
assert field.load([1]) == [1]
assert field.dump([1]) == [1]
```

### Number

Field used to dump and load all kind of numbers.  
A `Type(numbers.Number)` validator is automatically added to the validators option.

```python
from lupin.fields import Number

field = Number()
assert field.load(1) == 1
assert field.dump(1) == 1
```


## Options

When you instantiate a field you can configure some of its behaviours.

### binding

If the name of the field differs from the name of your python object attribute, you can use the `binding` parameter to give the attribute name.

```python
from lupin import Mapping, Schema, fields as f


class Person:
    def __init__(self, last_name):
        self.last_name = last_name

mapping = Mapping(Person, Schema({
    "lastName": f.String(binding="last_name")
}))

person = mapping.load({"lastName": "Lupin"})
assert person.last_name == "Lupin"
```

### default

You can set a default value to your field. This way if no value is provided while loading an object, the attribute will get the default value.

```python
from lupin import Mapping, Schema, fields as f


class Person:
    def __init__(self, alive):
        self.alive = alive

mapping = Mapping(Person, Schema({
    "alive": f.Bool(default=True)
}))

person = mapping.load({})
assert person.alive
```

### read_only

If `read_only` is set to `True` then the value will never be loaded.  
The resulting field will only be used to dump the attribute, not to retrieve it.

```python
from lupin import Mapping, Schema, fields as f


class User:
    def __init__(self, is_admin):
        self.is_admin = is_admin

mapping = Mapping(User, Schema({
    "isAdmin": f.Bool(binding="is_admin", read_only=True)
}))

user = User(is_admin=True)
data = mapping.dump(user)
assert data == {
    "isAdmin": True
}

attrs = mapping.load_attrs({"isAdmin": True})
assert attrs == {}
```

### optional

If `optional` is set to `True` then no error will be raised if the field is absent from the data that is loaded.


```python
from lupin import Mapping, Schema, fields as f, errors as e


class Person:
    def __init__(self, age):
        self.age = age

mapping_with_optional = Mapping(Person, Schema({
    "age": f.Int(optional=True)
}))

mapping_without_optional = Mapping(Person, Schema({
    "age": f.Int()
}))


mapping_with_optional.validate({})  # no exception
try:
    mapping_without_optional.validate({})  # raise an InvalidDocument error containing a MissingKey error
except e.InvalidDocument:
    pass
```

### validators

If the content of the field must be validating upon loading you can use validators.  
This way if one validator fails while loading a document, an `InvalidDocument` exception will be raised.


```python
from lupin import Mapping, Schema, fields as f, validators as v, errors as e


class Person:
    def __init__(self, gender):
        self.gender = gender

mapping = Mapping(Person, Schema({
    "gender": f.String(validators=[v.In({"woman", "man"})])
}))

try:
    mapping.validate({"gender": "..."})
except e.InvalidDocument as error:
    assert isinstance(error[0], e.InvalidIn)
```
