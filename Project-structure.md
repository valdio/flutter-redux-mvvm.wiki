# The project structure (folder-structure)

There are two general approaches when developing mobile apps regarding the project's folder structure. The main difference is in the way the project Widgets are structured.
Mainly we have also two types of widgets, **Parent/Container/Page** Widgets responsible for the main screens of the app, and **Component/Dummy** Widgets responsible for displaying pieces of information with less to none logic involved.

Based on the size of the app we can structure these Widgets, _**feature-based**_ or just _**group by type**_ so we just separate them from each other. In most cases, the mobile app gets too large, especially when using Reactive paradigms when developing, including here platforms like react-native and flutter which both use the same reactive-style views/widgets. Therefore, in my opinion, is better to take the feature-based approach to structure the project, and that's why the structure in this demo is **feature-based**. 
Here is the general overview of the structure.

```
/lib
--/assets
  --/mocks
  --/fonts
--/components   #General use components (e.g. AppHeader, AppFooter)
--/config       #General app config files
--/features
   ../feature-1
   ../feature-2
--/models        #Data clases 
--/redux         #Contains the redux setup.
  --/actions
  --/models      # redux related models, used to mange data inside the store.
  --/reducers
  --/view_model
--/template      #Used for styling and UI related data.
--/utils         #To store helper functions/utils (e.g. dateUtils)
```

This is pretty much the gist of the setup, but you can definitely tweak it to your needs.