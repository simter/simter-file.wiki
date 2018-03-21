### Request

经典的 `<input type="file">` 表单提交方式。

```
POST /
Content-Type        : multipart/form-data; boundary=----{boundary}
Content-Length      : {len}

------{boundary}
Content-Disposition: form-data; name="{input-name}"; filename="{file-name}.{ext}"
Content-Type: {media-type}

{file-data}
------{boundary}
Content-Disposition: form-data; name="puid"

{puid}
------{boundary}
Content-Disposition: form-data; name="subgroup"

{subgroup}
------{boundary}--

```

Name  | Description
------|-----------
{boundary} | 随机生成的 boundary
{len} | 表单提交的 Body 大小，单位为字节
{input-name} | 提交的表单中 input 控件的名称
{file-name}.{ext} | 上传文件的原始文件名和扩展名，不含路径
{media-type} | 上传文件的媒体类型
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