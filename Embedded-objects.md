In this example, object `Address` is embedded in the object `Person`:

```
class Address {
  String street;
  String city;
}

class Person {
  String name;
  Address address;
}
```

Given the following serializers, Jaguar automatically detects that `AddressSerializer` serializer field `address` in `Person`.

```
@GenSerializer()
class AddressSerializer extends Serializer<Address> with _$AddressSerializer {
}

@GenSerializer()
class PersonSerializer extends Serializer<Person> with _$PersonSerializer {
}
```

Quite smart!