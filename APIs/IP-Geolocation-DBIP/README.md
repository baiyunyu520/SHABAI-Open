# 🌍 IP 地理位置查询接口（DB-IP）

> 将接口地址、请求参数、请求方式与响应字段整理为一份统一文档，便于直接接入网页、脚本或其他应用。

## 1. 接口信息

| 项目 | 内容 |
|---|---|
| 接口名称 | IP 地理位置查询（DB-IP 数据源） |
| 请求地址 | `https://dns.ipchecker.io/api/v1/ip-location.php` |
| 请求方法 | `POST` |
| Query 参数 | 无 |
| 请求体格式 | `application/x-www-form-urlencoded` |
| API Key | 根据提供的调用示例，无需传入 Key |
| 数据源标识 | `service=dbip` |
| 调用模式 | `method=JwtV2` |

**用途：** 根据 IPv4 或 IPv6 地址查询其公开 IP 地理位置及网络归属信息。实际支持的 IP 类型、调用频率限制和服务可用性，应以接口运营方规则及实际测试为准。

## 2. 请求参数

所有参数均放在 POST Body 中，不放在 URL Query String 中。

| 参数 | 类型 | 必填 | 示例 | 说明 |
|---|---|---:|---|---|
| `method` | String | 是 | `JwtV2` | 调用模式，按示例固定传入 |
| `service` | String | 是 | `dbip` | 指定 DB-IP 数据源 |
| `ip` | String | 是 | `183.182.116.32` | 要查询的目标 IP 地址 |

### cURL 示例

```bash
curl -X POST 'https://dns.ipchecker.io/api/v1/ip-location.php' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'method=JwtV2' \
  --data-urlencode 'service=dbip' \
  --data-urlencode 'ip=183.182.116.32'
```

### JavaScript Fetch 示例

```javascript
const endpoint = 'https://dns.ipchecker.io/api/v1/ip-location.php';

const body = new URLSearchParams({
  method: 'JwtV2',
  service: 'dbip',
  ip: '183.182.116.32'
});

const response = await fetch(endpoint, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  },
  body
});

if (!response.ok) {
  throw new Error(`HTTP 请求失败：${response.status}`);
}

const data = await response.json();
console.log(data);
```

> 注意：浏览器能否直接请求该接口取决于服务端是否允许对应来源的 CORS 跨域访问。若浏览器报 CORS 错误，并不代表参数错误；不要通过关闭浏览器安全策略解决。可在获得授权的服务端环境中转发请求，并避免公开暴露内部凭据。

## 3. 响应结构

接口返回 JSON。下面按你提供的响应样例整理：

```json
{
  "result": {
    "dbip": {
      "title": "DB IP",
      "url": "httpsdnslookup.softrix.net/out/dbip",
      "service_type": "API",
      "last_update": "Real-time",
      "country_code": "LA",
      "country_name": "Laos",
      "state_name": "Champasak Province",
      "city_name": "Pakse",
      "postal_code": "N/A",
      "latitude": 15.1202,
      "longitude": 105.799,
      "asn": 131267,
      "organization": "Star Telecom",
      "all": {
        "ipAddress": "183.182.116.32",
        "continentCode": "AS",
        "continentName": "Asia",
        "countryCode": "LA",
        "countryName": "Laos",
        "isEuMember": false,
        "currencyCode": "LAK",
        "currencyName": "Kip",
        "phonePrefix": "856",
        "languages": ["lo", "fr", "en"],
        "stateProvCode": "CH",
        "stateProv": "Champasak Province",
        "city": "Pakse",
        "geonameId": 1654379,
        "gmtOffset": 7,
        "timeZone": "Asia/Vientiane",
        "latitude": 15.1202,
        "longitude": 105.799,
        "weatherCode": "LAXX1395",
        "asNumber": 131267,
        "asName": "UNITEL-LA",
        "isp": "Star Telecom",
        "organization": "Star Telecom Company",
        "linkType": "dsl",
        "usageType": "consumer",
        "isAnycast": false,
        "isCrawler": false,
        "isProxy": false,
        "threatLevel": "low"
      }
    }
  },
  "errors": [],
  "host": "",
  "ip": "183.182.116.32",
  "exec_time": 0.06762385368347168
}
```

## 4. 返回字段说明

### 顶层字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `result` | Object | 各数据源的查询结果 |
| `errors` | Array | 错误信息列表；示例中为空数组 |
| `host` | String | 主机信息；示例中为空字符串 |
| `ip` | String | 本次查询的 IP |
| `exec_time` | Number | 接口执行耗时，示例单位/精度以服务端定义为准 |

### `result.dbip` 数据源信息与摘要

| 字段 | 类型 | 说明 |
|---|---|---|
| `title` | String | 数据源显示名称 |
| `url` | String | 数据源说明或跳转地址（按原始响应记录） |
| `service_type` | String | 服务类型 |
| `last_update` | String | 数据更新时间描述 |
| `country_code` | String | 国家/地区代码 |
| `country_name` | String | 国家/地区名称 |
| `state_name` | String | 省、州或行政区名称 |
| `city_name` | String | 城市名称 |
| `postal_code` | String | 邮政编码；可能为 `N/A` |
| `latitude` | Number | 纬度 |
| `longitude` | Number | 经度 |
| `asn` | Number | 自治系统编号（ASN） |
| `organization` | String | 网络组织名称 |
| `all` | Object | 更完整的 DB-IP 字段集合 |

### `result.dbip.all` 详细字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `ipAddress` | String | 查询 IP |
| `continentCode` | String | 洲代码 |
| `continentName` | String | 洲名称 |
| `countryCode` | String | 国家/地区代码 |
| `countryName` | String | 国家/地区名称 |
| `isEuMember` | Boolean | 是否为欧盟成员国 |
| `currencyCode` | String | 货币代码 |
| `currencyName` | String | 货币名称 |
| `phonePrefix` | String | 国际电话区号 |
| `languages` | Array | 语言代码列表 |
| `stateProvCode` | String | 省/州代码 |
| `stateProv` | String | 省/州名称 |
| `city` | String | 城市名称 |
| `geonameId` | Number | GeoNames 地理实体 ID |
| `gmtOffset` | Number | UTC 时区偏移小时数 |
| `timeZone` | String | 时区标识 |
| `latitude` | Number | 纬度 |
| `longitude` | Number | 经度 |
| `weatherCode` | String | 天气地区代码 |
| `asNumber` | Number | ASN 编号 |
| `asName` | String | ASN/网络名称 |
| `isp` | String | 网络服务提供商 |
| `organization` | String | 网络组织名称 |
| `linkType` | String | 网络连接类型 |
| `usageType` | String | IP 使用类型 |
| `isAnycast` | Boolean | 是否为 Anycast 地址 |
| `isCrawler` | Boolean | 是否识别为爬虫 |
| `isProxy` | Boolean | 是否识别为代理 |
| `threatLevel` | String | 风险等级描述 |

## 5. JavaScript 读取示例

```javascript
const result = data?.result?.dbip;
const detail = result?.all;

if (result && detail) {
  console.log('国家/地区：', result.country_name);
  console.log('省/州：', result.state_name);
  console.log('城市：', result.city_name);
  console.log('经纬度：', detail.latitude, detail.longitude);
  console.log('运营商：', detail.isp);
  console.log('ASN：', detail.asNumber);
  console.log('代理识别：', detail.isProxy);
  console.log('风险等级：', detail.threatLevel);
}
```

## 6. 使用限制与准确性

- **IP 定位不是 GPS 定位。** 国家、省州、城市和经纬度是 IP 数据库估算结果，不能据此认定某个人的真实住址、实时位置或具体街道。
- **移动网络、VPN、代理、企业出口和运营商 NAT** 都可能使定位结果与用户实际所在地不同。
- `isProxy`、`isCrawler`、`threatLevel` 等是数据源给出的识别结果，不应当作为单独的定罪或封禁依据。
- `last_update: Real-time` 是样例中的服务端描述，不代表每个字段都经过实时测量。
- 本文仅依据提供的单次请求与响应样例整理字段；未独立验证接口 SLA、速率限制、数据授权、字段枚举范围或长期可用性。
- 响应中的 `url` 值原样保留；其格式看起来可能缺少协议分隔符，使用前应向接口提供方核实，不建议直接当作有效链接打开。

## 7. 隐私与合规

IP 地址可能属于可识别个人或设备活动的信息。请仅查询具有合法依据的 IP，不要将查询结果用于骚扰、跟踪、曝光个人身份或其他侵害隐私的行为。若将接口接入公开应用，应说明查询目的、限制日志留存，并避免把用户提交的 IP 或查询记录无必要地公开。

---

**项目定位：** 这是对第三方 IP 定位接口的调用文档，不是 DB-IP 官方 SDK，也不是本仓库自建的定位数据库或代理服务。接口运营方可能调整地址、参数、字段和访问策略，请以实际响应为准。
