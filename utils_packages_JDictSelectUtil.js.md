# utils/packages/JDictSelectUtil.js

字典相关工具函数

## 获取字典数组

```javascript
/**
 * @param dictCode 字典Code
 * @return List<Map>
 */
initDictOptions(dictCode: string) => array
```

## 字典值替换文本通用方法

```javascript
/**
 * @param dictOptions  字典数组
 * @param text  字典值
 * @return String
 */
filterDictText(dictOptions: array, text: string | number) => string
```

## 字典值替换文本通用方法(多选)

```javascript
/**
 * @param dictOptions  字典数组
 * @param text  字典值
 * @return String
 */
filterMultiDictText(dictOptions: array, text: string) => string
```

## 翻译字段值对应的文本

```javascript
/**
 * @param dictCode 字典Code
 * @param key 字典值
 * @returns string
 */
filterDictTextByCache(dictCode: string, key: string | number) => string 
```

## 通过code获取字典数组

```javascript
/**
 * @param dictCode 字典Code
 * @param params 请求参数
 * @returns array
 */
getDictItems(dictCode: string, params: object) => array
```