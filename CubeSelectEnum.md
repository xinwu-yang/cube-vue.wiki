# CubeSelectEnum 枚举选择器

> 枚举选择器组件，是一个下拉选择框组件，配合后端枚举数据使用。

## 代码演示

```vue
<template>
	<cube-select-enum
  	enum="package.path.enum"
    placeholder="请选择"
    :multi="false"
    :value="selectedValue"
    @change="handleChange"
	></cube-select-enum>
</template>
<script>
	export default {
    data() {
      return {
        selectedValue: ''
      }
    },
    
    methods: {
      handleChange(value) {
        this.selectedValue = value
      }
    }
  }
</script>
```

## api

### props

| 属性        | 说明           | 类型             | 必填 | 默认值 |
| ----------- | -------------- | ---------------- | ---- | ------ |
| enum        | 枚举名称       | string           | ✔️    |        |
| multi       | 是否多选       | boolean          |      | false  |
| placeholder | 选择框默认文字 | string           |      | 请选择 |
| disabled    | 是否禁用       | boolean          |      | false  |
| value       | 值             | string \| number |      |        |

### 事件

| 事件名称 | 说明       | 回调参数        |
| -------- | ---------- | --------------- |
| change   | 选中后调用 | function(value) |

