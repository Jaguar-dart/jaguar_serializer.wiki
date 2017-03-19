`jaguar_serializer` need a configuration file to know wheres are your models and serializers.
A file named `serializer.yaml` is needed at the root path of you project and it should contains path to you file like this:

```yaml
serializers:
- lib/model/user.dart
- test/user_test.dart
```