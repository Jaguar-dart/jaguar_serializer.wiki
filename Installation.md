Add jaguar and build_runner to your dependencies

```yaml
#pubspec.yaml
dependencies:
  jaguar_serializer:

dev_dependencies:
  build_runner: ^0.8.0
  jaguar_serializer_cli:
```

Generate the serializers:

`pub run build_runner build`

More infos about [Build](https://github.com/dart-lang/build)