###### 获取指定Period Task信息

```
Request
GET /saltshaker/api/v1.0/period/t-87d4f516640811e8aae8000c298454d8

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "id": "t-87d4f516640811e8aae8000c298454d8",
        "sls": "",
        "cron": "",
        "date": "2018-05-26T16:00:00.000Z",
        "name": "task",
        "time": "05:05:05",
        "type": "sls",
        "shell": "",
        "module": "",
        "period": "period",
        "target": [
            "g-2b001f4e423111e89ff9000c298454d8",
            "g-fe0a5f5a4abd11e88d9d000c298454d8"
        ],
        "concurrent": 32,
        "product_id": "p-4bc4a5b83bd011e8aa0e000c298454d8",
        "description": "task"
    },
    "status": true,
    "message": ""
}
```
###### 获取指定产品线Period Task列表

```
Request
GET /saltshaker/api/v1.0/period?product_id=p-4bc4a5b83bd011e8aa0e000c298454d8

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": [
        {
            "id": "t-87d4f516640811e8aae8000c298454d8",
            "sls": "",
            "cron": "",
            "date": "2018-05-26T16:00:00.000Z",
            "name": "task",
            "time": "05:05:05",
            "type": "sls",
            "shell": "",
            "module": "",
            "period": "period",
            "target": [
                {
                    "id": "g-2b001f4e423111e89ff9000c298454d8",
                    "name": "xidan01"
                },
                {
                    "id": "g-fe0a5f5a4abd11e88d9d000c298454d8",
                    "name": "xidan02"
                }
            ],
            "concurrent": 32,
            "product_id": "p-4bc4a5b83bd011e8aa0e000c298454d8",
            "description": "task"
        },
        {
            "id": "t-f18ef406640911e8aae8000c298454d8",
            "sls": "",
            "cron": "",
            "date": "2018-05-30T16:00:00.000Z",
            "name": "erer",
            "time": "05:05:05",
            "type": "sls",
            "shell": "",
            "module": "",
            "period": "once",
            "target": [
                {
                    "id": "g-25ba977e49ae11e89eb0000c298454d8",
                    "name": "xidan03"
                }
            ],
            "concurrent": 3,
            "product_id": "p-4bc4a5b83bd011e8aa0e000c298454d8",
            "description": "erer"
        }
    ],
    "status": true,
    "message": ""
}
```