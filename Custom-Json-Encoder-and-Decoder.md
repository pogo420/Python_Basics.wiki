## Pointers: 
* To serialise(encode) or deserialise(decode) , we can't use default json coders always.
* To implement a custom encoder -> create a class, implement `JSONEncoder` and override `default()` method.
* Encoding: `dumps(object, cls=CustomJsonEncoder)`
   