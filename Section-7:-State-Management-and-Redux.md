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

