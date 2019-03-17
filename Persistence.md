# Persistence Tips
If you want to persist and rehydrate changes of the state.
[Full Example](https://github.com/dai-shi/react-hooks-global-state/tree/master/examples/13_persistence)

## Quickstart

1. Define a storage key

```javascript
const persistenceKey = 'my_cool_app_persistence'
```


2. Replace Reducer
This will save the changes into localstorage.

```javascript
// Before
export const { GlobalStateProvider, dispatch, useGlobalState } = createStore(myReducer, initialState)


// After
const persistentReducer = (state, action) => {
	const mutated = myReducer(state, action)
	localStorage.setItem(persistenceKey, JSON.stringify(mutated))
	return mutated
}
export const { GlobalStateProvider, dispatch, useGlobalState } = createStore(persistentReducer, initialState)
```


3. Rehydrate on startup

```javascript
// Before
const initialState = { counter: 0 }


// After
const firstState = { counter: 0 }

const initialStringFromStorage = localStorage.getItem(persistenceKey)
const initialState = initialStringFromStorage === null
	? firstState
	: JSON.parse(initialStringFromStorage)
```

Done 🚀