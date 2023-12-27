## Toolbar

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/9da0f329-614f-437c-be78-1a33293a1061)


### Settings and Statistics

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/fc19a117-fbc4-45a7-a67f-d0937431fa82)

Displays some statistics like the number of screens the model contains, or the amount of Widgets registered via flutter code.

Also, allows setting the first screen to be rendered when the app starts and the location of the model file.


### Save

Saves the model to a file in the assets folder.


### Environment Variables

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/e70231a7-979e-4235-a97e-38d2f0829d0f)

A table for managing static key/value pairs for each environment you may find useful.

You can use them as a value for a property like so: `${env.api_url}`.

You can have as many different environments as you want, just specify one when running or building your app.

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(DemoApp(environment: "QA"));
}
```

You may want to create a main.dart file for each environment to make running and building easier.

You can quickly select the environment you want to use on the flutter client.

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/a754b9f7-fe1a-403c-bfca-936f6ceb9613)


### Language Resources

A table for managing static key/value pairs for each language you want to make available.

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/04f08352-8f0b-4424-bef1-7569eaea5246)

Upon starting, the app will try to match the device language with any available, otherwise the first one declared will be applied.

You may want to declare a language code like `en-US` to specify a language variation.

Any label or message rendered by the app will use a matching key/value pair to present a translated text to the user.

For instance, a text of a Button Widget will be translated (if a match exists), but a value of a Text Widget won't.

For that you can set a `Translate` formatter on the Text Widget like so:

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/18c042b6-d0f0-4896-9017-2c9cb8fcf4fb)


### Import Swagger

You can import a `swagger` schema from an url or a file to make `Requests` available in the model.

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/315f7646-4143-44a5-8e21-1223d2fe9d0b)


### Helpful Links

A list of useful links to help you master Lowder.



## Solution Panel

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/6546c30e-196e-42e8-acd0-4db21bc1d2ee)

The Solution Panel is where `root nodes` are created.

An individual panel for `Screens`, `Templates`, `Components` and `Requests` exist to keep your solution organized.

Folders can be created to further organize you nodes.

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/246a7781-d91f-4538-9bf0-f38535eda881)



## Design Panel

A series of panels to build and preview a Screen's Widget tree, logic and navigation.

### Screen Panel

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/db1b1e55-2c8b-47a9-8a25-28fec67c7c1b)

The panel to build the Widget tree for the selected Screen and preview it using a Flutter Web build of your app.

### Action Panel

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/ef1f3f65-e714-4403-a645-f6a5c4916b10)

This is where you'll configure the events of a Screen's Widgets.

For example, when pressing a button, preform a REST call followed by a success message and navigation to another screen.

### Navigation Panel

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/937abcf2-67f6-4c69-8b9f-e9cf9e62841d)

This panel allows you to quickly look at the Navigation logic of a selected Screen.

## Property Panel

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

## Console Panel

![image](https://github.com/HCaseira/lowder_flutter/assets/116885206/3c6185b9-62c5-4efd-8907-bbac4baf724f)

At the bottom of the Editor is the Console panel, where log messages and data from the Editor and Flutter Client are displayed. 
