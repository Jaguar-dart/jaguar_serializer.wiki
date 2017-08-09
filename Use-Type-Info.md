This feature add the name of your class to the encoded data, can be useful when you client and your server is using `jaguar_serializer`, you don't have to know the type of the object you are manipulating.


this
```dart
final User user = serializer.deserialize(data, type: User);
```

become
```dart
final user = serializer.deserialize(data);
```

# Configuration

## Enable/Disable
You can change the name used for your class
```dart
@GenSerializer(modelName: 'MyUser')
```

## Usage

### Directly on serializer
`serializer.serialize(data, typeKey: "my_type_info_key", withType: true);`

### Repository
If you are using a repository you can configure it.

```dart
final repo = new JsonRepo(withType: true, typeKey: "my_type_info_key");
`repo.serialize(data);`
```
