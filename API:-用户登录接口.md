## API

> 用户登录接口。

## URL

`/api/backend/user/login/`

## Auth

`true`

## Request

### Method

`POST`

### Params

| Param    | Type | Require | Comment   |
|----------|------|---------|-----------|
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

