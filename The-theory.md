`jaguar_serializer` generates the logic to convert PODO (Plain Old Dart Objects) to/from `Map<String, dynamic>`. To generate the serializer logic, `jaguar_serializer` expects three things:

1. The **model** class you would like to serialize  
  * In this example: `User`
2. The **serializer** that would serialize your model
  * In this example: `UserSerializer`
3. **Configuration** to the generator
  * A `GenSerializer` annotation on your serializer

## Model

Declare your model:

```
class User {
  String name;
  int age;
}
```

## Serializer

Declaration `UserSerializer` as a `Serializer` of the model `User`.

```
class UserSerializer extends Serializer<User> with _$UserJsonSerializer {
}
```

`jaguar_serializer` will generate the logic to serialize `User` in class `_$UserJsonSerializer`. This has to be mixed-in to the serializer `UserSerializer`.

## Configuration

Add serialization configuration for `UserSerializer` using `GenSerializer` annotation. Take note that, `jaguar_serializer` generates serialization logic for only the serializer that have `GenSerializer` annotation.