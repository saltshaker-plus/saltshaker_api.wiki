###### 获取指定产品的组信息

```
Request
GET /saltshaker/api/v1.0/groups?product_id=p-bbfc8b5221d611e894b0000c298454d8

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "groups": {
        "groups": [
            {
                "id": "g-60e2f3f22b1b11e886cb000c298454d8",
                "name": "test01",
                "product_id": "p-bbfc8b5221d611e894b0000c298454d8",
                "description": ""
            }
        ]
    }
}
```

###### 添加角色

```
Request
POST /saltshaker/api/v1.0/groups

```
```
POST Body
{
	"name": "test01",
	"product_id": "p-bbfc8b5221d611e894b0000c298454d8"
}
```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "status": true,
    "message": ""
}
```
###### 删除角色

```
Request
DELETE /saltshaker/api/v1.0/groups/g-42fcb22e28fa11e8a7e3000c298454d8

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "status": true,
    "message": ""
}
```
###### 修改角色

```
Request
PUT /saltshaker/api/v1.0/groups/g-42fcb22e28fa11e8a7e3000c298454d8
```
```
PUT Body
{
	"name": "test01",
	"product_id": "p-bbfc8b5221d611e894b0000c298454d8"
}
```
```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "status": true,
    "message": ""
}
```