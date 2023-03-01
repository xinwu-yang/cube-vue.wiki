# JEllipsis 字符串截取组件

> 遇到超长文本展示，通过此标签可以截取省略号显示，鼠标放置会提示全文本。

## 代码演示

```vue
<template>
	<j-ellipsis :value="text" :length="25" />
</template>
<script>
	export default {
    data() {
      return {
        text: '长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本长文本'
      }
    }
  }
</script>
```

## api

### props

| 属性  | 说明     | 类型   | 必填 | 默认值 |
| ----- | -------- | ------ | ---- | ------ |
| value | 值       | string | ✔️    |        |
|       | 最大长度 | number |      | 25     |

