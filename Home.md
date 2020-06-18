# Section 6: Navigation with React Navigation
## 107. Planning the App
![planning the app](https://i.imgur.com/3B6YF4L.png)

### Creating a new app

```
$ expo init rn-testy-recipes
$ cd rn-testy-recipes
$ npm start
```

## 108. Adding Screens
#### Created 5 screens
1. CategoriesScreen.js
1. CategoryRecipesScreen.js
1. RecipeDetailScreen.js
1. FavoritesScreen.js
1. FiltersScreen.js

#### Basic Template
```js
import React from "react";
import { View, Text, StyleSheet } from "react-native";

const FavoritesScreen = (props) => {
  return (
    <View style={styles.screen}>
      <Text>THE FAVORITES SCREEN...</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
});

export default FavoritesScreen;

```

## 109. Adding Fonts
[expo-font](https://docs.expo.io/versions/latest/sdk/font/) allows loading fonts from the web and using them in React Native components.

### Adding "fonts" file to our project
* Create a "fonts" folder inside the "assets" folder
* Copy `.ttf` file into the fonts folder
   * `OpenSans-Bold.ttf`
   * `OpenSans-Regular.ttf`

### Installation
```
$ expo install expo-font
```
We use `expo` instead of `npm` to guarantee that we're installing the right version of the package for our Expo version

### API
``` js
import * as Font from 'expo-font';
```

#### [`loadAsync(object)`](https://docs.expo.io/versions/latest/sdk/font/#loadasyncobject)
A highly efficient method for loading fonts from static or remote resources which can then be used with the platform's native text elements.

##### Arguments of `loadAsync()` method
* `{[fontFamily:string]: FontSource }` -- A map of fontFamilys to FontSource

##### Example of `loadAsync()` method
``` js
await loadAsync({
  // Load a font `Montserrat` from a static resource
  Montserrat: require('./assets/fonts/Montserrat.ttf'),

  // Any string can be used as the fontFamily name. Here we use an object to provide more control
  'Montserrat-SemiBold': {
    uri: require('./assets/fonts/Montserrat-SemiBold.ttf'),
    fontDisplay: FontDisplay.FALLBACK,
  },
});

// Use the font with the fontFamily property
return <Text style={{ fontFamily: 'Montserrat' }} />;
```

##### Returns
The `loadAsync()` method returns a promise that resolves when the font has loaded. Often you may want to wrap the method in a `try/catch/finally` to ensure the app continues if the font fails to load.


#### `isLoaded` (another API)
#### `isLoading` (another API)