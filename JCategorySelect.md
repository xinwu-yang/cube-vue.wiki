
# JCategorySelect 分类字典选择组件

> 分类字典选择器，使用需事先在 `系统管理 --> 分类字典` 处配置字典。

![](./media/202206/j-category-select-setting_1655710461.png)

效果预览
![](./media/202206/j-category-select-preview_1655710404.png)

## 代码演示

```vue
<template>
  <j-category-select v-model="value" pcode="A01" placeholder="请选择内容" :loadTriggleChange="true" back="test" @change="handleChange"></j-category-select>
</template>
<script>
  export default {
    data() {
      return {
        value: ''
      }
    },

    methods: {
      handleChange(value, obj) {
        // 如果设置了 back 属性，则obj中会有 back 的值作为key
      }
    }
  }
</script>
```

## api

### props

| 属性              | 说明                                       | 类型    | 必填 | 默认值   |
| ----------------- | ------------------------------------------ | ------- | ---- | -------- |
| value(v-model)    | 值                                         | string  |      | ''       |
| placeholder       | 占位文字                                   | string  |      | '请选择' |
| disabled          | 是否禁用                                   | boolean |      | false    |
| condition         | 查询条件，传一个 JSON 字符串               | string  |      | ''       |
| multiple          | 是否多选                                   | boolean |      | false    |
| loadTriggleChange | 值变化后是否执行 change                    | boolean |      | false    |
| pid               | 父级 id                                    | string  |      | ''       |
| pcode             | 起始选择 code                              | string  |      | ''       |
| back              | 格外返回的 key，设置后 change 事件会多返回 | string  |      | ''       |

### 事件

| 事件名称 | 说明         | 回调参数                                       |
| -------- | ------------ | ---------------------------------------------- |
| change   | 值变化后调用 | function(value: string, obj: { back: object }) |
