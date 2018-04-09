###### 执行shell命令

```
Request
POST /saltshaker/api/v1.0/execute/shell?product_id=p-4bc4a5b83bd011e8aa0e000c298454d8

```
```
POST Body
{
	"minion_id":["10.10.10.22","10.10.10.23"],
	"command":"uptime"
}
```
```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "result": {
        "10.10.10.22": " 19:44:53 up 126 days,  8:42,  1 user,  load average: 0.00, 0.01, 0.05",
        "10.10.10.23": " 19:44:53 up 126 days,  8:34,  1 user,  load average: 0.01, 0.02, 0.05"
    },
    "command": "Command: uptime",
    "line": "##################################################",
    "minion_count": "Total: 2",
    "cmd_succeed": "Succeed: 2",
    "cmd_failure": "Failure: 0",
    "failure_minion": "Failure_Minion: ",
    "status": true,
    "message": ""
}
```
###### 执行sls

```
Request
POST /saltshaker/api/v1.0/execute/sls?product_id=p-4bc4a5b83bd011e8aa0e000c298454d8

```
```
POST Body
{
	"minion_id":["10.10.10.22","10.10.10.23"],
	"sls":"git_test"
}
```
```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "return": [
        {
            "10.10.10.23": {
                "cmd_|-Start_|-w_|-run": {
                    "comment": "Command \"w\" run",
                    "name": "w",
                    "start_time": "19:59:46.629693",
                    "result": true,
                    "duration": 14.476,
                    "__run_num__": 0,
                    "changes": {
                        "pid": 11381,
                        "retcode": 0,
                        "stderr": "",
                        "stdout": " 19:59:46 up 126 days,  8:57,  1 user,  load average: 0.00, 0.01, 0.05\nUSER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT\nyongpeng pts/0    10.55.21.253     16:24    1:40m  0.18s  0.00s sshd: yongpeng1 [priv]"
                    },
                    "__id__": "Start"
                }
            },
            "10.10.10.22": {
                "cmd_|-Start_|-w_|-run": {
                    "comment": "Command \"w\" run",
                    "name": "w",
                    "start_time": "19:59:47.626505",
                    "result": true,
                    "duration": 16.747,
                    "__run_num__": 0,
                    "changes": {
                        "pid": 2322,
                        "retcode": 0,
                        "stderr": "",
                        "stdout": " 19:59:47 up 126 days,  8:49,  1 user,  load average: 0.01, 0.02, 0.05\nUSER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT\nyongpeng pts/0    10.55.21.253     17:31    9:23   0.35s  0.00s sshd: yongpeng1 [priv]"
                    },
                    "__id__": "Start"
                }
            }
        }
    ],
    "status": true,
    "message": ""
}
```