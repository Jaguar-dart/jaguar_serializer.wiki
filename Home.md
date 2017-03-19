Jaguar Serializer use `source_gen` and `build` packages to generate clean Serializer/Deserializer of an object.

# Getting Started

## Install

We provide an executable to help you generate your serializers, you can install it via `pub`.

`pub global activate jaguar_serializer`

then you can add the package to you project

```yaml
dependencies:
    jaguar_serializer: ">=1.0.0 <2.0.0"
```

## Configuration

`jaguar_serializer` need a configuration file to know wheres are your models and serializers.
A file named `serializer.yaml` is needed at the root path of you project and it should contains path to you file like this:

```yaml
serializers:
- lib/model/user.dart
- test/user_test.dart
```