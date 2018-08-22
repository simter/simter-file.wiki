### Request

```
GET /parent/{puid}/{subgroup}
```

Name    | Description
--------|-----------
puid    | 业务模块的唯一标识，可选，默认为 0
subgroup| 业务模块的子分类，可选，默认为 0

### Response

```
200 OK
Content-Type : application/json;charset=utf-8

[{id, path, name, ext, size, uploadOn, uploader, fileName}, ...]

```
默认按文件名称升序排序

Name    | Description
--------|-----------
id      | 文件的唯一标识符
path    | 文件路径
name    | 文件名称，不包含扩展名
ext     | 文件扩展名，不包含点符号
size    | 文件大小，单位字节
uploadOn| 上传时间
uploader| 上传者
fileName| 文件名称，包含扩展名