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

You may want to create a main.dart file for each environment to make running or building easier.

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

More information about `Requests` in the Solution Panel section of this document.


### Helpful Links

A list of useful links to help you master Lowder.


## Solution Panel


## Design Panel


## Property Panel