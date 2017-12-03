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
```

### Int

Field used to dump and load int number.  
A `Type(int)` validator is automatically added to the validators option.

```python
from lupin.fields import Int

field = Int()
```

### List

Field used to dump and load list of objects.  
You must pass another field to the constructor for handling loading, dumping and validating items from the list.  
A `Type(list)` validator is automatically added to the validators option.

```python
from lupin.fields import Int, List

field = List(Int())
```

### Number

Field used to dump and load all kind of numbers.  
A `Type(numbers.Number)` validator is automatically added to the validators option.

```python
from lupin.fields import Number

field = Number()
```

### Object

Field used for nested objects.  
It uses another mapping to do the dumping and loading of the nested object.  
A `Type(dict)` valyyidator is automatically added to the validators option.

```python
from lupin import Mapping, Schema
from lupin.fields import Object, Int

class User:
    def __init__(self, id):
        self.id = id

user_mapping = Mapping(User, Schema({
    "id": Int()
}))

user = User(1)
field = Object(user_mapping)

assert field.dump(user) == {
    "id": 1
}

loader_user = field.load({"id": 1})
assert isinstance(loader_user, User)
assert loader_user.id == 1
```

### PolymorphicList

Field used to handle a list containing different type of objects.  
A `Type(list)` validator is automatically added to the validators option.

```python
from datetime import datetime
from lupin import Mapper, Schema, fields as f
from models import Artist, Diamond, Painting, Thief

leonardo = Artist(name="Leonardo da Vinci", birth_date=datetime(1452, 4, 15))
mona_lisa = Painting(name="Mona Lisa", author=leonardo)
arsene = Thief(name="Arsène Lupin", stolen_items=[mona_lisa])


mapper = Mapper()

artist_mapping = mapper.register(Artist, Schema({
    "name": f.String(),
    "birthDate": f.DateTime(binding="birth_date", format="%Y-%m-%d")
}))

diamond_mapping = mapper.register(Diamond, Schema({
    "carat": f.Field(),
    "type": f.Constant("diamond")  # this will be used to know which mapping to use while loading JSON
}))

painting_mapping = mapper.register(Painting, Schema({
    "name": f.String(),
    "type": f.Constant("painting"),
    "author": f.Object(artist_mapping)
}))

# Use `PolymorphicList` for `stolen_items`
thief_mapping = mapper.register(Thief, Schema({
    "name": f.String(),
    "stolenItems": f.PolymorphicList(on="type",  # JSON key to lookup for the polymorphic type
                                     binding="stolen_items",
                                     mappings={
                                         "painting": painting_mapping,  # if `type == "painting"` then use painting_mapping
                                         "diamond": diamond_mapping  # if `type == "diamond"` then use diamond_mapping
                                     })
}))


diamond = Diamond(carat=20)
arsene.stolen_items.append(diamond)

data = mapper.dump(arsene)
assert data == {
    "name": "Arsène Lupin",
    "stolenItems": [
        {
            "name": "Mona Lisa",
            "type": "painting",
            "author": {
                "name": "Leonardo da Vinci",
                "birthDate": "1452-04-15"
            }
        },
        {
            "carat": 20,
            "type": "diamond"
        }
    ]
}

thief = mapper.load(data, thief_mapping)
assert isinstance(thief.stolen_items[0], Painting)
assert isinstance(thief.stolen_items[1], Diamond)
```

### PolymorphicObject

Field used to handle attributes that can be of different type.  
A `Type(dict)` validator is automatically added to the validators option.  
It works exactly as a `PolymorphicList` you need to pass mappings to the field in order to let him know how to decide the object type to be loaded. 

```python
from lupin.fields import PolymorphicObject

field = PolymorphicObject(on="type",
                          mappings={
                              "jewel": jewel_mapping,
                              "painting": painting_mapping
                          })
```

### String

Field used to dump and load strings.  
A `Type(str)` validator is automatically added to the validators option.

```python
from lupin.fields import String

field = String()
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
