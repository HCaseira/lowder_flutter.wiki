An action to push a new Screen to the Flutter's Navigator stack.

### Properties

* `jumpToScreen` the Screen to push to the Flutter's Navigator stack.

* `replacePrevious` a boolean indicating if the current Screen should be popped and replaced with the `jumpToScreen` target. Use this prevent the user to go back to that Screen.

* `state` a json object to be merged into the `jumpToScreen`'s State map and act as it's initial State.

* `transition` allows you to configure the transition animation between the current and the next Screens.

* `transitionDuration` the duration of the transition animation in milliseconds.

### Actions

* `onPop` an Action to be executed when the `jumpToScreen` Pops from Flutter's Navigator stack. You can use this to reload a List's data or show a message to the user.