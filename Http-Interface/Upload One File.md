### Request

经典的 `<input type="file">` 表单提交方式。

```
POST /
Content-Type        : application/octet-stream
Content-Length      : {len}
Content-Disposition : attachment; filename="{file-name}.{ext}"
```

Name  | Description
------|-----------
{len} | 上传文件的实际大小，单位为字节
{file-name}.{ext} | 上传文件的原始文件名和扩展名，不含路径

### Response

```
204 No Content
Content-Type : application/json;charset=utf-8
Location     : /{id}
```

Name  | Description
------|-----------
{id}  | 服务器分配给上传文件的唯一标识符