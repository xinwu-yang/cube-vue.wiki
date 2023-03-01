# utils/vueBus.js

*Vue*.prototype.$bus 中央事件总线

## 发送事件

```javascript
this.$bus.$emit(eventName, value)
```

## 接收事件

```javascript
this.$bus.$on(eventName, value => {})
```

## 关闭事件

```javascript
this.$bus.$off(eventName)
```