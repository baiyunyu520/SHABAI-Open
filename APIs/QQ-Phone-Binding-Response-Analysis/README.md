# 🔎 QQ 绑定手机号查询接口（GET）

> **分类：** API / HTTP / JSON  
> **请求方式：** GET  
> **接口类型：** PHP  
> **参数：** `value`（QQ 号码）  
> **实测记录：** 用户提供的单次请求返回 HTTP 200，业务响应 `code: 0`。

本文根据实际抓包记录整理，说明接口地址、参数、调用方式和响应结构。示例中的真实手机号已脱敏。

## 1. 接口信息

| 项目 | 内容 |
|---|---|
| 请求方法 | `GET` |
| 接口地址 | `https://www.youxiacha.com/qbang/query.php` |
| 参数位置 | URL Query String |
| 参数名称 | `value` |
| 参数含义 | 待查询的 QQ 号码 |
| 响应格式 | JSON |
| 样例 HTTP 状态 | `200` |

## 2. 请求参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `value` | String | 是 | QQ 号码 |

接口使用 URL 查询参数传值。下面以抓包样例中的号码演示请求格式。

### cURL 示例

```bash
curl -G 'https://www.youxiacha.com/qbang/query.php' \
  --data-urlencode 'value=10001' \
  -H 'Accept: application/json'
```

### JavaScript Fetch 示例

```javascript
const qq = '10001';

const url = new URL('https://www.youxiacha.com/qbang/query.php');
url.searchParams.set('value', qq);

fetch(url.toString(), {
  method: 'GET',
  headers: {
    Accept: 'application/json'
  }
})
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP 错误：${response.status}`);
    }
    return response.json();
  })
  .then(result => {
    console.log('接口返回：', result);

    if (result.code === 0) {
      console.log('QQ：', result.data.qq_numbers);
      // 手机号属于个人信息，不要在公开页面、日志或仓库中展示真实值。
      console.log('手机号字段：', result.data.phone_numbers);
    } else {
      console.warn('业务返回异常：', result.message);
    }
  })
  .catch(error => {
    console.error('请求失败：', error);
  });
```

> 浏览器直接调用时，是否成功还取决于目标站点的 CORS 策略。若浏览器提示跨域，不代表接口地址或参数一定错误；不要通过公开代理转发个人信息来规避访问控制。

## 3. 实测响应示例（手机号已脱敏）

抓包中返回的 JSON 结构如下。手机号及其具体归属信息已替换为脱敏文本：

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "qq_numbers": ["10001"],
    "phone_numbers": [
      "136********【地区与运营商信息已脱敏】"
    ]
  }
}
```

## 4. 返回字段说明

| 字段 | 类型 | 说明 |
|---|---|---|
| `code` | Number | 业务状态码；本次样例为 `0` |
| `message` | String | 业务提示文本；本次样例为 `ok` |
| `data` | Object | 查询结果对象 |
| `data.qq_numbers` | Array | 返回的 QQ 号码列表 |
| `data.phone_numbers` | Array | 返回的手机号信息列表，可能包含附加描述 |

注意区分 HTTP 状态码和 JSON 内部的业务状态码：HTTP 200 只说明 HTTP 请求获得成功响应；还需要检查 JSON 中的 `code` 和数据字段。

## 5. 调用与数据处理注意事项

- 只在本人查询或已取得号码所有者明确授权的情况下使用。
- QQ 与手机号的关联信息属于个人信息；不得用于未经授权的身份关联、骚扰、营销或跟踪。
- 不要把真实手机号写入公开仓库、前端演示页面、控制台截图或公开日志。
- 不要将接口返回结果长期保存或批量收集；确有合法业务需要时，应先确认数据来源、处理依据、用途和保存期限。
- 本文不代表接口提供方已授权任何特定用途，也不对其数据来源和合法性作出背书。

## 6. 已知与未知

**本次抓包已观察到：**
1. GET 请求，路径为 `/qbang/query.php`。
2. 查询参数名为 `value`。
3. HTTP 状态为 `200`，响应类型为 JSON。
4. 样例业务字段为 `code`、`message`、`data.qq_numbers`、`data.phone_numbers`。

**尚未验证：**
- 其他号码的查询表现与数据准确率；
- 完整错误码、限流规则和调用频率限制；
- 是否存在鉴权、服务条款或用途限制；
- 数据来源、更新周期和长期可用性。

单次成功样例不能证明接口长期稳定或结果始终准确。

---

**SHABAI-Open · Explore. Learn. Build. Share.**  
记录真实请求，解释接口原理，保护个人信息。
