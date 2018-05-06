`jaguar_serializer` provide a builtin Repository: `JsonRepo`.

A Repository is used to store `Serializer` and apply a specific encoding on top of them, that way you can centralize all your `Serializer` in one class.

## Usage

```dart
SerializerRepo repo = new JsonRepo();

repo.add(new UserSerializer());
repo.add(new AddressSerializer());

String jsonUser = repo.serialize(user);
String jsonAddress = repo.serialize(address);

User user = repo.deserialize(jsonUser);
Address address = repo.deserialize(jsonAddress);
```

If you are using the typeKey feature, you can choose what key the repository will use to encode your Type.

```dart
SerializerRepo repo = new JsonRepo(typeKey: 'my_type_info_key')
```

## Create a Repository

```dart

class JsonRepo extends SerializerRepo {
  JsonRepo({List<Serializer> serializers,
      String typeKey: defaultTypeInfoKey,
      bool withType}) : super(serializers: serializers, typeKey: typeKey, withType: withType);

  @override
  dynamic encode(dynamic object) => JSON.encode(object);

  @override
  dynamic decode(dynamic object) => JSON.decode(object);
}
```