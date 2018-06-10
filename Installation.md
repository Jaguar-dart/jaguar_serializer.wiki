Add jaguar and build_runner to your dependencies

```yaml
#pubspec.yaml
dependencies:
  jaguar_serializer: ^1.0.0-dev1

dev_dependencies:
  build_runner: ^0.8.0
  jaguar_serializer_cli: ^1.0.0-dev1
```

Generate the serializers:

`pub run build_runner build`

More infos about [Build](https://github.com/dart-lang/build)