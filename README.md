<p align="center">
  <a href="https://matrix.docworkbox.com/"><img src="assets/v1.0.0/lora-matrix-icon.png" width="88" height="88" alt="LoRA Matrix 图标"></a>
</p>

<h1 align="center">LoRA Matrix</h1>

<p align="center">
  <strong>固定提示词和种子，把不同 LoRA 强度下的图片和视频并排比较。</strong><br>
  自己盲选，或让 Agent 看图、打分，推荐合适的强度。
</p>

<p align="center">
  <a href="https://matrix.docworkbox.com/">访问官网</a>　·　
  <a href="https://github.com/DocWorkBox/LoRA-Matrix/releases/download/v1.0.1/LoRA-Matrix-1.0.1.exe">下载 Windows 版</a>　·　
  <a href="https://github.com/DocWorkBox/LoRA-Matrix/releases/download/v1.0.1/LoRA-Matrix-1.0.1.dmg">下载 macOS 版</a>　·　
  <a href="https://github.com/DocWorkBox/LoRA-Matrix/releases/tag/v1.0.1">v1.0.1 发布说明</a>
</p>

![LoRA Matrix 1.0.0 深色工作台，Z-Image 桌面机器人原模型与不同 LoRA 强度对比](assets/v1.0.0/workbench-dark-1.0.0.jpg)

上排是 Z-Image 原模型的输出，下排是同一只桌面机器人在 `0.40`、`0.60`、`0.80`、`1.00` 下的实测结果。**强度起点、终点和步进都能自定义**。如果喜欢中间两张，可以把下一轮缩到 `0.60–0.80`，每隔 `0.05` 再比一次。

<details>
<summary>查看浅色工作台</summary>

![LoRA Matrix 1.0.0 浅色工作台，同一组 Z-Image 评测记录](assets/v1.0.0/workbench-light-1.0.0.jpg)

</details>

## 跑第一轮对比

先连接本地或远程 **ComfyUI**，也可以选择 **RunningHub 国内站或国际站**，填写对应站点的 API Key。安装包不含模型和算力，云端生成可能产生费用。普通矩阵测试、盲选、历史和导出均无需登录。

| 步骤 | 第一次建议这样设置 |
| --- | --- |
| 01　模型 | 选择与 LoRA 训练时一致的基础模型，检查所需节点和权重。 |
| 02　提示词 | 先用一组提示词。做参考图编辑时，让各档强度使用同一张参考图。 |
| 03　LoRA | 选一个 LoRA，加入原模型基准。强度从 `0.40` 到 `1.00`，步进 `0.20`。 |
| 04　采样 | 固定一个种子和一组采样参数。此例预计生成 5 张图，确认任务数后启动矩阵测试。 |

<details>
<summary>展开四步设置截图 · LoRA Matrix 1.0.0</summary>

### 01　模型

自动匹配不到文件时可以手动指定。RunningHub 还支持检查并补齐模型收藏。

![模型架构与文件匹配](assets/v1.0.0/workflow-model-1.0.0.jpg)

### 02　提示词

最多添加 9 组正向提示词。支持参考素材的模型可共用图片、视频或音频，也能按组单独设置。

![提示词与参考素材](assets/v1.0.0/workflow-prompt-1.0.0.jpg)

### 03　LoRA

一轮最多比较 30 个 LoRA，原模型基准不占名额。

![选择 LoRA 和设置强度范围](assets/v1.0.0/workflow-lora-1.0.0.jpg)

### 04　采样

最多添加 8 组种子，还能组合测试采样器和调度器。任务数随组合增加，开跑前请核对预计用量。

![采样参数、输出尺寸与预计任务数](assets/v1.0.0/workflow-sampling-1.0.0.jpg)

</details>

## 让 Agent 评分并推荐强度

用邮箱注册 Doc_workBox 免费会员。首次注册需验证邮箱并设置密码。登录后，点击桌面端右上角的 **接入 Agent**。通过 MCP 可接入 Codex、Antigravity（反重力）、WorkBuddy、DeepSeek Harness 和 ZCode。豆包 Work 支持复制配置后手动导入。

保持工作台打开，选择支持图像输入的客户端和模型。可以直接把这段话发给 Agent，再按自己的评测目标修改。

> 用 LoRA Matrix 固定当前提示词和种子，保留原模型基准。先列出强度和预计任务数，等我确认后运行。逐张比较机器人的脸部特征、外壳材质和手指细节，给未评分的图片写入星级。推荐一个适合保留角色特征的强度，说明它比相邻两档好在哪里。

在工作台确认用量后才会提交生成任务。授权的 Agent 可以读取本批缩略图，接入前请确认你信任所选客户端和模型服务。可在面板暂停指定客户端，退出登录后 MCP 访问会暂停。

## 隐藏参数，先选你喜欢的结果

竞技场把同一提示词和参考条件下的结果两两并排，选完再揭晓参数。对比视频时，两侧可同步播放，声音可切换到其中一侧。

![LoRA Matrix 1.0.0 竞技场，隐藏参数后盲选两张机器人图片](assets/v1.0.0/arena-blind-1.0.0.jpg)

- **整理结果**　按半星评分，用星级筛选，切换 X、Y 轴查看不同组合。测试配置侧栏可以收成图标，也能展开到全窗口。
- **导出与复用**　图片矩阵可按当前布局导出 PNG 对比画布，ZIP 附带 `测试配置.txt`。在本机历史中可重命名评测、查看评分并复用参数。需要长期保留的视频请及时下载原文件。

## 模型与模式

内置 [62 项模型与模式配置](https://matrix.docworkbox.com/#models)，涵盖 28 项图像生成、15 项图像编辑、14 项视频与音视频、5 项实验配置。1.0 系列为 Ideogram 4.6 Dev、SenseNova U1.6 8B MoT、Fibo 2.0 Dev、P-H3-Image 和 MiniMax H3 Image 增加了生成和编辑入口。能否运行取决于所连接环境的节点、模型文件与可用算力。

## 下载与更新

| 系统 | 1.0.1 完整包 | 安装方式 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [LoRA-Matrix-1.0.1.exe](https://github.com/DocWorkBox/LoRA-Matrix/releases/download/v1.0.1/LoRA-Matrix-1.0.1.exe) | 便携版，下载后直接运行 |
| macOS · Apple 芯片 | [LoRA-Matrix-1.0.1.dmg](https://github.com/DocWorkBox/LoRA-Matrix/releases/download/v1.0.1/LoRA-Matrix-1.0.1.dmg) | 打开镜像，将应用拖入「应用程序」 |

[SHA-256 校验值](https://github.com/DocWorkBox/LoRA-Matrix/releases/download/v1.0.1/SHA256SUMS.txt) · [历次发布](https://github.com/DocWorkBox/LoRA-Matrix/releases) · [夸克网盘](https://pan.quark.cn/s/7ce9f891c838)（网盘版本以分享页为准）

- **自动检查更新**　新版 1.0.1 启动时向官网查询版本，运行中每 30 分钟检查一次，连接失败 5 分钟后重试。更新文件仍从 GitHub 下载。选择「稍后更新」后，本次使用不再提醒。
- **从 1.0.0 升级**　退出再打开工作台，点「立即更新」只下载变化的部分，校验后点「立即重启」。没有提示时，也可直接下载完整包。
- **已安装首版 1.0.1**　同版本不会自动更新。请退出软件，用上方最新 EXE 或 DMG 覆盖一次，即可启用定时检查。
- **从 0.x 升级**　退出旧版，备份历史和连接配置，再下载对应系统的完整包。后续若运行环境变化，应用也会提示下载完整包。
- **安装提示**　macOS 版使用本地签名，未经 Apple Developer ID 签名和公证。Windows 版未做发行签名。请核对下载来源和校验值。macOS 读取已保存的连接时可能请求钥匙串授权。

## 账号与隐私

**1.0.1** 起，登录后账号按 macOS、Windows 等桌面系统分别记录首次和最近使用时间。工作台沿用图中的 1.0.0 布局和操作方式。

首次联网会登记随机安装编号、系统类别和软件版本。详细匿名使用统计需你主动开启，可随时关闭。安装编号和匿名使用编号均不与会员账号关联。桌面推广可选「今日不再推送」，登录后也可在「账号与隐私」中关闭。
