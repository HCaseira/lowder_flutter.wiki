![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/c58f128e-21f2-49dc-bcdf-e177fcf3a3b6)

The panel where you can setup and customize nodes.
All properties declared on the selected node's schema will be available here.

Take the example below:

```dart
registerWidget("EditableText", buildEditableText, properties: {
  "alias": Types.string,
  "value": Types.string,
  "style": Types.textStyle,
  "editableStyle": Types.textStyle,
});
```

We're registering a Widget called _EditableText_ with four properties called _alias_, _value_, _style_ and _editableStyle_.

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/301beb09-7565-41be-acc9-66fb88d1e7bc)

Notice that are more properties available than declared.
These are _quality of life_ properties to help you setup a Widget and keep the Widget tree cleaner.

For example, the `HeroTag` wraps a Hero Widget with a given tag around this Widget, or the `Visible`, when false, wraps a Visibility Widget.

The `BuildCondition` lets you create a decision for whether a Widget should be built. For instance, a button that is only available for admin users.

You can use available objects to set a value of a property.
For instance if you want to use a value from the screen's `state` Map on a property, set its value as `${state.<some_key>}`, or from an environment variable like `${env.<some_key>}`.

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/d6a6d6e1-725a-4e18-8759-cb22c5e2bebc)