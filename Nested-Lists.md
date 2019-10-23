Jaguar handles nested Lists out-of-the-box.

```dart
/// A serialized model used in [NestedList] and [NestedMap]
class Leaf {
  String color;

  Leaf({this.color});

  bool operator ==(other) {
    if (other is Leaf) return color == other.color;
    return false;
  }

  int get hashCode => color?.hashCode;
}

class NestedList {
  /// Tests nested list of built-ins
  List<List<String>> strings;

  /// Tests nested list of processor fields
  List<List<DateTime>> dates;

  /// Tests nested list of serialized objects
  List<List<Leaf>> leafs;

  NestedList({this.strings, this.dates, this.leafs});

  int get hashCode => 0;
}

class DateTimeProcessor implements FieldProcessor<DateTime, String> {

  const DateTimeProcessor();

  DateTime deserialize(String input) {
    return DateTime.parse(input);
  }

  String serialize(DateTime value) {
   return value.toIso8601String();
  }
}

@GenSerializer()
class LeafSerializer extends Serializer<Leaf> with _$LeafSerializer {}

@GenSerializer(fields: const {"dates": const Field(processor: const DateTimeProcessor())})
class NestedListSerializer extends Serializer<NestedList>
    with _$NestedListSerializer {}
```

## Conifugre Processor/Serializer for objects deeply nested in List

Notice how Jaguar uses `FieldProcessor` configured through `processor` and `Serializer` auto-detected or configured through `serializers`. Pretty convenient, eh?