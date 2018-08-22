### Request

```
GET /inline/{id}
```

Name  | Description
------|-----------
{id}  | 文件的唯一标识符

### Response (if found)

```
200 OK
Content-Type        : application/octet-stream
Content-Length      : {len}
Content-Disposition : attachment; filename="{file-name}.{ext}"

:FILE-DATA
```
> 注：Content-Disposition 值中参数 filename 的值必需用双引号引住，并且必须使用 ISO-8859-1 字符编码（RFC2183）。
Content-Type 的值优先使用文件具体的 MIME 类型（参考[这里](https://www.iana.org/assignments/media-types/media-types.xhtml)）
，最后才考虑使用 application/octet-stream。

Name  | Description
------|-----------
{len} | 文件的实际大小，单位为字节
{file-name}.{ext} | 文件的原始文件名和扩展名，不含路径

### Response (if not found)

```
404 Not Found
```