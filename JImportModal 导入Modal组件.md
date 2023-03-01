# JImportModal 导入Modal组件

> 导入Modal弹窗组件，用于列表页面导入excel功能。

## 代码演示

```vue
<template>
	<j-import-modal ref="importModal" :url="getImportUrl()" @ok="importOk"></j-import-modal>
</template>
<script>
	export default {
    methods: {
      handleImportXls() {
        this.$refs.importModal.show()
      },
      getImportUrl() {
         return '处理上传业务的后台地址'
      },
      importOk() {
        // 上传成功
      }
    }
  }
</script>
```

## api

### props

| 属性 | 说明     | 类型   | 必填 | 默认值 |
| ---- | -------- | ------ | ---- | ------ |
| url  | 后台地址 | string |      |        |

### 事件

| 事件名称 | 说明           | 回调参数   |
| -------- | -------------- | ---------- |
| ok       | 导入完成后调用 | function() |
