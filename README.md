# Travel Briefing Skill / 旅行资料简报 Skill

Turn scattered travel confirmations into a verified, save-ready trip brief.
将分散的旅行确认资料整理成经过核对、可保存、可执行的行程简报。

Use this skill when a trip is spread across booking PDFs, airline emails, screenshots, chat messages, or a raw itinerary. It separates confirmed facts, missing items, unclear information, and actions needed before departure.
当旅行信息散落在订单 PDF、航司邮件、截图、聊天记录或行程草稿中时使用。它会清晰区分已确认事实、缺失资料、待澄清事项和出发前行动。

## What It Checks / 它会核对什么

- Transport coverage for every traveler, including separately issued PNRs.
  每位同行人的交通覆盖情况，包括分开出票的 PNR。
- Local arrival/departure times, next-stay feasibility, missing nights, and early-flight airport plans.
  当地起降时间、下一段住宿是否衔接、缺失住宿晚数及早班机机场方案。
- Hotel, activity, cruise, cancellation, pickup, and third-party booking risks.
  酒店、活动、船宿、取消政策、接送和第三方订单风险。
- Current official arrival declarations when relevant.
  需要时核对最新官方入境申报要求。
- A Finder-ready copy of the materials grouped by transport, stays, entry documents, tours, and missing items.
  将资料按交通、住宿、入境、活动和待补材料分类，便于 Finder 快速查找。

## Language Mode / 语言模式

The skill accepts Chinese, English, or mixed source material. Default to the user's input language. When the user asks for `中英对照`, `bilingual`, or a brief to show staff/companions, render paired Chinese-English labels and sentences without translating PNRs, names, ticket numbers, or provider names.
本 Skill 支持中文、英文和中英混合资料。默认跟随用户输入语言；当用户要求“中英对照”“bilingual”，或需要给工作人员/同行人查看时，使用中英对照标签与句子。不要翻译 PNR、姓名、票号或供应商名称。

## Install / 安装

Copy the `travel-briefing/` directory into your Codex skills directory, then restart Codex so it can discover the new skill.
将 `travel-briefing/` 复制到 Codex skills 目录后，重启 Codex 以识别新 Skill。

```bash
git clone https://github.com/AuClarke/codex-skill-travel-briefing.git
cp -R codex-skill-travel-briefing/travel-briefing ~/.codex/skills/
```

## Example Prompts / 示例提示词

- `Use $travel-briefing to check these flight and hotel PDFs, tell me what is missing, and make a concise summary.`
- `使用 $travel-briefing 核对这些机票和酒店 PDF，查漏补缺，并生成中英对照旅行简报。`
- `Use $travel-briefing to turn my chat itinerary and booking documents into a day-by-day brief with a clear action list.`
- `使用 $travel-briefing 把聊天记录和订单资料整理为按天的行程、待办清单和分类文件夹。`

## Privacy / 隐私

Keep actual passports, payment details, QR codes, phone numbers, emails, booking PDFs, and real PNRs in private storage. This repository contains only the reusable workflow.
护照、支付信息、二维码、手机号、邮箱、原始订单 PDF 和真实 PNR 应保存在私人存储中；本仓库只包含可复用的工作流。
