## API

> 保存用户信息接口。

## URL

`/api/backend/user/save`

## Auth

`true`

## Request

### Method

`POST`

### Params

| Param    | Type | Require | Comment   |
|----------|------|---------|-----------|
| id     | Int  | *       | 用户id，为0或为空为新增，大于0则为更新  |
| user_name     | string  |        | 用户名 |
| user_pass     | string  |        | 密码 |

## Response

### Params

- `user: Object`


### Demo

``` json
{
  "errno": 0,
  "errmsg": "",
  "data": {
      "info":{
        "id":1,
        "user_name":"maomeng",
        "cre_time":"2019-05-24 23:59:00",
        "is_super_user":true,
        "last_login_ip":"127.0.0.1",
        "last_login_time":"2019-05-24 23:59:00",
        "group_id":1,
        "status":1,
        "create_by":"maomeng_admin"
      }
  }
}
```

