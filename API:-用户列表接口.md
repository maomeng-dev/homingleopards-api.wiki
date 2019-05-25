## API

> 获取用户列表接口。

## URL

`/api/backend/user/list`

## Auth

`true`

## Request

### Method

`GET`

### Params

| Param    | Type | Require | Comment   |
|----------|------|---------|-----------|
| page     | Int  | *       | 当前页码   |
| pageSize | Int  | *       | 每页数据量 |

## Response

### Params

- `page: Object`

| Param      | Type | Comment    |
|------------|------|------------|
| current    | Int  | 当前页码   |
| size       | Int  | 每页数据量 |
| total      | Int  | 总数据量   |
| page_total | Int  | 总页数     |

- `list: Array`

| Param | Type | Comment |
|-------|------|---------|
| …     | …    | …       |

### Demo

``` json
{
  "errno": 0,
  "errmsg": "",
  "data": {
    "page": {
      "current": 1,
      "size": 10,
      "total": 2,
      "page_total": 1
    },
    "list": [
      {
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
    ]
  }
}
```

