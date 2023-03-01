# JInputPop 弹窗输入框组件

> 点击 input 框右侧图标后，弹出 pop 弹窗，其中包含一个 textarea 输入框。可以直接在 input 框中输入，也可以在 textarea 中输入。

<img src="../../assets/j-input-pop.png" alt="j-input-pop" style="zoom:50%;" /> <img src="../../assets/j-input-pop-2.png" alt="j-input-pop-2" style="zoom:50%;" />

## 代码演示

```vue
<template>
  <j-input-pop title="标题" v-model="value"></j-input-pop>
</template>
<script>
  export default {
    data() {
      return {
        value: ''
      }
    }
  }
</script>
```

## api

### props

| 属性           | 说明          | 类型    | 必填 | 默认值  |
| -------------- | ------------- | ------- | ---- | ------- |
| value(v-model) | 值            | string  |      |         |
| title          | 弹窗标题      | string  |      |         |
| position       | 弹窗出现位置  | string  |      | 'right' |
| height         | textarea 高度 | number  |      | 200     |
| width          | textarea 宽度 | number  |      | 150     |
| disabled       | 是否禁用      | boolean |      | false   |

### 事件

| 事件名称 | 说明         | 回调参数        |
| -------- | ------------ | --------------- |
| change   | 值变化时调用 | function(value) |
