## API

> 获取用户列表接口。

## URL

`api/user/list`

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
        "index": 0,
        "id": 1,
        "title": "2017年带豹回家年报",
        "modify_time": 1525336721402,
        "type": 1,
        "size": 24000,
        "down_url": "https://cdn.homingleopards.org/resource/file/bring-leopards-home-annual-report-2017.pdf",
        "tags": [
          "带豹回家",
          "年报",
          "猫盟",
          "荒野分析"
        ]
      }
    ]
  }
}
```