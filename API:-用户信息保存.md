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

| Param         | Type    | Require | Comment                              |
|---------------|---------|---------|--------------------------------------|
| id            | Int     | *       | 用户id，为0或为空为新增，大于0则为更新  |
| user_name     | string  | *(新建) | 帐号                                 |
| user_pass     | string  | *(新建) | 密码                                 |
| nickname      | string  | *       | 昵称                                 |
| comment       | string  |         | 备注                                 |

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

