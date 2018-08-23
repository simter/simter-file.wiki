### Request

```
GET /parent/{puid}/{subgroup}
```

Name    | Description
--------|-----------
puid    | 业务模块的唯一标识
subgroup| 业务模块的子分类，为空时返回指定 puid 模块下的所有附件信息

### Response

```
200 OK
Content-Type : application/json;charset=utf-8

[{id, name, ext, size, uploadOn, uploader}, ...]
```
默认按上传时间逆序排序

Name    | Description
--------|-----------
id      | 文件的唯一标识符
name    | 文件名称，不包含扩展名
ext     | 文件扩展名，不包含点符号
size    | 文件大小，单位字节
uploadOn| 上传时间
uploader| 上传者