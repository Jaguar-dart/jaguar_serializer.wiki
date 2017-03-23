`jaguar_serializer` needs a configuration file to know where the serializers are.
A file named `serializer.yaml` is needed at the root path of you project and it should contains path to you file like this:

```yaml
serializers:
- lib/model/user.dart
- test/user_test.dart
```