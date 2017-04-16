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
This feature is generated for your serializer by default, you can disable it:
```dart
@GenSerializer(typeInfo: false)
```
You can also change the name used for your class
```dart
@GenSerializer(modelName: 'MyUser')
```

## Usage
If the typeInfo is enabled for your serializer, you don't have to worry about it and you can use it normally, but if needed you can use a different key to store you type:

```dart
serializer.serialize(data, typeKey: "my_type_info_key");
serializer.deserialize(data, typeKey: "my_type_info_key");
```

You can also choose to not include the type inside your encoded object during runtime.
```dart
serializer.serialize(data, withType: false);
```
