## 146. Module Introduction
* State management & Redux
* Managing data in your app



## 147. What is `State` & What is `Redux`
![Redux](https://i.imgur.com/xHKauSc.png)
### Central Store
* Central Store: Redux introduces a central store in JavaScript memory to keep track of your entire application state.
* Component
* Dispatches
* Actions
* Reducers
* Update the central storage
* Triggers
* (Automatic) Subscription



## 148. Redux & Store Setup
### <u>Project Code</u>:
#### `store/reducers/recipes.js`

``` js
import { RECIPES } from "../../data/dummy-data";

const initialState = {
  Recipes: RECIPES,
  filteredRecipes: RECIPES,
  favoriteRecipes: [],
};

const recipesReducer = (state = initialState, action) => {
  return state;
};

export default recipesReducer;
```

#### `store/reducers/recipes.js`

``` js
import { createStore, combineReducers } from "redux";
import { Provider } from "react-redux";

const rootReducer = combineReducers({
  recipes: recipesReducer,
});

const store = createStore(rootReducer);

```

#### `App.js`
``` js
import { createStore, combineReducers } from "redux";
import { Provider } from "react-redux";

import RecipesNavigator from "./navigation/RecipesNavigator";
import recipesReducer from "./store/reducers/recipes";

// Combined all reducers into the `rootReducer`
const rootReducer = combineReducers({
  recipes: recipesReducer,
});

const store = createStore(rootReducer);

export default function App() {

  // more code

  return (
    // wrapping the `Provider` component around our root component
    <Provider store={store}>
      <RecipesNavigator />
    </Provider>
  );
}
```


## 149. Selecting State Slices by Using `useSelector()`
* [`useSelector`](https://react-redux.js.org/api/hooks#useselector) allows you to extract data from the Redux store state, using a selector function.




### <u>Project Code</u>:
#### `screens/CategoryRecipesScreen.js`
``` js
import { useSelector } from "react-redux";

const CategoryRecipesScreen = (props) => {
  const availableRecipes = useSelector(
    (state) => state.recipes.filteredRecipes
  );

  const displayedRecipes = availableRecipes.filter(
    (recipe) => recipe.categoryIds.indexOf(catId) >= 0
  );

  // more code ..
};
```

#### `screens/FavoritesRecipesScreen.js`
``` js
import { useSelector } from "react-redux";

const FavoritesScreen = (props) => {
  const favRecipe = useSelector((state) => state.recipes.favoriteRecipes);

  return (
    <RecipeList recipeListData={favRecipe} navigation={props.navigation} />
  );
};
```

#### `screens/RecipeDetailScreen.js`
``` js
import { useSelector } from "react-redux";

const RecipeDetailScreen = (props) => {
  const availabeRecipes = useSelector((state) => state.recipes.recipes);

  const selectedRecipe = availabeRecipes.find(
    (recipe) => recipe.id === recipeId
  );
};
```


## 150. Redux Data & Navigation Options
### <u>Project Code</u>:
* Passing data from a parent component to a child component
#### `screens/CategoryRecipesScreen.js`