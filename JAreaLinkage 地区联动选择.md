# JAreaLinkage 地区联动选择

> 省市区联动选择组件。

## 代码演示

```vue
<template>
	<j-area-linkage v-model="value"></j-area-linkage>
</template>
<script>
	export default {
    data() {
      return {
        value: ''
      }
    },
    
    methods: {
      handleChange(value) {
        console.log('选择结果', value)
      }
    }
  }
</script>
```

## api

### props

| 属性  | 说明                     | 类型                  | 必填 | 默认值 |
| ----- | ------------------------ | --------------------- | ---- | ------ |
| value | 值                       | string                |      |        |
| type  | 组件类型，下拉选择或级联 | 'select' \|'cascader' |      |        |
| width | 宽度                     | string                |      | '100%' |

### 事件

| 事件名称 | 说明       | 回调参数        |
| -------- | ---------- | --------------- |
| change   | 选中后调用 | function(value) |

