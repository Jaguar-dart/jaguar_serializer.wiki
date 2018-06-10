`jaguar_serializer` generates the logic to convert PODO (Plain Old Dart Objects) to/from `Map<String, dynamic>`. The generated `Map` can then be encode to/decoded from JSON, Protobuf, XML, etc using corresponding codecs.

To generate the serializer logic, `jaguar_serializer` expects three things:

1. The **model** class you would like to serialize  
  * In this example: `User`
2. The **serializer** that would serialize your model
  * In this example: `UserSerializer`
3. **Configuration** to the generator
  * A `GenSerializer` annotation on your serializer