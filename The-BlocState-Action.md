A Bloc inspired Action that emits a Bloc state to any Widget listening that can then react to it.

### Properties

* `name` serves as the identifier of the Bloc state. It can be anything you wish, something like _userProfileUpdated_.

* `type` this Bloc state can be emitted locally, where only the current Screen and its Widgets will receive it, or globally, where the state will be emitted throughout the app.

* `data` an optional JSON object accompanying the Bloc state.

A typical use case for a local state emit is to trigger a partial rebuild of the current screen. Like if the user selects option A then two additional TextFields need to be filled, whilst if user selects option B five new fields will appear.

A global use case could be a Widget listening to the user's profile picture change, so it can rebuild itself to display the new picture.