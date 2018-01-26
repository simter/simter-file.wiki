### Request

```
GET /{id}
```

Name  | Description
------|-----------
{id}  | 文件的唯一标识符

### Response

```
200 OK
Content-Type        : application/octet-stream
Content-Length      : {len}
Content-Disposition : attachment; filename="{file-name}.{ext}"
```

Name  | Description
------|-----------
{len} | 文件的实际大小，单位为字节
{file-name}.{ext} | 文件的原始文件名和扩展名，不含路径