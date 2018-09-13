### Request

```
Delete /{ids}
```

Name  | Description
------|-----------
{ids} | 文件的唯一标识符，多个时用","分开

### Response

删除成功返回：

```
204 No Content
```

如果要删除的 ID 在系统中并不存在，直接忽略并按删除成功处理。