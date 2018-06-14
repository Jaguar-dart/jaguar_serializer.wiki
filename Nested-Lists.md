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

  bool operator ==(other) {
    if (other is NestedList) {
      return new DeepCollectionEquality().equals(strings, other.strings) &&
          new DeepCollectionEquality().equals(dates, other.dates) &&
          new DeepCollectionEquality().equals(leafs, other.leafs);
    }
    return false;
  }

  int get hashCode => 0;
}

@GenSerializer()
class LeafSerializer extends Serializer<Leaf> with _$LeafSerializer {}

@GenSerializer(fields: const {"dates": const Field(processor: const DateProcessor())})
class NestedListSerializer extends Serializer<NestedList>
    with _$NestedListSerializer {}
```