# api/manage.js

http请求封装，其中包含了

## get请求

```typescript
getAction(url: string, params: any) => promise
```

## post请求

```typescript
postAction(url: string, params: any) => promise
```

## put请求

```typescript
putAction(url: string, params: any) => promise
```

## delete请求

```typescript
deleteAction(url: string, params: any) => promise
```

## put或post请求

```typescript
httpAction(url: string, params: any, method: 'put' | 'post') => promise
```

## 下载文件，用于excel导出

```typescript
downFile(url: string, params: any) => promise
```

## 下载文件

```typescript
downloadFile(url: string, fileName: string, params: any) => promise
```

## 上传文件

```typescript
uploadAction(url: string, params: any) => promise
```

## 获取文件服务访问路径

```typescript
getFileAccessHttpUrl(path: string, prefix: string) => promise
```