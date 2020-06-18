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