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
Use the `EnDecodeField` annotation to decode and encode using you own key

```dart
@EnDecodeField(#zipcode, asAndFrom: 'zip')
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

## Encode
Use the `EncodeField` annotation to use you own key only during encoding

```dart
@EncodeField(#zipcode, as: 'zip')
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

## Decode
Use the `DecodeField` annotation to use you own key only during encoding

```dart
@DecodeField(#zipcode, from: 'zip')
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
```

# Field Processor

If you need to process a field to convert it manually, for example a `DateTime` to an iso8601 `String`, use the `DefineFieldProcessor` annotation and implement `FieldProcessor`

```dart
@DefineFieldProcessor()
class DateTimeProcessorIso implements FieldProcessor<DateTime, String> {
  final Symbol field;

  const DateTimeProcessorIso(this.field);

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
@GenSerializer()
@DateTimeProcessorIso(#birthday)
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

Declare the `UserSerializer` class and use the `ProvideSerializer` annotation to provide a serializer for the `Address` class.

```dart
@GenSerializer()
@ProvideSerializer(Address, AddressSerializer)
class UserSerializer extends Serializer<User> with _$UserSerializer {
  User createModel() => new User();
}
```