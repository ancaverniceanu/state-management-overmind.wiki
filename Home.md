How to

1. **Start by defining both state and actions inside the createOvermind function call** (equivalent with Redux `createStore`). **Next, create a hook by using Overmind’s Hook API to expose context for components**. In Overmind, actions are a function with the first parameter injected, much like reducer. But instead of injecting the previous state, Overmind injects the context object, which holds our app’s state, effects, and actions.

```javascript
import { createOvermind } from 'overmind';
import { createHook } from 'overmind-react';
export const useOvermind = createHook();

export const overmind = createOvermind({
  state: {
    currentStep: 1,
  },
  actions: {
    updateStep({ state }, step) {
      state.currentStep = step;
    },
  },
});

export const useOvermind = createHook();
```

2. **Now you can use state and actions inside your component.**

```javascript
const App = () => {
  const { state, actions } = useOvermind();
  const _next = () => {
    let step = state.currentStep;
    actions.updateStep(step + 1);
};
```

3. **Finally, just like in Redux, we need to pass the overmind object into Provider component.**

```javascript
import { Provider } from 'overmind-react';
import { overmind } from './overmind';
import App from './App';
ReactDOM.render(
  <Provider value={overmind}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

Nice comparison between Redux and Overmind.js here: https://blog.bitsrc.io/making-state-management-easier-with-overmindjs-5fcdd87e8c8e

Codesandbox simple todo example: https://codesandbox.io/s/overmind-todomvc-typescript-39h7y?fontsize=14
