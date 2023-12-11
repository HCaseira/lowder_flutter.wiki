## Registering new Actions

Below is an example of how to make new Actions available to the Editor.

Here we're registering a new Action named "Math", with the resolver function "onMath", and three properties named "input", "operation" and "value".
Both "input" and "value" are double, while "operation" is a set of possible values.
The resolver will execute an addition, subtraction, multiplication, or division using the "input" and "value" values and return the result. 

```dart
import 'package:lowder/factory/actions.dart';
import 'package:lowder/factory/action_factory.dart';
import 'package:lowder/model/action_context.dart';
import 'package:lowder/model/editor_node.dart';
import 'package:lowder/model/node_spec.dart';
import 'package:lowder/util/parser.dart';

class SolutionActions extends ActionFactory with IActions {
  @override
  void registerActions() {
    registerAction("Math", onMath, properties: {
      "input": Types.double,
      "operation": const EditorPropertyListType(
          ["add", "subtract", "multiply", "divide"]),
      "value": Types.double
    });
  }

  Future<ActionResult> onMath(
      NodeSpec action, ActionContext context) async {
    final input = parseDouble(action.props["input"]);
    final value = parseDouble(action.props["value"]);
    late double result;
    switch (action.props["operation"] ?? "") {
      case "add":
        result = input + value;
        break;
      case "subtract":
        result = input - value;
        break;
      case "multiply":
        result = input * value;
        break;
      case "divide":
        result = input / value;
        break;
      default:
        ActionResult(false);
    }

    return ActionResult(true, returnData: result);
  }
}
```