Navigation between screens in this demo app is all managed from a centralized Navigation widget. This navigation widget utilizes the flutter navigation tools to navigate between different screens/features, as each screen in this demo is considered as a separate feature. The following example represents the setup of the routing widget. 

`/lib/config/Routes.dart`
```dart
//Routes
const String INDEX = '/';
const String GALLERY = '/gallery';
const String IMAGE_PREVIEW = '/image_preview';

Widget makeRoute(
    {@required BuildContext context,
    @required String routeName,
    Object arguments}) {
  final Widget child =
      _buildRoute(context: context, routeName: routeName, arguments: arguments);
  return child;
}

Widget _buildRoute(
    {@required BuildContext context,
    @required String routeName,
    Object arguments}) {
  switch (routeName) {
    case INDEX:
      return GalleryScreen();
    case IMAGE_PREVIEW:
      ScreenArguments args = arguments;
      return ImagePreviewScreen(args.identifier);
    default:
      return NotFoundScreen();
  }
}

class ScreenArguments {
  final String identifier;
  final String title;
  final String content;

  ScreenArguments({this.identifier, this.title, this.content});
}
```

At the top of this file, you can see the available routes the app can reach. Based on the selected route in the navigation stack the `_buildRoute` method will return the corresponding feature that needs to be reached. In the event that neither of the routes is meet the app will render a `NotFound` widget. It usually never comes to this in mobile apps, but why not have it as an option. 


The router widget requires the following parameters. 

1. `BuildContext context`: Usually feature widgets might need a reference of the entry point of the app. In this case not needed. I prefer to keep it never the less. 
2. `String routeName`: A String identifier of the route that should be rendered. It is one of the predefined routes at the top of this file.
3. `Object arguments`: An object of arguments that need to be passed to the feature screen, like for example some ID of the entity that will be referenced in the upcoming screen to be rendered. 


#### The ScreenArguments class
This class represents a construction of the possible entities that might be needed as extra screen arguments to be passed while the app navigates to another screen. Change this based on your needs!

And here is an example of how to make use of this setup to navigate. The example is taken from the demo:

```dart
GestureDetector(
      onTap: () => Navigator.pushNamed(context, Routing.IMAGE_PREVIEW,
          arguments: ScreenArguments(identifier: 'some-random-id')),
      /// ... SOME OTHER PROPERTIES
);
```
Also you can see in the first code snipped actually how the `identifier` is extracted to be made use of by the next screen.


## Connecting setup

All this setup is useless unless made use of by the app. Here is the app actually makes use of the navigation widget. The navigation widget is linked to the main entry point of the app, the main router of the app.

```dart
class App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
        debugShowCheckedModeBanner: false,
        onGenerateRoute: (RouteSettings settings) {
          return MaterialPageRoute(
            builder: (BuildContext context) => makeRoute(
              context: context,
              routeName: settings.name,
              arguments: settings.arguments,
            ),
            maintainState: true,
            fullscreenDialog: false,
          );
        });
  }
}
```
That is all the setup needed to make the navigation work. Check out the code in the demo app for the correct imports. They are emmited here for shorter documentation. 