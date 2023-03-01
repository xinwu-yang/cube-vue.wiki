# JSelectPosition 职务选择组件

> 职务选择组件，点击选择按钮，在表格弹窗中选择职务。

## 代码演示

```vue
<template>
	<j-select-position v-model="value"></j-select-position>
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

| 属性           | 说明                 | 类型    | 必填 | 默认值   |
| -------------- | -------------------- | ------- | ---- | -------- |
| value(v-model) | 值                   | any     |      |          |
| placeholder    | 默认文字             | string  |      | '请选择' |
| disabled       | 是否禁用             | boolean |      | false    |
| multiple       | 是否多选             | boolean |      | false    |
| valueKey       | 自定义用于存储的字段 | string  |      | 'code'   |
| displayKey     | 自定义用于展示的字段 | string  |      | 'name'   |
