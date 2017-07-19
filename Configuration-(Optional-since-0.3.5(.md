`jaguar_serializer` needs a configuration file to know where the serializers are.
A file named `serializer.yaml` is needed at the root path of you project and it should contains path to you file like this:

```yaml
serializers:
- lib/model/user.dart
- test/user_test.dart
```

If no files are provided, jaguar_serializer will take all dart files under lib, bin, example and test folders.