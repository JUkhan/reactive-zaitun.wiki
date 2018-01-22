# reactive-zaitun
Zaitun is a functional reactive framework for front-end application development either in JavaScript or a language like TypeScript that compiles to JavaScript.

Zaitun uses [Elm Architecture](https://guide.elm-lang.org/architecture/) for component development and [Rxjs](http://reactivex.io/rxjs/) to make the component reactive and [Snabbdom](https://github.com/snabbdom/snabbdom) to render the view of a component

## Quick start
```sh
git clone https://github.com/JUkhan/zaitun-starter-kit-typescript.git quickstart
cd quickstart
npm install
npm start
npm run build:prod
Browse http://localhost:8080

npm run test
```

## The Basic Pattern
The logic of every Zaitun component will break up into three cleanly separated parts:

- `init` - the state of your component(to create a state from scratch)
- `view` - a way to view your state as HTML
- `update` - a way to update your state

Zaitun allows a functional way or an Object-oriented way to develop a component.

Functional way

```javascript
function init(){

}
function view({model, dispatch}){

}
function update(model, action){

}

```
Object-oriented way

```javascript
class Component{
    init(){

    }
    view({model, dispatch}){

    }
    update(model, action){

    }
}

```
`All the examples here in this tutorial goes through functional way`

## A basic counter component
The counter component is defined in its own module ‘counter.ts’
```javascript

import {Action, ViewObj} from 'zaitun';
import { span, button } from 'zaitun/dom';

const INCREMENT='inc';
const DECREMENT='dec';

function init() {
    return { count: 0}
}
function view({ model, dispatch }:ViewObj) {

    return span([
        button({
            on: {
                click: e => dispatch({ type: INCREMENT })
            }
        }, '+'),        
        button({
            on: {
                click: e => dispatch({ type: DECREMENT })
            }
        },'-'),
        span(model.count)
    ]);
}
function update(model: any, action: Action) {

    switch (action.type) {
        case INCREMENT: return { count: model.count + 1};
        case DECREMENT: return { count: model.count - 1};            
        default:return model;
    }
}
export default { init, view, update, actions:{INCREMENT, DECREMENT } }


```

The counter component is defined by the following properties
- Model : initial state coming from init function {count:0}
- View : provides the user with 2 buttons in order to increment/decrement a counter , and a text that shows the current count.
- Update : sensible to 2 actions : INCREMENT and DECREMENT that increments or decrements the counter value 

## Run the Counter component -  'main.ts'
```javascript

import {bootstrap} from 'zaitun';
import Counter from './counter';

 bootstrap({
  containerDom:'#app',
  mainComponent:Counter,
  devTool:true
});

```
