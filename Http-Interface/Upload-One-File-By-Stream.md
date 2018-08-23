### Request

使用 "application/octet-stream" 方式上传文件。

```
POST /?puid={puid}&subgroup={subgroup}
Content-Type        : application/octet-stream
Content-Length      : {len}
Content-Disposition : {file-name}

{file-data}
```

Name  | Description
------|-----------
{len} | 上传文件的大小，单位为字节
{file-name} | 上传的文件名
{file-data} | 文件数据
{puid} | 业务模块的唯一标识，可选，默认为 0
{subgroup} | 业务模块的子分类，可选，默认为 0

### Response

```
204 No Content
Location : /{id}
```

Name  | Description
------|-----------
{id}  | 服务器分配给上传文件的唯一标识符