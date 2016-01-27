yggdrasil-backend提供了一组RESTful API用于管理, 位于`/api`下. 使用json传输数据, `Content-Type`为`application/json; charset=utf-8`. 如果调用成功则返回http状态码200, 失败则返回4xx或5xx, 以及以下格式的错误信息
```
{
  "errorCode" : <错误码>,
  "error" : "<对错误的描述>",
  "stacktrace" : "<发生该错误时的stacktrace, 只有在开启security.showStacktrace后才会包含>"
}
```
其中`errorCode`与http状态码相对应, 如400代表请求格式或参数有误, 403代表拒绝访问, 409代表资源存在冲突, 500代表服务器出现内部错误等等. 例如, 下面是一个Not Found错误的信息:
```json
{
  "errorCode" : 404,
  "error" : "HTTP 404 Not Found"
}
```

## 账号API
### 查询账号
请求方法及路径: `GET /api/accounts`

返回格式:
```
[
  "账号id1",
  "账号id2",
  ...
]
```
可以在URL的Query中指定查询参数, 如果没有指定任何参数, 则认为是查询所有账号.

|key        |例子                                                                                               |
|-----------|---------------------------------------------------------------------------------------------------|
|accessToken|`accessToken=abcdefg`查询accessToken为abcdefg的账号, 不能为空串, 例如`accessToken=`就不合法            |
|clientToken|`clientToken=1234567`查询clientToken为1234567的账号, 不能为空串, 例如`clientToken=`就不合法            |
|banned     |`banned=true`查询被封禁的账号, `banned=false`查询未被封禁的账户                                        |
|twitchToken|`twitchToken=1a2b3c4d`查询twitchToken为1a2b3c4d的用户, 空串则代表没有绑定twitch的账户(如`twitchToken=`) |

例如, `/api/accounts?banned=false&twitchToken=` 就查询了所有没被封禁且没绑定twitch的用户.

### 查询某个账号的信息
请求方法和路径: `GET /api/accounts/<账号id>`

如果成功, 则返回账号的完整信息. 如果账号不存在则返回404.

返回格式:
```
{
  "id" : "<账号id>",
  "banned" : <有没有被封禁(true/false)>,
  "twitchToken" : "<twitchToken, 没有绑定twitch则为空串>",
  "profiles" : [ // 该账户的角色列表
    "<角色1的uuid>",
    "<角色2的uuid>",
    ...
  ],
  "selectedProfile" : "<目前选择的角色的uuid>"
}
```

### 新建账号
请求方法和路径: `POST /api/accounts`

请求格式:
```
{
  "id" : "<账号id>",
  "banned" : <有没有被封禁(true/false), 可选, 默认false>,
  "twitchToken" : "<twitchToken, 没有绑定twitch则为空串, 可选, 默认为空>"
}
```
如果创建成功, 则返回新账号的完整信息, 返回格式同`GET /api/accounts/<账号id>`. 如果账号已存在, 则返回409.

### 更新账号信息
请求方法和路径: `POST /api/accounts/<账号id>`

请求格式:
```
{
  "banned" : <是否封禁(true/false), 可选>,
  "twitchToken" : "<twitchToken, 空代表未绑定twitch, 可选>"
  "selectedProfile" : "<要选择的角色的uuid, 空代表不选择任何一个角色, 可选>"
}
```
如果成功更新, 则返回更新后账号的信息, 返回格式同`GET /api/accounts/<账号id>`. 如果账号不存在, 返回404. 如果要选择的角色不存在, 则返回400, 若要选择的角色并不属于该账号, 返回409.

### 删除账号
请求方法和路径: `DELETE /api/accounts/<账号id>`

如果删除成功则返回204 No Content. 若账号不存在则返回404.