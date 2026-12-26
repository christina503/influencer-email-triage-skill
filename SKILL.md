---
name: influencer-email-triage
description: 当需要整理每日未读的红人邀约或合作邮件、按 A–G 分类、逐封交给运营人员审阅，并在审阅后批量回复、打标签和更新已读状态时使用。适用于 DTC / 电商品牌的红人营销团队。
---

# 红人邮件分拣、逐封审阅与批量执行

## 1. 概述

本技能把品牌合作邮箱里的未读红人邮件，整理成一条可逐封审阅的队列，记录运营人员对每一封的决定，再在批量阶段统一回复、打标签和标记已读。

它覆盖三件事：

1. **收集与分拣**：找出未读红人邮件，先自动排除不应再审阅的邮件，再按 A–G 优先级排序。
2. **逐封审阅**：一次只展示一封，附进度、原文、译文和附件图片；只记录决定，不在审阅过程中发送或改动邮箱。
3. **批量执行**：把已记录的决定落实为线程内回复、`<NO_COLLAB_LABEL>` 标签和单封已读状态，并给出完成汇总。

适用对象：DTC / 电商品牌的红人营销团队，以及替他们处理合作邮箱的助手。

核心原则：

- 审阅阶段只记录，不发送、不打标签、不标记已读。
- 批量阶段才执行已记录的决定。
- 跳过的邮件和尚未决定的邮件保持未读。
- 不把处理结果写入表格；邮箱标签和已读状态仍按下文规则更新。
- 不新增“选款中”之类的过程标签。

## 2. 配置项

发布或接入前，把下列占位符替换成实际配置。示例值仅用于说明格式，不是真实账号。

| 占位符 | 含义 | 示例值 | 说明 |
| --- | --- | --- | --- |
| `<BRAND_NAME>` | 品牌名称 | Example Brand | 出现在回复落款和正文中 |
| `<SENDER_NAME>` | 对外发件人姓名 | Alex | 回复邮件的署名 |
| `<SENDER_EMAIL>` | 合作邮箱地址 | collab@example.com | 用于识别本方发出的邮件，不写入对外文档以外的真实地址 |
| `<BRAND_WEBSITE>` | 品牌官网 | https://www.example.com | 需要时用于说明品牌 |
| `<BRAND_INSTAGRAM>` | 品牌官方社交账号 | @examplebrand | 从红人 Instagram 候选中排除 |
| `<PRODUCT_COLLECTION_URL>` | 默认选款链接 | https://www.example.com/collections/featured | 标准赠品合作回复使用；用户指定子品类时改用对应链接 |
| `<BRIEF_PDF_PATH>` | 合作 brief 附件 | briefs/collaboration-brief.pdf | “合作”回复默认附上；子品类可换成对应 brief |
| `<NO_COLLAB_LABEL>` | 不合作标签名 | 不合作 | 用户选择不合作，或报价超过阈值时添加 |
| `<MAX_QUOTE_THRESHOLD>` | 自动不合作的报价上限 | 2000 | 正文明确报价严格大于该数值时自动不合作，不区分币种 |
| `<DEFAULT_QUOTE_REQUEST_OPTION>` | 审阅卡片上的默认询价选项 | 问下她合作一个泳衣 try on reel + 30 天白名单授权的费用 | 四个固定选项之一 |
| `<TIMEZONE>` | 展示和排程使用的时区 | Asia/Shanghai | 邮件时间统一转换到该时区 |
| `<DAILY_SORT_TIME>` | 每日自动整理时间 | 08:00 | 含周末 |

可选的子品类配置：

| 占位符 | 含义 | 示例值 |
| --- | --- | --- |
| `<ACTIVEWEAR_COLLECTION_URL>` | 运动款选款链接 | https://www.example.com/collections/activewear |
| `<ACTIVEWEAR_BRIEF_PDF_PATH>` | 运动款 brief | briefs/activewear-brief.pdf |
| `<PLUS_SIZE_COLLECTION_URL>` | 大码选款链接 | https://www.example.com/collections/plus-size |
| `<COPYRIGHT_FREE_MUSIC_URL>` | 无版权音乐参考链接 | https://example.com/copyright-free-music |

除非用户另行指定，默认合作回复只使用 `<PRODUCT_COLLECTION_URL>` 和 `<BRIEF_PDF_PATH>`。

发送模式单独配置：

| 配置 | 取值 | 说明 |
| --- | --- | --- |
| `send_mode` | `direct` 或 `preview` | `direct`：起草后直接发送，并在已发送中核对。`preview`：先给运营人员看草稿，确认后再发。只保存草稿不算完成。 |
| `excluded_drafts` | 草稿标识列表 | 运营人员此前明确排除、不要发送的草稿。任何模式下都不得发送，除非对方另行要求。 |

## 3. 阶段一：收集未读邮件、自动排除与 A–G 排序

### 3.1 查询范围

收集合作邮箱中的未读邮件，排除垃圾邮件、已删除、已发送和草稿。推荐查询：

```text
is:unread -in:spam -in:trash -in:sent -in:drafts
```

只把红人合作相关邮件纳入后续判断。系统通知、退信等若仍需人工看一眼，放入 G 类，而不是直接丢弃。

每日整理时，把上一轮仍未读、且尚未处理完的邮件与新到未读邮件合并，再重新编号。已经变为已读、且不再需要审阅的旧队列邮件，从新队列移除。

### 3.2 进入审阅队列前的自动排除

按下面顺序处理，命中即不再展示给运营人员。

**1. 此前已被标为不合作的发件人**

如果同一个红人邮箱此前已经被标为 `<NO_COLLAB_LABEL>`，之后来自该地址的未读邮件一律批量标为已读，并且不进入审阅队列。即使这封邮件在新线程里，且它本身还没有 `<NO_COLLAB_LABEL>` 标签，也同样处理。

**2. 报价超过阈值，自动不合作**

如果邮件正文明确写出报价，且该金额**严格大于** `<MAX_QUOTE_THRESHOLD>`，不论币种，直接添加 `<NO_COLLAB_LABEL>`，标记该封已读，不进入审阅队列，也不按合作处理。

边界：

- 报价**等于** `<MAX_QUOTE_THRESHOLD>` 时，不自动拒绝，留在队列中，归入 D 类。
- 报价只出现在附件或外部链接里，正文没有具体金额时，不自动拒绝。
- 自动不合作不回复对方。

**3. 曾被明确跳过的邮件**

用户选择“跳过，下一封”的邮件保持未读、不加标签。之后的每日整理不要把它重新放回审阅队列，除非用户明确要求重新审阅这些跳过邮件。

**4. 已记录决定、但尚未批量执行的邮件**

已经记下决定、只是还没批量执行的邮件，不要再次展示给用户审阅。它们仍保持未读，直到批量执行时再处理。用户要求批量处理时，这些决定也要一并执行，包括前一天留下的未执行决定。

如果自动排除需要改动邮箱，但当次写入没有成功，要在整理结果里说明哪些排除尚未落到邮箱，并在之后补做。不能把“已判定应排除”写成“已经标为已读”。

### 3.3 A–G 优先级

队列按 A 到 G 排列。同一类别内，按收信时间从新到旧排列。

| 类别 | 含义 | 典型信号 |
| --- | --- | --- |
| A | 红人已经回复并附上选款链接 | 已选定款式，或附上选款截图、商品链接，并可能同时给出收件信息 |
| B | 催发货、询问物流或催付款 | 询问包裹、物流单号、发货进度或付款进度 |
| C | 有兴趣合作、想了解详情 | 表示感兴趣，询问合作内容、形式或预算，但没有明确要求必须付费 |
| D | 明确要付费合作或报价 | 给出具体报价，或明确表示只接受付费合作 |
| E | 询问之前报价的反馈 | 追问此前报价是否有结果 |
| F | 推广、订阅或经纪公司推荐 | 产品推广、订阅邮件，或经纪公司批量推荐达人 |
| G | 其他 | 拒绝合作、发布进度跟进、简单致谢、退信，以及无法归入以上类别的邮件 |

分类看的是这封未读邮件本身的最新内容，不要被更早的引用往来带偏。

### 3.4 状态文件

使用通用文件名，不要把真实路径写进对外说明。

`review_queue.json`：

```json
{
  "generated_at": "YYYY-MM-DD HH:MM",
  "timezone": "<TIMEZONE>",
  "unread_query": "is:unread -in:spam -in:trash -in:sent -in:drafts",
  "unread_total_found": 0,
  "category_totals": { "A": 0, "B": 0, "C": 0, "D": 0, "E": 0, "F": 0, "G": 0 },
  "queue_total": 0,
  "sort": "A-G; within category newer first by received date",
  "progress_convention": "已看 = current seq; 含当前还剩 = total - seq",
  "skipped_keep_unread": [],
  "decided_still_unread_excluded": [],
  "marked_read_prior_no_collab_sender": [],
  "auto_no_collab_over_threshold": [],
  "queue": [
    {
      "seq": 1,
      "seq_in_category": 1,
      "priority": "A",
      "category_name": "红人已经回复并附上选款链接",
      "name": "<CREATOR_NAME>",
      "email": "<CREATOR_EMAIL>",
      "instagram": "未获取",
      "reason": "分类依据的简短说明",
      "message_id": "<MESSAGE_ID>",
      "thread_id": "<THREAD_ID>",
      "subject": "<SUBJECT>",
      "received_local": "YYYY-MM-DD HH:MM",
      "body_newest": "<LATEST_MESSAGE_TEXT>",
      "zh": "<CHINESE_TRANSLATION>",
      "attachments": []
    }
  ]
}
```

`review_decisions.json`：

```json
{
  "queue_file": "review_queue.json",
  "current_seq": 1,
  "decisions": [
    {
      "seq": 1,
      "category": "A",
      "message_id": "<MESSAGE_ID>",
      "thread_id": "<THREAD_ID>",
      "email": "<CREATOR_EMAIL>",
      "subject": "<SUBJECT>",
      "decision": "规范化后的决定",
      "user_wording": "用户原话",
      "processed": false,
      "recorded_at": "YYYY-MM-DD HH:MM:SS"
    }
  ],
  "skipped": []
}
```

字段约定：

- `processed: false` 表示决定已记录，但尚未批量执行。
- `user_wording` 保留用户原话。
- `decision` 保存执行时使用的决定。若用户用“他”指代女性红人，可在 `decision` 中规范为“她”，原话仍留在 `user_wording`。
- 跳过的邮件记入 `skipped`，不要记成已处理决定。

## 4. 阶段二：逐封交互审阅

### 4.1 审阅卡片

一次只展示一封。卡片按以下顺序组织：

```text
第 <seq> 封 · <类别> 类（<类别名称>）

全部进度：已看 <seq> / <queue_total>（<百分比>）
含当前还剩 <queue_total - seq> 封。

<类别> 类进度：已看 <seq_in_category> / <category_total>（<百分比>）
本类含当前还剩 <category_total - seq_in_category> 封。

各类数量：A <n>｜B <n>｜C <n>｜D <n>｜E <n>｜F <n>｜G <n>

**<红人姓名>**
邮箱：<红人邮箱>
Instagram：<正文或签名中的链接，或 未获取>
时间：<本地时间>（<TIMEZONE>）
主题：<主题>

<最新一封原文>

中文翻译：
<译文>
```

进度计算：

- “已看”包含当前正在展示的这一封，因此等于当前 `seq`。
- “含当前还剩”等于总数减去当前序号。整体为 `queue_total - seq`，本类为 `category_total - seq_in_category`。
- 百分比四舍五入到整数。

Instagram：

- 只使用这封邮件正文或签名里已经出现的 Instagram 链接。
- 排除品牌官方账号 `<BRAND_INSTAGRAM>`，也排除经纪公司账号。
- 不要到网页或邮箱里搜索与该邮箱匹配的 Instagram。
- 邮件里没有可靠链接时，写 `未获取`，并立即继续展示卡片。

附件：

- 报价单、选款截图等图片附件，直接附在卡片中，方便对照。
- 不要为了找 Instagram 去打开无关页面。

原文保留最新来信内容。若原文不是中文，附上中文翻译。

### 4.2 决定选项

每张审阅卡片后给出同一个问题，例如“这封怎么处理？”。固定四个选项，并允许自由输入自定义回复。不要再单独增加“其他”选项。

1. `合作`
2. `不合作`
3. `<DEFAULT_QUOTE_REQUEST_OPTION>`
4. `跳过，下一封`

自定义回复用于用户直接写出的处理意见，例如要求告知订单已提交、说明赠品合作条件，或按用户原意回复。

### 4.3 只记录，然后立刻展示下一封

用户给出决定后：

1. 立即写入 `review_decisions.json`，`processed` 设为 `false`。
2. 不发送、不起草、不打标签、不标记已读。
3. 不单独回复“已记录”。
4. 立刻展示下一封待审邮件。

保留用户原话。仅在决定文本需要统一指代时，把指向女性红人的“他”规范为“她”。

### 4.4 哪些话不是对当前邮件的决定

下面这些不是对当前展示邮件的决定。当前邮件保持待审、保持未读，处理完用户的这句话后，再次展示同一封：

- 询问进度、数量或状态
- 抱怨速度
- 要求重新排序或合并新邮件
- 要求批量处理已经记录的决定
- 修改流程或选项
- 纠正此前的记录，但没有给出当前这封的处理意见

对四选一卡片的点赞，也不等于 `合作`。

### 4.5 可选：游戏化进度反馈

这是可选模块，不能打断核心审阅。

- 把进度条区域本身做成像素横版闯关画面。
- 角色使用白色兔子。
- 每记录一个决定后，下一张卡片的砖块上方显示一句随机中文鼓励，字号适配该画面。
- 跳过不计入奖励。
- 鼓励语不是对当前邮件的决定。

可以同时累计轻量奖励，例如每完成一封非跳过决定获得固定金币和经验。奖励同步失败时，仍应继续展示下一封邮件。

## 5. 阶段三：批量执行

批量执行发生在两种时机：

- 全部待审邮件都已给出决定之后。
- 队列尚未看完，但用户要求先处理已经记录的决定。

### 5.1 中途批量处理

如果用户在队列看完之前要求批量处理已记录邮件：

1. 先执行所有 `processed: false` 的已记录决定，包括前序轮次留下、尚未执行的决定。
2. 当前正在展示、尚未决定的邮件保持未读，不替用户做决定。
3. 执行完成后，继续展示这封尚未决定的邮件，而不是等到全部审完。

“批量处理”或“补发”表示把应回复的邮件真正发出去。如果之前只保存了草稿，用户要求补发时，应发送这些已记录但未发出的回复。只保存为草稿不算完成。

### 5.2 发送模式

- `direct`：按已记录决定起草回复后直接发送，不再等待用户审核草稿。发送后到已发送中核对，再报告已发出。
- `preview`：先展示草稿，等用户确认后再发送。
- 无论哪种模式，都不要发送 `excluded_drafts` 中的草稿，除非用户另行明确要求。
- 审阅过程中仍然只记录。只有进入批量处理，或用户明确要求发送时，才起草并按发送模式处理。

回复一律在原线程内回复对应的那封来信，不要另开无关新邮件。

### 5.3 决定与动作

| 决定 | 动作 |
| --- | --- |
| `合作` | 在原线程回复标准合作模板，并附上 `<BRIEF_PDF_PATH>`。若用户指定运动款、大码等子品类，改用对应选款链接和 brief。 |
| `<DEFAULT_QUOTE_REQUEST_OPTION>` 或自定义回复 | 按用户指示，用对方来信的语言写一封自然、礼貌的回复，在原线程发送，并在已发送中核对。 |
| `不合作` | 添加 `<NO_COLLAB_LABEL>`，不回复。 |
| `跳过，下一封` | 保持未读，不加标签，不回复。 |

补充规则：

- 自定义回复如果本身是拒绝付费、告知报价已转团队审核、或告知订单已提交，使用第 6 节对应模板，并按用户补充的节日问候等细节调整。
- 不要因为分类是 D 或 E 就自动回复。只执行用户已经记录的决定，以及阶段一已经判定的自动排除。
- 执行成功后，把对应决定的 `processed` 改为 `true`，避免重复发送。

### 5.4 已读状态

- 每一封已经展示给用户、且用户没有明确跳过的邮件，批量执行时都要在邮箱中标为已读。
- 只移除这一封 `message_id` 上的 `UNREAD`，不要把整个线程标为已读。
- 跳过的邮件保持未读、不加标签。
- 当前尚未决定的邮件保持未读。
- 阶段一因“此前不合作发件人”而排除的后续邮件，标为已读。
- 阶段一因报价超过阈值而自动不合作的邮件，添加 `<NO_COLLAB_LABEL>` 并标为已读。

### 5.5 批量完成汇总

批量结束后，用简短汇总说明结果，不要展开内部文件细节。建议格式：

```text
批量处理完成。

处理范围：已记录且尚未执行的决定 <n> 封。
- 合作并已发送：<n>
- 询价或自定义回复并已发送：<n>
- 不合作并已加标签：<n>
- 跳过并保持未读：<n>
- 失败：<n>

已发送的回复已在已发送中核对。
当前尚未决定的邮件仍未读：第 <seq> 封。
此前明确排除的草稿未发送。
```

如果是中途批量处理，汇总之后立刻重新展示那封尚未决定的邮件。

## 6. 脱敏回复模板

模板中的姓名、品牌、链接和附件都使用占位符。发送前替换为配置值，并按对方来信语言调整。下面给出英文模板，因为合作往来通常使用英文；若对方使用其他语言，保持同样信息，改用对方的语言。

### 6.1 标准赠品合作回复（附 brief）

用于 `合作`。默认附上 `<BRIEF_PDF_PATH>`。

```text
Hi {Name},

Thanks for getting back to me! Please find our detailed collaboration brief attached, along with the details below.

Great news! We're thrilled to collaborate with you. Here's what you need to do:

1. Product Selection
Choose 2 sets of swimwear from our collection:
<PRODUCT_COLLECTION_URL>
Sizes marked with a slash are out of stock.

2. Content Creation
Post within 15 days (TikTok/Instagram Reels)
Tag us <BRAND_INSTAGRAM> + use our promo code (will be provided).

3. Shooting Guidelines
Show products clearly (60%+ screen time)
Highlight special features: Eco-friendly, size range, fashion details
Keep colors true - avoid heavy filters
Music: Copyright-free options <COPYRIGHT_FREE_MUSIC_URL>

4. Choose your style:
Review/Testimonial Style (Preferred!)
Share honest thoughts on fit, comfort and performance
Lifestyle Content
Beach/pool scenes or indoor try-on reel

Please reply with the links of the items and your shipping details.
Full name / Address / City / State / Country / Postal code or zip code / Phone number / E-mail address

Confirm that you can meet the above requirements, and feel free to ask any questions. Can't wait to see your creativity!

Best,
<SENDER_NAME>
<BRAND_NAME>
```

如果用户指定运动款，把选款链接换成 `<ACTIVEWEAR_COLLECTION_URL>`，附件换成 `<ACTIVEWEAR_BRIEF_PDF_PATH>`。如果用户指定大码款，把选款链接换成 `<PLUS_SIZE_COLLECTION_URL>`。没有指定时，不要替换默认链接。

若用户确认的是一笔已谈妥的付费合作，可在上述模板前加一句确认，例如：

```text
Thank you for sharing your rate! We're happy to confirm the collaboration at {confirmed_rate}, for 1 Instagram Reel featuring a swimwear try-on plus 30 days of whitelisting.
```

只有用户明确确认该报价时才这样写。

### 6.2 付费报价询问

用于 `<DEFAULT_QUOTE_REQUEST_OPTION>`，例如询问 1 条试穿 Reel 加 30 天白名单授权的费用。

```text
Hi {Name},

Thank you for getting back to me! Could you please share your rate for one Instagram Reel featuring a <BRAND_NAME> swimwear try-on, plus 30 days of whitelisting?

Looking forward to hearing from you!

Best,
<SENDER_NAME>
<BRAND_NAME>
```

如果收件人是经纪人或经纪人代为沟通，把 “your rate” 改成该红人的名字，例如 “{Creator Name}'s rate”。

### 6.3 礼貌的超预算婉拒

用于用户决定婉拒报价，或说明当前没有付费预算。这不同于直接标记 `不合作` 且不回复的情况：只有用户要求回复时才发送。

报价高于预算时：

```text
Hi {Name},

Thank you for sharing your rate. Unfortunately, your quote is above our budget for this campaign. We hope we'll have the opportunity to work together in the future.

Best,
<SENDER_NAME>
<BRAND_NAME>
```

对方询问付费合作、而当前只做赠品合作时：

```text
Hi {Name},

Thank you for getting back to me and for your interest in <BRAND_NAME>. This collaboration is a gifted collaboration, where we send you swimwear in exchange for one swimwear try-on reel, and we don't have a budget for paid collaborations at the moment. We hope we'll have the opportunity to work together in the future.

Best,
<SENDER_NAME>
<BRAND_NAME>
```

如果用户要求加上节日问候，可在落款前单独加一行，例如 `Happy holidays!`。

### 6.4 订单已提交、等待团队审核

用于用户要求告知：订单已在公司系统提交，审核通过后会邮件通知对方。

```text
Hi {Name},

Thank you for sending over your selection and shipping details. I have already submitted the order in our company system. If it is approved, we will notify you by email.

Happy holidays!

Best,
<SENDER_NAME>
<BRAND_NAME>
```

如果用户没有要求节日问候，删去 `Happy holidays!`。如果用户指定了其他通知方式，按用户原意改写，不要自行承诺发货时间。

相关但不同的情况：对方给出付费报价，用户要求告知报价已转团队审核时，使用：

```text
Hi {Name},

Thank you for sharing your rate. As this involves a paid collaboration, I've forwarded your quote to our team for review. Once we have an update, I'll email you.

Best,
<SENDER_NAME>
<BRAND_NAME>
```

## 7. 每日自动整理建议

把阶段一设为每日定时任务：

- 每天在 `<DAILY_SORT_TIME>` 运行，时区为 `<TIMEZONE>`，周末也运行。
- 收集全部未读红人邮件。
- 执行自动排除：此前不合作发件人的后续邮件、超过 `<MAX_QUOTE_THRESHOLD>` 的报价、已跳过邮件，以及已决定但尚未批量执行的邮件。
- 将剩余邮件按 A–G 排序，同类内从新到旧。
- 生成当天的 `review_queue.json`，并准备空的或承接未执行决定的 `review_decisions.json`。
- 向运营人员报告队列总数、各类数量，以及自动排除了哪些类型的邮件。
- 随后展示第 1 封审阅卡片和四个决定选项，等待决定。

整理结果中如果有前一天已记录但未执行的决定，应明确告诉运营人员这些决定仍待批量处理，但不要把它们重新放进当天的审阅队列。前一天已经展示、但没有得到决定的邮件，如果仍未读，应继续留在当天队列中等待审阅。

## 8. 执行检查清单

开始每日整理前：

- [ ] 配置项已替换为实际品牌信息，对外发布的技能文档本身仍只保留占位符。
- [ ] 查询范围排除了垃圾邮件、已删除、已发送和草稿。

进入队列前：

- [ ] 此前不合作的同一邮箱，其后续未读邮件已标为已读且未入队。
- [ ] 正文报价严格大于阈值的邮件已标为不合作并已读。
- [ ] 报价等于阈值的邮件仍在 D 类。
- [ ] 仅附件或外链中的报价没有被自动拒绝。
- [ ] 跳过邮件保持未读，且未被重新入队。

审阅时：

- [ ] 卡片包含总进度、分类进度、剩余数量和 A–G 分布。
- [ ] Instagram 只来自正文或签名，缺失时写 `未获取`。
- [ ] 决定只被记录为 `processed: false`。
- [ ] 非决定消息没有被当成当前邮件的决定。

批量执行时：

- [ ] 中途批量处理没有动当前未决定的邮件。
- [ ] 应发送的回复已经发出，并在已发送中核对。
- [ ] 被排除的草稿没有发送。
- [ ] 已读只作用在具体的 `message_id` 上。
- [ ] 跳过和未决定的邮件仍然未读。
