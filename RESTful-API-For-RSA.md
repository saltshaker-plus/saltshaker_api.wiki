###### 获取RSA 私钥

```
Request
GET /saltshaker/api/v1.0/rsa

```

```
Response
HTTP/1.1 200 OK
Content-Type: application/json

{
    "data": "-----BEGIN PUBLIC KEY-----\nMIGfMA0GrerSqGSIbff3DQEBAQUAA4GNADCBiQKBgQC1eeVwkBRYxiiVtpFU617xVqzt\nqzkck31VHAWquJgfTBQeHnA76Fi2dikSFYONP2s/TDC4La2BgtHCTch/V+70Sv7D\nmPiwaVWgMVMutK3ohNWdbm3diptwtnEpPDJk9iRfYTzJ5auh1xYp8WS5hiZN0AmY\nhq7+VeUQP0MeR1HAlwIDAQAB\n-----END PUBLIC KEY-----",
    "status": true,
    "message": ""
}
```