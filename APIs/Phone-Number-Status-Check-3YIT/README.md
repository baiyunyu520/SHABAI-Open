# 📱 手机号状态检测接口（3YIT）

> 通过 3YIT 网站提供的接口提交手机号，并读取接口返回的号码状态标签。本文根据使用者提供的请求参数与响应样例整理；当前尚未完成独立复测，具体请求限制、状态码范围及服务可用性以实际响应为准。

## 1. 接口信息

| 项目 | 内容 |
|---|---|
| 接口地址 | `https://www.3yit.com/index.php` |
| 请求方法 | POST（根据提供的原始调用方式整理） |
| 参数格式 | `application/x-www-form-urlencoded` |
| Query 参数 | `m=plugins`、`c=EmptyNumber`、`a=check` |
| Body 参数 | `mobile`、`website` |
| 是否需要 API Key | 提供的样例中未包含 Key；不代表服务永久免密或无限制 |

## 2. 请求地址

```text
https://www.3yit.com/index.php?m=plugins&c=EmptyNumber&a=check
```

## 3. POST 参数

| 参数 | 位置 | 类型 | 说明 |
|---|---|---|---|
| `m` | Query | string | 固定值：`plugins` |
| `c` | Query | string | 固定值：`EmptyNumber` |
| `a` | Query | string | 固定值：`check` |
| `mobile` | Body | string | 待检测的手机号 |
| `website` | Body | string | 样例中为空字符串，暂不明确其用途 |

手机号应以字符串传递，避免被当作数值处理。

## 4. cURL 调用示例

```bash
curl -X POST \
  'https://www.3yit.com/index.php?m=plugins&c=EmptyNumber&a=check' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'mobile=13500135000&website='
```

## 5. JavaScript Fetch 示例

```javascript
async function checkPhoneStatus(mobile) {
  const url =
    'https://www.3yit.com/index.php?m=plugins&c=EmptyNumber&a=check';

  const body = new URLSearchParams({
    mobile: String(mobile),
    website: ''
  });

  const response = await fetch(url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body
  });

  if (!response.ok) {
    throw new Error(`HTTP 请求失败：${response.status}`);
  }

  return await response.json();
}

checkPhoneStatus('13500135000')
  .then(result => console.log(result))
  .catch(error => console.error('检测失败：', error));
```

> **浏览器跨域提示：** Fetch 是否能从第三方网页直接调用，取决于目标站点的 CORS 响应策略。若浏览器报跨域错误，不代表接口参数一定错误。可先使用 cURL 或 API 调试工具验证原始 HTTP 请求。

## 6. 响应示例

以下为使用者提供的响应样例，手机号仅作为接口示例数据：

```json
{
  "code": 1,
  "msg": "success",
  "data": {
    "mobile": "13500135000",
    "type": 3,
    "label": "风险号",
    "text": "风险号 - 长时间关机(可理解为家庭套餐卡，三张卡有一张长期关机的) 或未开通语音服务以及易投诉的用户，投诉高，拒接短信"
  }
}
```

## 7. 已知字段说明

| 字段 | 样例值 | 说明 |
|---|---|---|
| `code` | `1` | 样例中表示请求成功；其他值的含义尚未验证 |
| `msg` | `success` | 接口返回的消息 |
| `data.mobile` | `13500135000` | 本次提交的手机号 |
| `data.type` | `3` | 样例中的号码分类编号，完整映射未知 |
| `data.label` | `风险号` | 接口给出的分类标签 |
| `data.text` | 文本 | 对该分类的文字解释 |

### 当前已观察到的分类

| type | label | 说明 |
|---:|---|---|
| 3 | 风险号 | 样例描述为长时间关机、未开通语音服务或易投诉等情况 |

目前只有 `type=3` 的样例，不能据此推断空号、实号、停机、在网等其他分类对应的编号。请以实际测试结果补充映射。

## 8. 请求方式排查

如果接口返回“请求方式错误”，建议按以下顺序检查：

1. 确认请求方法为 **POST**，不是直接在浏览器地址栏打开 URL。
2. 确认 Query 参数完整：`m=plugins&c=EmptyNumber&a=check`。
3. 确认 Body 使用表单格式：`mobile=手机号&website=`。
4. 确认请求头为 `Content-Type: application/x-www-form-urlencoded`。
5. 如果网站要求 AJAX 请求，可在确认原网页请求头后再补充 `X-Requested-With: XMLHttpRequest`；该请求头目前未被证实为必需参数。
6. 使用浏览器开发者工具的 Network 面板或抓包工具，对照网站原始成功请求的 Method、URL、Headers、Payload 和 Cookie。不要把登录 Cookie、令牌等敏感信息公开提交。

## 9. 使用边界与注意事项

- 本文记录的是第三方网站接口，不代表 SHABAI-Open 与该服务存在合作关系。
- “未提供 API Key”不等于官方承诺永久免费、无限调用或可用于商业用途；请自行核实服务条款、频率限制及授权范围。
- 号码标签属于接口提供方的判断结果，可能存在误判、延迟或数据不完整，不能作为身份核验、交易放行或重要业务决策的唯一依据。
- 仅对本人号码或已获得明确授权的号码进行检测。不要批量收集、扫描或传播他人的手机号及检测结果。
- 不要在公开仓库、日志或截图中暴露真实个人手机号、Cookie、会话令牌等信息。

---

**文档状态：** 参数结构依据使用者提供的样例整理；接口当前可用性、全部号码类型映射及完整请求头尚待实测确认。
