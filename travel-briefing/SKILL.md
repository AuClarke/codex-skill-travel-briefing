---
name: travel-briefing
description: Use when a user provides travel bookings, PDFs, emails, screenshots, links, or a raw itinerary and needs a travel-document audit, gap check, day-by-day brief, document index, or save-ready travel folder.
---

# Travel Briefing / 旅行资料简报

Turn scattered trip evidence into a brief that is safe to act on. Make confirmed facts, unknowns, and next actions easy to distinguish.
将分散的旅行证据整理为可执行简报，清晰区分已确认事实、未知项和下一步行动。

## Language Mode / 语言模式

Accept Chinese, English, or mixed source material. Default to the user's input language. When the user requests `中英对照`, `bilingual`, or a staff-facing/companion-facing document, pair Chinese and English labels and sentences. Keep names, PNRs, booking IDs, ticket numbers, dates, airport codes, and provider names unchanged.
支持中文、英文和中英混合资料。默认跟随用户输入语言；用户要求“中英对照”“bilingual”，或需要给工作人员/同行人查看时，使用中英对照标签与句子。姓名、PNR、订单号、票号、日期、机场代码和供应商名称保持原样。

## Start With Evidence / 先建立证据台账

State the goal, supplied sources, requested outputs, verification method, and boundary. Do not buy, cancel, submit an arrival form, or contact a provider unless explicitly asked.
说明目标、已给资料、所需输出、验收方式和边界。未经明确要求，不购买、不取消、不提交入境表、不联系供应商。

Inventory all supplied files and links before recommending anything. Preserve originals. When making a Finder-ready bundle, copy or link files instead of moving them.
在给建议前盘点所有文件和链接。保留原始资料；制作 Finder 快速查找文件夹时复制或链接文件，不移动原件。

Create one ledger row per item. Record source, status, date range, route/location, traveler, provider, reference, local times, cancellation deadline, and ambiguity. Use [the field schema / 字段规范](references/brief-schema.md) for structured output.

Use only these statuses / 只使用以下状态：

- `confirmed` / 已确认：supported by a source / 有来源支持。
- `user-stated` / 用户说明：supplied in chat but not evidenced / 聊天中提供但未见凭证。
- `missing` / 缺失：required but absent / 需要但尚未提供。
- `needs-clarification` / 待澄清：incomplete, conflicting, or unreadable / 信息不完整、冲突或不可读。

Never promote `user-stated` to `confirmed` without evidence. Never invent confirmation numbers, hotel addresses, pickup arrangements, operating hours, or fees.
没有证据时，不得把 `user-stated` 升级为 `confirmed`；不得编造确认号、酒店地址、接送安排、营业时间或费用。

## Audit The Whole Trip / 全程连续性核对

1. Reconcile every transport leg with origin, destination, local times, next stay, and all travelers.
   核对每段交通的出发地、目的地、当地时间、下一晚住宿和全部同行人。
2. Map separately issued tickets to named travelers. Write `Name: PNR` in the reader-facing brief; never show an unexplained row of codes.
   将分开出票的机票对应到具体姓名；面向阅读者写成“姓名：PNR”，不要只堆一排编号。
3. Compare hotel dates with transport dates. Flag missing nights, impossible transfers, and early flights without a feasible airport plan.
   将酒店日期与交通日期比对，标记缺失住宿、无法衔接的转场和缺少机场方案的早班机。
4. Flag high-risk evidence: third-party hotel orders, missing provider confirmation, blank pickup time, unclear inclusions, cancellation deadlines, and stale entry-form accommodation details.
   标记高风险资料：第三方酒店订单、供应商确认缺失、接送时间为空、费用包含项不清、取消截止时间和过期的入境表住宿信息。
5. Check current destination-specific declarations and rules through official sources when relevant. Keep the official URL and submission window.
   需要时通过官方来源核对目的地入境申报和规则，保留官方网址与可提交时间窗口。

Raise any gap affecting border entry, overnight stay, transport, transfer, or paid activity to the top action list with an owner and latest useful deadline.
凡是影响入境、住宿、交通、转场或付费活动的缺口，都应置顶，并标出负责人和最晚有用处理时间。

## Draft The Brief / 生成简报

Use this order, regardless of medium / 无论输出形式如何，保持以下顺序：

1. Overview / 行程概览：travelers, date span, route, and document coverage / 同行人、日期范围、路线和资料覆盖。
2. Critical actions / 关键待办：priority, impact, owner, deadline, resolution path / 优先级、影响、负责人、截止时间和解决路径。
3. Transport / 交通：date, route, identifier, local departure/arrival, traveler-specific references / 日期、航段、编号、当地起降时间、对应旅客信息。
4. Stays and activities / 住宿与活动：dates, nights, status, provider, source file / 日期、晚数、状态、供应商和来源文件。
5. Border and safety / 入境与安全：confirmed requirements plus clearly labeled checks / 已确认要求和明确标注的待核对项。

For a day-by-day itinerary, use actual hotel locations and confirmed transport. Include time, transfer mode, expected duration, reservation dependency, weather/sea-condition fallback, and a short Plan B. Do not turn social-media ideas into bookings.
按天行程应使用真实酒店位置和已确认交通，包含时间、转场方式、预计时长、预约依赖、天气/海况备选方案和简短 Plan B。不要把社媒灵感写成已预订项目。

## Build A Save-Ready Folder / 建立快速查找文件夹

When requested, create a new convenience copy / 用户要求时，创建新的查找副本：

```text
00_brief-and-index/       # 简报与索引
01_transport/             # 交通
02_stays/                 # 住宿
03_entry-documents/       # 入境文件
04_tours-and-cruises/     # 活动与船宿
05_missing-items/         # 待补材料
```

Put an index in `00_brief-and-index/` with folder purpose, outstanding items, and the untouched original-source location. Keep passports, phone numbers, payment details, QR codes, and real PNRs out of public repositories and examples.
在 `00_brief-and-index/` 放入索引，说明文件夹用途、待办事项和未移动的原始资料位置。不要在公开仓库或示例中放护照、手机号、支付信息、二维码和真实 PNR。

## Verify Before Handoff / 交付前验收

- Re-read representative source rows against the brief.
  抽查来源资料与简报是否一致。
- Confirm every leg, traveler, overnight date, and document is covered or explicitly missing.
  确认每段交通、每位同行人、每晚住宿和每份资料均已覆盖或明确标为缺失。
- Render and inspect every spreadsheet sheet, PDF page, or document page when layout matters.
  表格、PDF 或文档有版式时，渲染并检查每个 Sheet/页面。
- Read back created Notes, folders, messages, or reminders when requested.
  创建备忘录、文件夹、消息或提醒后，读回结果确认。
- Report artifact paths, checks performed, and unresolved actions. Never claim a booking or submission without direct evidence.
  报告产物路径、已完成检查和未解决行动；没有直接证据时，不得声称已预订或已提交。
