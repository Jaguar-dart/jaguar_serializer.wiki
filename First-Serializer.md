Import `jaguar_serializer`

```dart
import 'package:jaguar_serializer/jaguar_serializer.dart';
```

Declare your model:

```dart
/// User model
class User {
  String name;
  int age;
}
```

Declare a Serializer for your model:

_address.dart_
```dart
@GenSerializer()
class UserJsonSerializer extends Serializer<User> with _$UserJsonSerializer {
}
```

Generate the serializer:

```
pub run build_runner build
```

Include the generated serializer:

````dart
part 'user.jser.dart';
````