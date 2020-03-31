## Redux folder structure

Redux was initially created as a JavaScript state management library and you can read more about it in [redux documentation](https://redux.js.org/introduction/getting-started).

The core concepts of redux are:
* actions: An object that describes what happens when they are dispatched.
* reducers: Functions that implement what happens when an action is dispatched.

This explains two of four folders of the following structure. But that is not enough in this case. We need some way to manage our data inside the redux store, a way to maintain and structure it. This is where the `/models` come to play. They are a set o normal MODEL classes that are utilized to group information inside the state. Again they are commonly structured feature-based but it is not uncommon that several features share the same data model inside redux and vice versa. They follow the same rules as normal [MODEL classes](https://github.com/valdio/flutter-redux-mvvm/wiki/MODEL-classes) with some extra twists to it. More on it further in this wiki.

```
/redux
    /actions
    /models     # redux related models, used inside the redux store
    /reducers
    /view_models
  config.dart   # contains the redux store setup
```

Having this kind of setup for all the data management ensures that all the business logic and data management is encapsulated inside this module. Due to this encapsulation, if for some reason we want to change the logic or replace redux, all that's needed is to re-write only this module. The VIEW layer will be unaffected. 

### The `config.dart`
It contains the [global configuration](https://github.com/valdio/flutter-redux-mvvm/blob/master/lib/redux/config.dart) of the store and this is where any extra middlewares are applied to the store to extend its capabilities. One example is the persistence traits that are applied to the store so the app can save its state between different sessions.

After all the setup is in place the store is initialized in the `main` method of the app. That's all the setup needed for the app to have redux. Now everything is handled through the ViewModels and the store is not exposed to the VIEW layer.

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final store = await ReduxConfig().getStore();
  runApp(StoreProvider<AppState>(store: store, child: App()));
}
```

### Actions

Actions are pretty simple structures that describe each single unit operation of the app. To follow a modular structure for all the actions in the app, I've created the `index.dart` file that combines all of them into one single module. Apart from that, every action is pretty simple. Here is an example: 

```dart
class GalleryImagesListAction {
  final List<ImageItem> items;
  GalleryImagesListAction(this.items);
}
```

The class of the action also specifies the TYPE of the action. Therefore there is no need to create uniques string types like they are usually implemented in JavaScript projects. In dart is simple the action type is `GalleryImagesListAction` (class name) and action data is whatever is passed in the class constructor. 
