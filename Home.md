# Welcome to the linkedin-clone wiki!

Learning is fun that's why this project. I loved the support and resources got from LinkedIn network. After learning the core concepts of React and Redux I wanted to build a full project with it. I choose to clone linked in. There were a plenty of tutorials out there for the same, picked one from cleverprogrammer. Here is my leanings alone with the architecture.

## setting up redux.
 Once install redux using `npm i react-redux` we can start using it.

1. install dependencies
2. create redux folder in src
3. create actions,constants,reducers folders in redux.
1. create store file in redux
2. create actionTypes file in constants and export an object that has all action type constants
2. create actionUser file in actions folder and export actiontypes with type nad payload
1. create userReducer in reducer folder along with index.js
    1. in userReducer set the initial state and return payloade state accordingly
    1. in index.js combine reducer
1. in index.js add provider

## Using firbase

1. install firebase.