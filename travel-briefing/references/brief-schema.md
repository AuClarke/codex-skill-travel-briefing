# Travel Brief Schema / 旅行简报字段规范

Use this reference for a structured ledger, spreadsheet, PDF, or save-ready folder.
用于结构化台账、表格、PDF 或快速查找文件夹。

## Evidence Ledger / 证据台账

| Field / 字段 | Required / 是否必填 | Notes / 说明 |
|---|---:|---|
| `category` / 类别 | yes / 是 | Transport/交通, stay/住宿, entry/入境, activity/活动, transfer/转场, or other/其他。 |
| `status` / 状态 | yes / 是 | `confirmed`/已确认, `user-stated`/用户说明, `missing`/缺失, `needs-clarification`/待澄清。 |
| `date_or_range` / 日期或范围 | yes / 是 | Preserve supplied dates exactly / 保留原始日期。 |
| `location_or_route` / 地点或航段 | yes / 是 | Use airport/station codes when available / 有则使用机场或车站代码。 |
| `traveler` / 旅客 | when applicable / 适用时 | Keep travelers separate when references differ / 参考号不同则分开写。 |
| `provider_or_property` / 供应商或酒店 | when known / 已知时 | Airline, hotel, operator, or authority / 航司、酒店、运营商或主管机构。 |
| `reference` / 参考号 | when known / 已知时 | PNR, booking ID, order number, or form number / PNR、预订号、订单号或表单号。 |
| `local_time` / 当地时间 | for transport / 交通必填 | Write departure and arrival with local-time context / 写明当地出发和抵达时间。 |
| `source` / 来源 | yes / 是 | Original filename, message, or URL / 原始文件名、消息或链接。 |
| `notes` / 备注 | no / 否 | Cancellation, pickup, inclusions, conflict, or gap / 取消、接送、包含项、冲突或缺口。 |

## Timeline Tests / 时间线测试

- Every overnight date has one confirmed stay or a `missing` item.
  每个住宿日期都有已确认住宿或明确的 `missing` 项。
- Every route begins where the prior route or stay ends.
  每段路线的起点应与上一段路线或住宿终点相符。
- Every traveler is covered on every necessary transport leg.
  每位同行人都应覆盖每段必要交通。
- Every separate ticket is mapped to a named traveler.
  每张单独出票的票都对应到具体旅客。
- Every early departure has a feasible overnight location and transfer plan.
  每个早班出发均有可行的前一晚住宿和转场方案。
- Every border crossing has its declaration and supporting documents marked as confirmed or missing.
  每次跨境的申报和支持材料均标记为已确认或缺失。

## Reader-Facing Format / 面向阅读者的格式

```text
2026-08-04 | Island A 岛屿 A -> City B 城市 B | AB123 | 17:05 -> 18:25 local time / 当地时间
Traveler One 旅客一: PNR ABC123
Traveler Two 旅客二: PNR DEF456
```

Avoid / 避免：

```text
PNR ABC123   PNR DEF456
```

## Privacy Rule / 隐私规则

Keep passports, phone numbers, email addresses, full booking PDFs, QR codes, payment details, and real PNRs in private storage only. Public examples must use fictional names and references.
护照、手机号、邮箱、完整订单 PDF、二维码、支付信息和真实 PNR 只能保存在私人存储中；公开示例必须使用虚构姓名和编号。
