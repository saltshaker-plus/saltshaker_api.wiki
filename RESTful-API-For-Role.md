###### 获取角色信息

```
Request
GET /saltshaker/api/v1.0/role

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "roles": {
        "role": [
            {
                "id": "r-4f24769c28c611e8a7e3000c298454d8",
                "name": "超级管理员",
                "description": "所有权限"
            },
            {
                "id": "r-3d13ab3028cb11e8a7e3000c298454d8",
                "name": "产品线管理员",
                "description": "管理产品线"
            }
        ]
    }
}
```

###### 添加角色

```
Request
POST /saltshaker/api/v1.0/role

```
```
POST Body
{
	"name":"产品线管理员",
	"description": "管理产品线"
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