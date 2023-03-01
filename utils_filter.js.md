# utils/filter.js

定义了几个vue过滤器。

## 将整数部分逢三一断，逗号分割

```typescript
Vue.filter('NumberFormat', (value: string) => string)
```

## 日期格式化

接收一个pattern格式化字符串参数

```typescript
Vue.filter('dayjs', (value: string, pattern: string) => string)
```

## 日期格式化

接收一个pattern格式化字符串参数

```typescript
Vue.filter('moment', (value: string, pattern: string)=> string)
```

## 字符串超长截取省略号显示

接收一个字符串最长长度参数

```typescript
Vue.filter('ellipsis', (value: string, vlength: number)=> string)
```
