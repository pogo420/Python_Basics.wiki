## Pointers: 
* To serialise(encode) or deserialise(decode) , we can't use default json coders always.
* To implement a custom encoder -> create a class, implement `JSONEncoder` and override `default()` method.
* Encoding: `dumps(object, cls=CustomJsonEncoder)`
```
# customer json encoder: Objects to Bytes
class CustomJsonEncoder(JSONEncoder):

    def default(self, o: Any) -> Any:
        if isinstance(o, Enum):
            return o.name
        if isinstance(o, (Company, Address)):
            return o.__dict__  # editable objects as key(reference name)-value(object value).
        if isinstance(o, Person):
            return {"object_type": ObjectType.Person, "name": o.name, "company": o.company, "address": o.address}
            # it won't work as expected
            # return f"""{ {"object_type": ObjectType.Person, "name": o.name, "company": o.company,
            # "address": o.address} }"""
        return super().default(o)
```
* To implement a custom decoder -> create a class, implement `JSONDecoder` and override `__init__()` method to supply custom object hook.
* Decoding: `loads(objects, cls=CustomJsonDecoder)`
```
# custom json decoder: Bytes to Objects
class CustomJsonDecoder(JSONDecoder):

    def __init__(self, *args, **kwargs) -> None:
        super().__init__(object_hook=self.object_hook, *args, **kwargs)

    def object_hook(self, obj: Dict):  # work perfectly with dictionary type/ dict wrapped in string.
        if "object_type" in obj:
            return Person(obj.get("name"), obj.get("address"), obj.get("company"))
        return obj

```
