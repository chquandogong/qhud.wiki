qhud brings Codex, Claude Code and Antigravity account usage into a native Windows or Linux desktop widget.

| | 한국어 | English | 简体中文 |
| --- | --- | --- | --- |
| 사용 가이드 · User guide · 用户指南 | [한국어 가이드](https://github.com/chquandogong/qhud/blob/main/docs/i18n/ko/docs/GUIDE.md) | [User guide](https://github.com/chquandogong/qhud/blob/main/docs/GUIDE.md) | [用户指南](https://github.com/chquandogong/qhud/blob/main/docs/i18n/zh-CN/docs/GUIDE.md) |
| Windows | [설치 및 계정 연결](https://github.com/chquandogong/qhud/blob/main/docs/i18n/ko/docs/05-ops/WINDOWS.md) | [Installation and account setup](https://github.com/chquandogong/qhud/blob/main/docs/05-ops/WINDOWS.md) | [安装与账户连接](https://github.com/chquandogong/qhud/blob/main/docs/i18n/zh-CN/docs/05-ops/WINDOWS.md) |

## 계정 사용량 확인

공급자 아래에 이메일별로 개인, 팀 워크스페이스가 차례로 표시됩니다. 각 행에서 해당 워크스페이스의 사용량과 한도 초기화 시각을 확인하세요. 공급자 이름을 누르면 연결 상세 정보가 열리며, 확인 가능한 경우 인증 만료 시각도 표시됩니다. ⟳를 눌러 사용량을 갱신하세요.

Claude 웹에서 확인한 개인 **Free** 요금제를 프로필에 기록하면 해당 행에 **사용량 미제공**이 표시됩니다. 같은 이메일의 팀 사용량은 팀 행에서 확인하세요. 공급자가 개인 워크스페이스 사용량을 반환하면 개인 행에 그 값이 표시됩니다.

**지원 모델**을 펼치면 요금제별 모델과 추가 과금 조건을 볼 수 있습니다. 현재 계정에서 선택할 수 있는 모델은 공급자 앱에서 확인하세요.

### Antigravity 앱을 닫은 상태에서 수동 조회하기 (v0.8.6)

Windows에서 **자동 5분**을 켠 채 Antigravity 데스크톱 앱을 닫으면 **자동 대기**가 표시됩니다. Antigravity 옆의 **⟳**를 누르면 qhud가 공식 독립형 CLI(`agy` 1.5.22 이상)의 기존 Google 로그인으로 구독 한도를 조회합니다. 터미널에서는 `qhud --agy-usage`로 같은 조회를 실행할 수 있습니다. 앱을 다시 열면 켜 두었던 5분 자동 갱신이 재개됩니다.

**수동 조회 · 이메일 미확인**은 Antigravity에서 가장 최근에 받은 CLI 조회 결과입니다. CLI는 한도 응답에 이메일을 포함하지 않으므로 qhud는 공급자 아래에 사용량 막대 한 세트와 조회 성공 시각을 표시하며, CLI가 요금제를 확인하면 그 이름도 함께 표시합니다. **이전 계정 확인 기록**을 펼치면 이메일을 확인했던 각 계정의 사용량과 당시 확인 시각을 볼 수 있습니다. 특정 계정에 저장한 결제 주기는 해당 이메일의 기록에만 적용됩니다. 데스크톱 앱에서 이메일과 최신 한도가 다시 확인되면 그 계정의 현재 사용량이 표시됩니다.

### 5분 자동 갱신과 인증

Codex, Claude, Antigravity에서 자동 갱신할 공급자 옆의 **자동 꺼짐**을 눌러 **자동 5분**으로 바꾸세요. 처음에는 꺼져 있고, 선택은 이 기기에 저장됩니다. qhud를 켜 두면 공급자별로 약 5분마다 조회합니다. **확인**은 해당 계정과 워크스페이스의 마지막 성공 시각입니다. 일부 계정만 응답하면 그 행만 갱신됩니다. 실패한 행에는 이전 수치와 시각이 남고, 반복 오류나 요청 제한이 발생하면 재시도 간격이 길어집니다. ⟳로도 즉시 조회할 수 있습니다.

| 공급자 | 인증과 사용량 조회 |
| --- | --- |
| Codex | 설치된 Codex CLI가 저장된 로그인을 갱신할 수 있습니다. qhud는 이메일과 워크스페이스를 확인해 개인·팀 사용량을 구분합니다. |
| Claude | 설치된 Claude Code에 계정·조직별 사용량을 요청합니다. 모델에 메시지를 보내지 않습니다. 기존 세션을 갱신할 수 있으면 Claude Code가 처리합니다. |
| Antigravity | 데스크톱 서비스가 보고하는 Google 이메일을 확인해 사용량을 연결합니다. Windows에서 앱을 닫으면 자동 갱신이 멈추며, ⟳로 공식 CLI의 사용량을 확인할 수 있습니다. |

인증 만료 시각은 공급자가 정합니다. 자동 조회가 로그인 창을 열지는 않습니다. Codex나 Claude가 다시 승인을 요구하면 아래의 **다시 로그인**을 사용하세요. Antigravity는 해당 앱에서 Google 계정에 로그인하세요.

### Windows에서 해당 계정으로 다시 로그인하기 (v0.8.4)

인증이 만료된 개인·팀 행에서 **다시 로그인**을 누르세요. 별도 프로필에 다른 이메일이나 조직이 연결돼 있으면 **이 계정으로 로그인**을 누르세요. Claude는 해당 이메일을 미리 입력하고 확인된 조직이 있으면 그 조직을 미리 선택합니다. Codex는 저장된 세션으로 먼저 갱신을 시도하며, 새 로그인이 필요하고 작업공간 ID를 알면 해당 작업공간으로 제한합니다.

브라우저에 다른 계정이 표시되면 행의 이메일로 전환한 뒤 승인하세요. qhud는 새 로그인을 별도 프로필에서 확인합니다. 이메일이나 작업공간이 다르면 기존 연결을 유지합니다. 일치하면 사용량을 다시 조회하고 해당 행의 갱신 결과를 표시합니다.

### Claude 제한 초기화권 확인 (v0.8.4)

사용량 응답에 초기화권 개수가 있으면 그 값을 우선하며 0개도 표시합니다. 개수가 없으면 해당 구성원과 조직의 Claude **설정 → 사용량 → 제한 초기화**에서 확인해 `accounts.json`의 `claude_reset_observations`에 기록한 최신 값을 사용할 수 있습니다. **확인값**을 펼치면 종류별 수량과 만료 시각, 마지막 확인 시각이 표시됩니다. 만료된 항목은 합계에서 제외됩니다. Claude에서 초기화권을 사용하면 기록도 갱신하세요.

### 가격 칩 읽기

파란 칩에는 월 기준 정가 하나가 표시됩니다. **m**은 월 결제, **y**는 연 결제 시 월 환산액입니다. 월 결제 전용 요금제에도 **m**이 붙습니다. 결제 주기를 모르면 월 결제 정가만 표시합니다. 저장된 결제 주기는 공급자·이메일·워크스페이스·요금제가 모두 일치할 때 적용하며, 행을 펼치면 가격의 근거를 볼 수 있습니다.

Codex Business와 Claude Team은 좌석당 요금입니다. Standard는 월 결제 **$25 m**, 연 결제 **$20 y**이고 Premium은 각각 **$125 m**, **$100 y**입니다. qhud는 Codex의 관리자 화면에서 확인해 기록한 좌석이나 Claude Code가 알려주는 팀 구성원 좌석을 사용합니다. Claude의 **Max 5x**는 사용 등급입니다. 좌석 정보가 없으면 **$25+**처럼 공개 시작 가격을 표시합니다. Claude가 할인·특수 좌석을 알려주고 해당 정가가 공개되지 않은 경우에는 **가격 미확인**으로 표시합니다.

한국어 화면의 Google AI Pro는 월 결제 **₩29,000 m**, 연 결제 **₩24,167 y**(연 290,000원)로 표시합니다. 파란색은 $200에 한 칸, $500에 2.5칸을 채우며 $0은 빈 칸입니다. 원화 칩의 길이는 같은 결제 주기의 미국 월 환산 정가로 계산합니다. 5H·7D 막대에서는 사용률을 확인할 수 있습니다.

## Reading account usage

Under each provider, workspaces are grouped by email, with Personal before Team. Each row shows that workspace’s usage and any reported reset times. Select the provider heading for connection details, including credential expiry when available. Select ⟳ to refresh usage.

If a personal profile records a **Free** plan confirmed on Claude web, its row shows **Usage unavailable**. Check the Team row for the same email’s team usage. If the provider returns usage for the personal workspace, the Personal row shows those figures.

Open **Supported models** for dated plan guidance and credit conditions. Use the provider’s model selector to check the models enabled for that account.

### Check Antigravity usage with the desktop app closed (v0.8.6)

On Windows, **Auto 5m** changes to **Auto paused** when you close the Antigravity desktop app. Select **⟳** beside Antigravity to read the subscription limits with the Google sign-in saved by the official standalone CLI (`agy` 1.5.22 or later). The terminal command `qhud --agy-usage` performs the same check. Reopening the desktop app resumes five-minute checks if they were enabled.

**Manual check · email unverified** shows the latest CLI reading for Antigravity. The CLI omits the email from its quota response, so qhud displays one set of usage bars, the time of the successful check and any plan the CLI confirms under the provider. Expand **Previous verified accounts** to see each previously confirmed email, its recorded usage and its original check time. A saved billing cycle applies only to the matching email’s record. A newer desktop reading with a confirmed email restores that account’s current usage view.

### Five-minute automatic refresh and sign-in

Select **Auto off** beside Codex, Claude or Antigravity to turn on **Auto 5m** for that provider. Each switch starts off and its setting is saved on this device. While qhud runs, it checks each enabled provider about every five minutes. **Checked** shows the last successful reading for that account and workspace. If only some accounts respond, only their rows advance. Other rows retain their previous figures and times. Repeated failures or rate limits delay the next attempt. Select ⟳ for an immediate check.

| Provider | How qhud uses the sign-in |
| --- | --- |
| Codex | The installed Codex CLI can renew its saved login. qhud verifies each member and workspace before displaying personal or team usage. |
| Claude | qhud asks the installed Claude Code CLI for usage in each account and organization without sending a model prompt. Claude Code renews the session when the provider allows it. |
| Antigravity | qhud uses the Google email reported by the desktop service to identify its quota. On Windows, automatic checks pause when the app closes. Select ⟳ to check the official CLI’s usage. |

The provider controls credential expiry. Automatic refresh never opens a sign-in window. If Codex or Claude asks for approval, use the account row’s sign-in action below. For Antigravity, sign in to Google in the provider app.

### Reconnect a Windows account (v0.8.4)

Select **Sign in again** on the personal or team row with an expired credential. If an isolated profile already has the wrong email or organization, select **Sign in to this account**. Claude pre-fills the email and preselects a verified organization when available. Codex tries its saved session first. If a new login is needed and the workspace ID is known, Codex restricts sign-in to that workspace.

If the browser shows another account, switch to the row’s email before approving. qhud verifies the new login in a separate profile. If the email or workspace differs, the existing connection stays in place. Once they match, qhud requests usage and shows whether it received a fresh reading for that row.

### Check Claude limit resets (v0.8.4)

A count returned by the usage feed takes priority, including zero. When the feed omits the count, qhud can use the latest observation for the same member and organization. Record the offers shown in Claude **Settings → Usage → Limit resets** under `claude_reset_observations` in `accounts.json`. Expand **last observed** to see the quantity and expiry of each type and when it was checked. Offers drop out of the total at expiry. Update the observation after using a reset in Claude.

### Reading a price chip

Each blue chip shows one monthly list price. **m** means monthly billing. **y** shows the monthly equivalent of annual billing. Monthly-only plans also carry **m**. If the billing cycle is unknown, the chip shows the monthly list price without a suffix. A saved billing cycle applies only when the provider, email, workspace and plan all match. Expand the row for pricing details.

Codex Business and Claude Team prices are per seat. Standard shows **$25 m** for monthly billing or **$20 y** for annual billing. Premium shows **$125 m** or **$100 y**. qhud uses a seat recorded from the Codex workspace admin page or the member seat reported by Claude Code. Claude’s **Max 5x** describes a usage tier. If the seat type is missing, the chip shows a public starting price such as **$25+**. A reported discounted or special Claude seat without a published rate shows **Price unknown**.

In the Korean interface, Google AI Pro shows **₩29,000 m** or **₩24,167 y** (₩290,000 annually). Blue fill represents $200 per unit, so $500 fills 2.5 units and $0 leaves the track empty. A won-denominated chip uses the US monthly equivalent for the same billing cycle to scale its fill. The 5H and 7D bars show usage.

## 查看账户用量

每个服务商下的工作区按邮箱分组，每组先列出个人工作区，再列出团队工作区。每一行显示该工作区的用量和服务商提供的额度重置时间。点击服务商标题可查看连接详情，其中会显示已知的凭据到期时间。点击 ⟳ 刷新用量。

如果个人档案记录了在 Claude 网页端确认的 **Free** 套餐，个人行会显示**不提供用量**。同一邮箱的团队用量可在团队行查看。如果服务商返回个人工作区的用量，个人行会显示实际数值。

展开“支持模型”可查看有核查日期的套餐说明与额外计费条件，账户当前可选的模型以服务商应用为准。

### 关闭 Antigravity 桌面应用后手动查询（v0.8.6）

在 Windows 上，开启**自动 5 分钟**后关闭 Antigravity 桌面应用，状态会变为**自动已暂停**。点击 Antigravity 旁的 **⟳**，即可通过官方独立 CLI（`agy` 1.5.22 及以上版本）保存的 Google 登录查询订阅额度。在终端执行 `qhud --agy-usage` 也可进行相同的查询。重新打开桌面应用后，已开启的五分钟自动刷新会恢复。

**手动查询 · 邮箱未确认**显示 Antigravity 最近一次 CLI 查询的结果。CLI 返回的配额数据不含邮箱，因此 qhud 在服务商下显示一组用量进度条和本次查询成功的时间。CLI 确认套餐时也会显示套餐名称。展开**之前确认的账号记录**，可查看每个已确认的邮箱、当时的用量和查询时间。已保存的结算周期只用于相应邮箱的记录。桌面应用返回带有已确认邮箱的新额度后，会恢复该账号的当前用量视图。

### 每五分钟自动刷新与登录

点击 Codex、Claude 或 Antigravity 旁的**自动已关**，即可为该服务开启**自动 5 分钟**。每个开关默认关闭，设置保存在本机。qhud 运行期间，各服务约每五分钟独立查询一次。**已查**显示该账户和工作区上次成功取得用量的时间。只有部分账户返回用量时，只更新对应行，其他行保留上次结果和时间。连续失败或受到限流时，重试间隔会延长。也可点击 ⟳ 立即查询。

| 服务 | 登录与用量查询 |
| --- | --- |
| Codex | 已安装的 Codex CLI 可续期已保存的登录。qhud 核对成员和工作区，再分别显示个人与团队用量。 |
| Claude | qhud 通过本机 Claude Code CLI 查询各账户和组织的用量，查询过程不会向模型发送消息。服务允许续期时，由 Claude Code 自动处理。 |
| Antigravity | qhud 通过桌面服务返回的 Google 邮箱确定额度所属账号。在 Windows 上关闭应用后会暂停自动刷新。点击 ⟳ 可通过官方 CLI 查询用量。 |

凭据有效期由服务商决定。自动刷新不会打开登录窗口。如果 Codex 或 Claude 要求重新授权，请使用下文所述的账户行登录按钮。Antigravity 用户请在其应用中登录 Google。

### 在 Windows 上重新连接指定账户（v0.8.4）

在凭据已过期的个人或团队行点击**重新登录**。如果独立配置中已连接其他邮箱或组织，请点击**登录此账户**。Claude 会预填该行的邮箱，并在有已核实的组织时预选该组织。Codex 会先尝试使用已保存的会话。如果需要重新登录且工作区 ID 已知，Codex 会将登录限制在该工作区。

如果浏览器显示其他账户，请先切换到该行的邮箱再授权。qhud 会在单独的配置目录中验证新的登录信息。如果邮箱或工作区不符，原有连接会保留。匹配后，qhud 会查询用量，并显示该行是否已取得最新数据。

### 查看 Claude 限额重置券（v0.8.4）

用量接口返回的重置券数量优先，零张也会显示。如果接口未提供数量，qhud 可以使用同一成员和组织的最新核对记录。在 Claude 的**设置 → 用量 → 限额重置**中核对后，将重置券记录到 `accounts.json` 的 `claude_reset_observations`。展开**上次确认**可查看各类型的数量、到期时间和最后核对时间。到期的重置券会从总数中移除。在 Claude 中使用重置券后，请更新记录。

### 查看价格标签

每个蓝色标签显示一个月度标价。**m** 表示月付，**y** 表示年付时折算的月均价。仅支持月付的套餐也标有 **m**。付款周期未知时，只显示按月付费的标价。已记录的付款周期仅用于服务商、邮箱、工作区和套餐均匹配的行。展开该行可查看价格依据。

Codex Business 和 Claude Team 按席位计价。Standard 月付显示 **$25 m**，年付显示 **$20 y**。Premium 分别显示 **$125 m** 或 **$100 y**。qhud 使用从 Codex 工作区管理页面核实并记录的席位类型，或 Claude Code 提供的团队成员席位。Claude 的 **Max 5x** 表示用量等级。缺少席位信息时，标签会显示公开起价，例如 **$25+**。如果 Claude 返回折扣席位或其他特殊席位且该席位没有公开定价，标签会显示“价格未确认”。

在韩语界面中，Google AI Pro 月付显示 **₩29,000 m**，年付显示 **₩24,167 y**（每年 ₩290,000）。蓝色填充每格代表 $200，$500 填充 2.5 格，$0 留空。韩元标签按同一付款周期的美国月均标价确定填充长度。5H 和 7D 进度条显示用量。

v0.8.6 · [릴리스 노트](https://github.com/chquandogong/qhud/blob/main/docs/i18n/ko/docs/05-ops/releases/v0.8.6.md) · [Release notes](https://github.com/chquandogong/qhud/blob/main/docs/05-ops/releases/v0.8.6.md) · [发布说明](https://github.com/chquandogong/qhud/blob/main/docs/i18n/zh-CN/docs/05-ops/releases/v0.8.6.md) · [최신 버전 다운로드 · Download latest release · 下载最新版](https://github.com/chquandogong/qhud/releases/latest)
