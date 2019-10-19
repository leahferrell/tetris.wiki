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