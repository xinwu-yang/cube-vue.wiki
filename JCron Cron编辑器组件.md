# JCron Cron编辑器组件

> cron表达式编辑组件，通过简单的人类语言选择配置，生成cron表达式。

## 代码演示

```vue
<template>
	<j-cron v-model="cronExpression"/>
</template>
<script>
	export default {
    data() {
      return {
        cronExpression: '* * * * * ? *'
      }
    }
  }
</script>
```

## api

### props

| 属性           | 说明       | 类型   | 必填 | 默认值 |
| -------------- | ---------- | ------ | ---- | ------ |
| value(v-model) | cron表达式 | string |      |        |

### 事件

| 事件名称 | 说明           | 回调参数        |
| -------- | -------------- | --------------- |
| change   | 点击确定后调用 | function(value) |

