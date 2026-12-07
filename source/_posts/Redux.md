---
title: Redux
top: false
cover: /medias/featureimages/4.jpg
toc: true
mathjax: false
abbrlink: 28096
date: 2021-03-03 00:00:00
updated: 2021-03-03 00:00:00
password:
summary:
tags:
- Redux
categories:
- Redux
---

## Redux适用场景(多交互、多数据源)

1.  用户的使用方式复杂
    
2.  不同身份的用户有不同的使用方式（比如普通用户和管理员）
    
3.  多个用户之间可以协作
    
4.  与服务器大量交互，或者使用了WebSocket
    
5.  View要从多个来源获取数据
    

从组件角度看，如果你的应用有以下场景，可以考虑使用 Redux。

1.某个组件的状态，需要共享

2.某个状态需要在任何地方都可以拿到

3.一个组件需要改变全局状态

4.一个组件需要改变另一个组件的状态

总之，如果你的应用没那么复杂，就没必要用Redux。另一方面，Redux 只是 Web 架构的一种解决方案，也可以选择其他方案.

## Redux的设计思想

Redux 的设计思想很简单，就两句话。

（1）Web 应用是一个状态机，视图与状态是一一对应的。

（2）所有的状态，保存在一个对象里面。

## Redux的基本概念和 API

**1.Store**

Store 就是保存数据的地方，你可以把它看成一个容器。整个应用只能有一个 Store。

**如何生成store?**

Readux提供了一个createStore这样一个函数，是用来生成Store的

```js
ipmort {createStore} from  "redux"
const store =createStore(fn)
```

上面代码中，createStore函数接受另一个函数作为参数，返回新生成的 Store 对象。

**2.State**

Store对象包含所有数据。如果想得到某个时点的数据，就要对 Store 生成快照。这种时点的数据集合，就叫做 State。

简单点说：State是Store所有数据在某一时刻数据集合的快照

**如何获取 当前时刻的 State？**

当前时刻的 State，可以通过state.getState()拿到。

```js
import { createStore } from 'redux';
const store = createStore(fn);

const state = store.getState();//store.getState()获取 当前时刻的 State
```

Redux 规定， 一个 State 对应一个 View。只要 State 相同，View 就相同。你知道 State，就知道 View 是什么样，反之亦然。

**3.Action(动作的意思)**

刚刚有说到，只要 State 相同，View 就相同。很明显可以得知State和View存在互相影响关系，换句话说就是State 的变化，会导致 View 的变化。

但是，用户接触不到 State，只能接触到 View。所以，State 的变化必须是 View 导致的。Action 就是 View 发出的通知，表示 State 应该要发生变化了。

Action 是一个对象。其中的type属性是必须的，表示 Action 的名称。其他属性可以自由设置，

```js
例子1，
const action = {
  type: 'ADD_TODO',
  payload: 'Learn Redux'
};
```

上面代码中，Action 的名称是ADD\_TODO，它携带的信息是字符串Learn Redux。

可以这样理解，Action 描述当前发生的事情。改变 State 的唯一办法，就是使用 Action。它会运送数据到 Store。

**4.Action Creator**

View 要发送多少种消息，就会有多少种 Action。如果都手写，会很麻烦。可以定义一个函数来生成 Action，这个函数就叫 Action Creator。

```js
const ADD_TODO = '添加 TODO';

function addTodo(text) {
  return {
    type: ADD_TODO,
    text
  }
}

const action = addTodo('Learn Redux');
```

上面代码中，addTodo函数就是一个 Action Creator。

**5.store.dispatch()：触发Action(动作)**

刚刚有说到，改变 State 的唯一办法，就是使用 Action。那么如何来使用Action呢

**使用Action**

store.dispatch()是View发出的Action的唯一方法

```js
import { createStore } from 'redux';
const store = createStore(fn);

store.dispatch({
  type: 'ADD_TODO',
  payload: 'Learn Redux'
});
```

上面代码中，store.dispatch接受一个 Action 对象作为参数，将它发送出去。

结合 Action Creator，这段代码可以改写如下。

```js
store.dispatch(addTodo('Learn Redux'));
```

**6.Reducer**

Store 收到 Action 以后，必须给出一个新的 State，这样 View 才会发生变化。这种 State 的计算过程就叫做 Reducer。

Reducer 是一个函数，它接受 Action 和当前 State 作为参数，返回一个新的 State。

```js

const reducer = function (state, action) {
  // ...
  return new_state;
};
```

整个应用的初始状态，可以作为 State 的默认值。下面是一个实际的例子。

```js
const defaultState = 0;
const reducer = (state = defaultState, action) => {
  switch (action.type) {
    case 'ADD':
      return state + action.payload;
    default: 
      return state;
  }
};

const state = reducer(1, {
  type: 'ADD',
  payload: 2
});
```

上面代码中，reducer函数收到名为ADD的 Action 以后，就返回一个新的 State，作为加法的计算结果。其他运算的逻辑（比如减法），也可以根据 Action 的不同来实现。

实际应用中，Reducer 函数不用像上面这样手动调用，store.dispatch方法会触发 Reducer 的自动执行。为此，Store 需要知道 Reducer 函数，做法就是在生成 Store 的时候，将 Reducer 传入createStore方法。

实际应用中，Reducer 函数不用像上面这样手动调用，store.dispatch方法会触发 Reducer 的自动执行。为此，Store 需要知道 Reducer 函数，做法就是在生成 Store 的时候，将 Reducer 传入createStore方法。

```js
import { createStore } from 'redux';
const store = createStore(reducer);
```

上面代码中，createStore接受 Reducer 作为参数，生成一个新的 Store。以后每当store.dispatch发送过来一个新的 Action，就会自动调用 Reducer，得到新的 State。

为什么这个函数叫做 Reducer 呢？因为它可以作为数组的reduce方法的参数。请看下面的例子，一系列 Action 对象按照顺序作为一个数组。

```js
const actions = [
  { type: 'ADD', payload: 0 },
  { type: 'ADD', payload: 1 },
  { type: 'ADD', payload: 2 }
];

const total = actions.reduce(reducer, 0); // 3
```

上面代码中，数组actions表示依次有三个 Action，分别是加0、加1和加2。数组的reduce方法接受 Reducer 函数作为参数，就可以直接得到最终的状态3。

## 纯函数

Reducer 函数最重要的特征是，它是一个纯函数。也就是说，只要是同样的输入，必定得到同样的输出。

纯函数是函数式编程的概念，必须遵守以下一些约束。

不得改写参数

不能调用系统 I/O 的API

不能调用Date.now()或者Math.random()等不纯的方法，因为每次会得到不一样的结果

由于 Reducer 是纯函数，就可以保证同样的State，必定得到同样的 View。但也正因为这一点，Reducer 函数里面不能改变 State，必须返回一个全新的对象，请参考下面的写法。

```js
// State 是一个对象
function reducer(state, action) {
  return Object.assign({}, state, { thingToChange });
  // 或者
  return { ...state, ...newState };
}

// State 是一个数组
function reducer(state, action) {
  return [...state, newItem];
```

最好把 State 对象设成只读。你没法改变它，要得到新的 State，唯一办法就是生成一个新对象。这样的好处是，任何时候，与某个 View 对应的 State 总是一个不变的对象

## store.subscribe():监听Store变化

Store 允许使用store.subscribe方法设置监听函数，一旦 State 发生变化，就自动执行这个函数。

```js
import { createStore } from 'redux';
const store = createStore(reducer);

store.subscribe(listener);
```

显然，只要把 View 的更新函数（对于 React 项目，就是组件的render方法或setState方法）放入listen，就会实现 View 的自动渲染。

store.subscribe方法返回一个函数，调用这个函数就可以解除监听。

```js
let unsubscribe = store.subscribe(() =>
  console.log(store.getState())
);

unsubscribe();
```

总结：Redux是一个用来管理数据状态和UI状态的JavaScript应用工具。可以帮我们更好的去管理数据，实现多个组件的状态共享。在react中，redux能够使各个组件的数据传递更加的方便。

redux的三大核心：

action：action可以说是一个动作，用来描述将要触发的事件。

state：单一数据源，用来存储我们的数据。

reducer：通过触发的action事件来改变state的值。
