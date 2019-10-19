## Required Installations

* Node JS - https://nodejs.org/en/download/

## Create a React App

### Run:

```
npx create-react-app tetris
cd tetris
npm start
```

See [create-react-app documentation](https://reactjs.org/docs/create-a-new-react-app.html#create-react-app) for more information.

## Directory Setup

Create the following directories:

```
cd src/ && mkdir actions components containers reducers root store
```

In addition, remove the files: `App.css`, `App.js`, `App.test.js`, `logo.svg`, `serviceWorker.js`

This should result in:

```
tetris
├── README.md
├── node_modules
├── package.json
├── .gitignore
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── actions
    ├── components
    ├── containers
    ├── reducers
    ├── root
    ├── store
    ├── index.css
    └── index.js
```

## Install Dependencies

Install the following dependencies:

```
npm install --save react-redux redux redux-logger prop-types
```

## Write Boilerplate Files

### Create `reducers/index.js`

```javascript
import {combineReducers} from 'redux'

const rootReducer = combineReducers({
//TODO: reducers will be added here later
});

export default rootReducer

```

### Create `store/index.js`

```javascript
import { createStore, applyMiddleware } from 'redux'
import { createLogger } from 'redux-logger'
import rootReducer from '../reducers'

const loggerMiddleware = createLogger();

export default function configureStore(preloadedState) {
  return createStore(
    rootReducer,
    preloadedState,
    applyMiddleware(loggerMiddleware)
  )
}

```

### Create `root/index.js`

```javascript
import React, { Component } from 'react'
import { Provider } from 'react-redux'
import configureStore from '../store'

const store = configureStore();

export default class Root extends Component {
  render() {
    return (
      <Provider store={store}>
        //TODO: content will go here...
        TESTING...
      </Provider>
    )
  }
}

```

### Finally, replace the contents of `index.js` with the following

```javascript
import './index.css';
import React from 'react'
import { render } from 'react-dom'
import Root from './root'

render(<Root />, document.getElementById('root'));

```

## Run the App

Now, you can start your application with `npm start`, navigate to [localhost:3000](http://localhost:3000/) and you should see a page that says `TESTING...`

## Check your work

Compare your project with tag [v0.0.1](https://github.com/leahthecatlady/tetris/tree/v0.0.1)