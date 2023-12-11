## Registering new Widgets

Below is an example of how to make new Widgets available to the Editor.

Here we're registering a new Widget named "EditableText", with the resolver function "buildEditableText", and four properties named "alias", "value", "style" and "editableStyle".
The resolver will build a [StatefulBuilder] that can switch from a [Text] to a [TextFormField], so the user can edit its value.

The "alias" property refers to a key on the Screen's `state` Map for obtaining and storing its value.
The "value" property sets the Widget's initial value.
The "style" and "editableStyle" properties enables style customization for the [Text] and [TextFormField] widgets.

```dart
import 'package:flutter/material.dart';
import 'package:lowder/factory/widgets.dart';
import 'package:lowder/factory/widget_factory.dart';
import 'package:lowder/model/editor_node.dart';

class SolutionWidgets extends WidgetFactory with IWidgets {
  @override
  void registerWidgets() {
    registerWidget("EditableText", buildEditableText, properties: {
      "alias": Types.string,
      "value": Types.string,
      "style": Types.textStyle,
      "editableStyle": Types.textStyle,
    });
  }

  Widget buildEditableText(BuildParameters params) {
    bool editable = false;
    final style = Types.textStyle.build(params.props["style"]);
    final editableStyle = Types.textStyle.build(params.props["editableStyle"]);
    final alias = params.props["alias"] ?? params.id;
    final value = "${params.props["value"] ?? ""}";
    final controller = TextEditingController()..text = value;

    return StatefulBuilder(builder: (context, setState) {
      Widget child;
      if (!editable) {
        child = Text(controller.text, style: style);
      } else {
        child = TextFormField(
          controller: controller,
          style: editableStyle ?? style,
          onSaved: (val) {
            if (alias != null) {
              params.state[alias] = val;
            }
          },
        );
      }

      return Row(
        children: [
          Expanded(child: child),
          if (!editable)
            InkWell(
              onTap: () => setState(() => editable = !editable),
              child: const Icon(Icons.edit),
            )
        ],
      );
    });
  }
}
```