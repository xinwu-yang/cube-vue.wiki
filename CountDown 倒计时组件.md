# CountDown 倒计时组件

> 倒计时组件，接受截止时间和格式化函数。

## 代码演示

```vue
<template>
	<count-down target="2022-12-31 23:59:59" :onEnd="handleEnd"></count-down>
</template>
<script>
  export default {
    methods: {
      handleEnd() {
        console.log('倒计时结束')
      }
    }
  }
</script>
```

## api

### props

| 属性   | 说明               | 类型                         | 必填 | 默认值 |
| ------ | ------------------ | ---------------------------- | ---- | ------ |
| format | 格式化函数         | Function                     |      |        |
| target | 目标时间(截止时间) | Date \| Number \| DateString | ✔️    |        |
| onEnd  | 结束时的回调函数   | Function                     |      |        |

