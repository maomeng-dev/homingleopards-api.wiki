## API

> 获取用户信息接口。

## URL

`/api/backend/user/info`

## Auth

`true`

## Request

### Method

`GET`

### Params

| Param    | Type | Require | Comment   |
|----------|------|---------|-----------|
| id     | Int  | *       | 用户id  |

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
        "user_name":"konrumi",
        "nickname":"赤赤赤赤狐",
        "avatar":"https://cdn.homingleopards.org/resource/image/2017/12/index-photos-10.jpg",
        "cre_time":"1558837230000",
        "is_super_user":false,
        "last_login_ip":"127.0.0.1",
        "last_login_time":"1558873462790",
        "group_id":1,
        "status":1,
        "comment":"这里写一些备注\n以防忘记重要的事情！",
        "create_by":"maomeng_admin"
      }
  }
}
```

