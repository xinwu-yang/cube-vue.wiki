# utils/hasPermission.js

v-has指令，判断用户是否有相应按钮权限，结合数据权限规则配置使用，达到控制dom元素显隐或禁用的功能。

```html
<div v-has='user:add'>添加</div>
```