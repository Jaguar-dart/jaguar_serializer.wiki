# Simple

_address.dart_
```dart
class Address {
  String street;
  String zipcode;
  String country;
  String city;
}
```

This is the simplest generator you can do

_address.dart_
```dart
import 'package:jaguar_serializer/serializer.dart';

part 'address.g.dart';

@GenSerializer()
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
  Address createModel() => new Address();
}
```

# Rename fields

## Encode/Decode
Use the `EnDecode` to decode and encode using you own key

```dart
@GenSerializer(
  fields: const {
    'zipcode': const EnDecode('zip')
  }
)
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

## Encode
Use the `EncodeOnly` to use you own key only during encoding

```dart
@GenSerializer(
  fields: const {
    'zipcode': const EncodeOnly('zip')
  }
)
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

## Decode
Use the `DecodeOnly` to use you own key only during encoding

```dart
@GenSerializer(
  fields: const {
    'zipcode': const DecodeOnly('zip')
  }
)
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

## Ignore
Use the `ignore` parameters list or `Ignore` class to ignore a field.

```dart
@GenSerializer(
  ignore: const [ 'ignore' ],
  fields: const {
    'zipcode': const Ignore()
  }
)
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

# Field Processor

If you need to process a field to convert it manually, for example a `DateTime` to an iso8601 `String`, use the `DefineFieldProcessor` annotation and implement `FieldProcessor`

```dart
@DefineFieldProcessor()
class DateTimeProcessorIso implements FieldProcessor<DateTime, String> {
  const DateTimeProcessorIso();

  DateTime deserialize(String input) {
    return DateTime.parse(input);
  }

  String serialize(DateTime value) {
    return value?.toIso8601String();
  }
}
```

Then use it on your `Serializer` declaration by providing the symbol of the field you want to process

```dart
@GenSerializer(
  processors: const {
    'birthday': const DateTimeProcessorIso()
  }
)
class UserSerializer extends Serializer<User> {
...
```


# Inner Class

For example an `User` class that contain an `Address`

```dart
class User {
  String name;
  Address address;
}
```

Declare the `UserSerializer` class and provide the serializer to the `Address` class.

```dart
@GenSerializer(
  serializers: const [
    AddressSerializer
  ]
)
class UserSerializer extends Serializer<User> with _$UserSerializer {
  User createModel() => new User();
}
```