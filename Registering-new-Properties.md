## Registering new Properties

Below is an example of how to make new Properties available to the Editor.

Here we're registering a new Property named "BorderSide", with the resolver function "getBorderSide", and two properties named "color" and "width".

The "color" value sets the color of the [BorderSide].
The "width" value sets the width of the [BorderSide].

```dart
import 'package:flutter/material.dart';
import 'package:lowder/factory/properties.dart';
import 'package:lowder/factory/property_factory.dart';
import 'package:lowder/model/editor_node.dart';
import 'package:lowder/util/parser.dart';

class SolutionProperties extends PropertyFactory with IProperties {
  @override
  void registerProperties() {
    registerSpecType("BorderSide", getBorderSide, {
      "color": Types.color,
      "width": Types.int,
    });
  }

  BorderSide? getBorderSide(Map? spec) {
    if (spec == null || spec.isEmpty) {
      return null;
    }

    return BorderSide(
      color: parseColor(spec["color"], defaultColor: Colors.black),
      width: parseDouble(spec["width"], defaultValue: 1.0),
    );
  }
}
```

Now a Widget can use this property like this:
```dart
registerWidget("DemoWidget", (params) {
    return Container(
        width: params.buildProp("width"),
        height: params.buildProp("height"),
        color: params.buildProp("color"),
        decoration: BoxDecoration(
            border: Border.fromBorderSide(params.buildProp("borderSide"))),
    );
}, properties: {
    "width": Types.double,
    "height": Types.double,
    "color": Types.color,
    "borderSide": const EditorPropertyType("BorderSide"),
});
```