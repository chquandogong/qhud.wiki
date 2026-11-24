qhud brings Codex, Claude Code and Antigravity account usage into a native Windows or Linux desktop widget.

| | 한국어 | English | 简体中文 |
| --- | --- | --- | --- |
| 사용 가이드 · User guide · 用户指南 | [한국어 가이드](https://github.com/chquandogong/qhud/blob/main/docs/i18n/ko/docs/GUIDE.md) | [User guide](https://github.com/chquandogong/qhud/blob/main/docs/GUIDE.md) | [用户指南](https://github.com/chquandogong/qhud/blob/main/docs/i18n/zh-CN/docs/GUIDE.md) |
| Windows | [설치 및 계정 연결](https://github.com/chquandogong/qhud/blob/main/docs/i18n/ko/docs/05-ops/WINDOWS.md) | [Installation and account setup](https://github.com/chquandogong/qhud/blob/main/docs/05-ops/WINDOWS.md) | [安装与账户连接](https://github.com/chquandogong/qhud/blob/main/docs/i18n/zh-CN/docs/05-ops/WINDOWS.md) |

## 계정 사용량 확인

공급자 아래에 이메일별로 개인, 팀 워크스페이스가 차례로 표시됩니다. 각 행에서 해당 워크스페이스의 사용량과 한도 초기화 시각을 확인하세요. 공급자 이름을 누르면 연결 상세 정보가 열리며, 확인 가능한 경우 인증 만료 시각도 표시됩니다. ⟳를 눌러 사용량을 갱신하세요.

Claude 웹에서 확인한 개인 **Free** 요금제를 프로필에 기록하면 해당 행에 **사용량 미제공**이 표시됩니다. 같은 이메일의 팀 사용량은 팀 행에서 확인하세요. 공급자가 개인 워크스페이스 사용량을 반환하면 개인 행에 그 값이 표시됩니다.

**지원 모델**을 펼치면 요금제별 모델과 추가 과금 조건을 볼 수 있습니다. 현재 계정에서 선택할 수 있는 모델은 공급자 앱에서 확인하세요.

### 가격 칩 읽기

파란 칩에는 월 기준 정가 하나가 표시됩니다. **m**은 월 결제, **y**는 연 결제 시 월 환산액입니다. 월 결제 전용 요금제에도 **m**이 붙습니다. 결제 주기를 모르면 월 결제 정가만 표시합니다. 저장된 결제 주기는 공급자·이메일·워크스페이스·요금제가 모두 일치할 때 적용하며, 행을 펼치면 가격의 근거를 볼 수 있습니다.

Codex Business와 Claude Team은 좌석당 요금입니다. Standard는 월 결제 **$25 m**, 연 결제 **$20 y**이고 Premium은 각각 **$125 m**, **$100 y**입니다. qhud는 Codex의 관리자 화면에서 확인해 기록한 좌석이나 Claude Code가 알려주는 팀 구성원 좌석을 사용합니다. Claude의 **Max 5x**는 사용 등급입니다. 좌석 정보가 없으면 **$25+**처럼 공개 시작 가격을 표시합니다. Claude가 할인·특수 좌석을 알려주고 해당 정가가 공개되지 않은 경우에는 **가격 미확인**으로 표시합니다.

한국어 화면의 Google AI Pro는 월 결제 **₩29,000 m**, 연 결제 **₩24,167 y**(연 290,000원)로 표시합니다. 파란색은 $200에 한 칸, $500에 2.5칸을 채우며 $0은 빈 칸입니다. 원화 칩의 길이는 같은 결제 주기의 미국 월 환산 정가로 계산합니다. 5H·7D 막대에서는 사용률을 확인할 수 있습니다.

## Reading account usage

Under each provider, workspaces are grouped by email, with Personal before Team. Each row shows that workspace’s usage and any reported reset times. Select the provider heading for connection details, including credential expiry when available. Select ⟳ to refresh usage.

If a personal profile records a **Free** plan confirmed on Claude web, its row shows **Usage unavailable**. Check the Team row for the same email’s team usage. If the provider returns usage for the personal workspace, the Personal row shows those figures.

Open **Supported models** for dated plan guidance and credit conditions. Use the provider’s model selector to check the models enabled for that account.

### Reading a price chip

Each blue chip shows one monthly list price. **m** means monthly billing. **y** shows the monthly equivalent of annual billing. Monthly-only plans also carry **m**. If the billing cycle is unknown, the chip shows the monthly list price without a suffix. A saved billing cycle applies only when the provider, email, workspace and plan all match. Expand the row for pricing details.

Codex Business and Claude Team prices are per seat. Standard shows **$25 m** for monthly billing or **$20 y** for annual billing. Premium shows **$125 m** or **$100 y**. qhud uses a seat recorded from the Codex workspace admin page or the member seat reported by Claude Code. Claude’s **Max 5x** describes a usage tier. If the seat type is missing, the chip shows a public starting price such as **$25+**. A reported discounted or special Claude seat without a published rate shows **Price unknown**.

In the Korean interface, Google AI Pro shows **₩29,000 m** or **₩24,167 y** (₩290,000 annually). Blue fill represents $200 per unit, so $500 fills 2.5 units and $0 leaves the track empty. A won-denominated chip uses the US monthly equivalent for the same billing cycle to scale its fill. The 5H and 7D bars show usage.

## 查看账户用量

每个服务商下的工作区按邮箱分组，每组先列出个人工作区，再列出团队工作区。每一行显示该工作区的用量和服务商提供的额度重置时间。点击服务商标题可查看连接详情，其中会显示已知的凭据到期时间。点击 ⟳ 刷新用量。

如果个人档案记录了在 Claude 网页端确认的 **Free** 套餐，个人行会显示**不提供用量**。同一邮箱的团队用量可在团队行查看。如果服务商返回个人工作区的用量，个人行会显示实际数值。

展开“支持模型”可查看有核查日期的套餐说明与额外计费条件，账户当前可选的模型以服务商应用为准。

### 查看价格标签

每个蓝色标签显示一个月度标价。**m** 表示月付，**y** 表示年付时折算的月均价。仅支持月付的套餐也标有 **m**。付款周期未知时，只显示按月付费的标价。已记录的付款周期仅用于服务商、邮箱、工作区和套餐均匹配的行。展开该行可查看价格依据。

Codex Business 和 Claude Team 按席位计价。Standard 月付显示 **$25 m**，年付显示 **$20 y**。Premium 分别显示 **$125 m** 或 **$100 y**。qhud 使用从 Codex 工作区管理页面核实并记录的席位类型，或 Claude Code 提供的团队成员席位。Claude 的 **Max 5x** 表示用量等级。缺少席位信息时，标签会显示公开起价，例如 **$25+**。如果 Claude 返回折扣席位或其他特殊席位且该席位没有公开定价，标签会显示“价格未确认”。

在韩语界面中，Google AI Pro 月付显示 **₩29,000 m**，年付显示 **₩24,167 y**（每年 ₩290,000）。蓝色填充每格代表 $200，$500 填充 2.5 格，$0 留空。韩元标签按同一付款周期的美国月均标价确定填充长度。5H 和 7D 进度条显示用量。

v0.8.3 · [릴리스 노트](https://github.com/chquandogong/qhud/blob/main/docs/i18n/ko/docs/05-ops/releases/v0.8.3.md) · [Release notes](https://github.com/chquandogong/qhud/blob/main/docs/05-ops/releases/v0.8.3.md) · [发布说明](https://github.com/chquandogong/qhud/blob/main/docs/i18n/zh-CN/docs/05-ops/releases/v0.8.3.md) · [최신 버전 다운로드 · Download latest release · 下载最新版](https://github.com/chquandogong/qhud/releases/latest)
