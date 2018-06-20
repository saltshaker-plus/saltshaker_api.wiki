###### 获取指定产品Dashboard Grains 统计 可以传递的参数(os、saltversion、kernelrelease、manufacturer、productname、num_cpus、cpu_model、mem_total)

```
Request
GET /saltshaker/api/v1.0/dashboard/grains/os?product_id=p-4bc4a5b83bd011e8aa0e000c298454d8

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "legendData": [
            "CentOS 7.3.1611"
        ],
        "seriesData": [
            {
                "name": "CentOS 7.3.1611",
                "value": 2
            }
        ]
    },
    "status": true,
    "message": ""
}
```
###### 获取指定产品Dashboard Title

```
Request
GET /saltshaker/api/v1.0/dashboard/title?product_id=p-4bc4a5b83bd011e8aa0e000c298454d8

```
```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": {
        "minion": 2,
        "job": 5,
        "event": 1357
    },
    "status": true,
    "message": ""
}
```