# store/modules/app.js

设置项目状态

```javascript
state: {
  sidebar: {
    opened: true,
    withoutAnimation: false
  },
  device: 'desktop',
  firstOpen: true
}
```

```javascript
mutations: {
  SET_SIDEBAR_TYPE(state, opened)
  CLOSE_SIDEBAR(state, withoutAnimation)
  TOGGLE_DEVICE(state, device)
  Set_FirstOpen(state, firstOpen)
}
```

```javascript
actions: {
  setSidebar: (_, type)
}
```
