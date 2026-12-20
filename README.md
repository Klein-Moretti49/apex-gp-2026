# APEX GP 2026 · 非官方 F1 3D 浏览器赛车游戏

一个打开即玩的 3D 方程式赛车游戏：**25 条真实赛道轮廓**、10 支虚构车队 / 19 名 AI 车手、六套玩家涂装、大奖赛（发车格 → 五灯起步 → 完整比赛）与计时赛两种模式，动态天气、昼夜与 ERS / DRS，并支持**手机横屏座舱布局、侧边常驻路线图与实时排名、S1/S2/S3 刷紫分段计时**。

> 非官方同人概念作品，与 Formula 1、FIA 及任何车队、厂商无关；所有车队、车手与涂装均为虚构。

![赛道选择](https://aka.doubaocdn.com/s/IoQPtxoxok)

## 立即开玩

- **在线试玩（豆包网页版，即点即玩）**：<https://4ms7ytg7h7fku.doubao.link/app/app_17m9xsqew7m>
- **在线试玩（GitHub Pages）**：<https://klein-moretti49.github.io/apex-gp-2026/> — 仓库管理员在 Settings → Pages 把 Source 设为 “GitHub Actions”（或手动运行一次 [Pages 工作流](.github/workflows/pages.yml) 并批准启用）后即可生效；工作流会自动拉取最新的单文件构建并发布。
- **本地运行**：下载单文件 [`index.html`](https://aka.doubaocdn.com/s/vTEwnNTPFC) 后双击即可，约 1.0 MB，three.js、样式与 25 条赛道数据全部内联，无需服务器、无需联网。
- 低配设备或核显可附加 `?low=1`（如 `index.html?low=1`）：关闭抗锯齿与阴影并降低渲染分辨率。游戏也会自动检测帧率，低于 40 fps 时自动降低画质。
- 手机端提供**可拖拽旋转的 F1 方向盘控件**（转动多少、赛车就转向多少，松手自动回正）、油门、刹车、ERS 与视角 / 复位按键；竖屏菜单有一键「⤢ 横屏全屏」按钮，并提示把手机横过来。
- **横屏游戏布局**：手机横过来（`orientation: landscape` 且高度 ≤ 520px、宽度 ≤ 1100px 自动进入）后，驾驶视野占左侧约 70%，**右侧固定侧边栏同时常驻实时排名榜与全局路线图**，两者均不接收触控事件（`pointer-events: none`），油门 / 刹车 / 方向盘 / ERS 全部留在左侧驾驶区，互不遮挡。
- 座舱视角为真实驾驶员眼位：可见 Halo 光环与中央支柱、3D 方向盘（随转向转动，顶部换挡灯随机转速点亮，中央遥测屏实时显示圈速 / 档位 / 车速）和戴手套的双手，后视镜镜片朝向驾驶员。
- **实时排名与刷紫分段**：HUD 计时卡里有 S1 / S2 / S3 三个分段块——**紫 = 全场最快**（GP 对比全场最快 AI 理论基准，TA 对比赛道纪录 / 本场最快）、**绿 = 个人最快**、**黄 = 更慢**、灰 = 无效圈；分段完成时弹提示并播双音调。最快圈持有者同样用紫底 `FL` 标记（计时卡与排名榜同步），刷出全场最快圈会触发「紫圈 · 全场最快！」横幅，名次每有变化 HUD 即弹出 `▲ n` / `▼ n` 箭头。
- **路线指引**：路面上铺有随车速变色的**行车线**（绿 = 全油门，黄 = 收油滑行，红 = 重刹入弯），开赛前与任意时刻都可呼出**全局路线图**（完整轮廓 + 走线 + DRS 区 + 计时分界 + AI 与玩家位置箭头）；右下角小地图也同步叠画彩色走线。

## 操作

| 按键 | 功能 |
| --- | --- |
| `W` / `↑` | 油门（起步时控制引擎转速） |
| `S` / `↓` | 刹车；**停稳后继续按住约 0.2 秒 → 挂入倒挡 R**（继续按住即倒车，松开滑行；按 `W` / 油门回到前进挡）。倒车时转向与前进相反，和真车一样 |
| `N` | 打开 / 关闭全局路线图（发车格上自动显示） |
| `L` | 开 / 关路面行车线（偏好会记住） |
| `A` `D` / `←` `→` | 转向 |
| `E`（或 `Shift`） | ERS 电能加速（每圈有固定电量，可回收） |
| `C` | 切换视角：车载追随 / T-Cam / 真实座舱（3D 方向盘 + 手套 + Halo） |
| 手机端左下角方向盘 | 按住并顺 / 逆时针拖动来转向（模拟量），松手自动回正；键盘 `A` `D` 时它也会跟着转 |
| 手机端「地图」「走线」 | 对应 `N` / `L`：随时呼出 / 收起全局路线图、开关路面行车线（横屏时地图停靠右侧栏，「地图」键只折叠 / 恢复地图，排名榜始终保留） |
| 手机竖屏菜单「⤢ 横屏全屏」 | 一键进入全屏并尝试锁定横屏方向 |
| `R` | 回到赛道 |
| `Esc` / `P` | 暂停 / 继续 |
| `M` | 静音 |

## 玩法

- **路线辅助**：路面行车线用颜色标出每个位置的建议操作（绿 = 全油门、黄 = 收油、红 = 刹车点）；发车格上自动弹出全局路线图，比赛中按 `N`（手机点「地图」）随时查看，上面有赛道轮廓、彩色走线、蓝色 DRS 区、计时段分界、行驶方向箭头、起终点线、全部 AI 红点以及代表你的白色箭头（红色脉动光晕）；座舱视角的机位向驾驶员左眼侧略偏（和真实 F1 车载机位一样），Halo 中央支柱不会挡住正前方的路面与走线。
- **倒车**：车辆完全停稳后继续按住刹车约 0.2 秒即挂入倒挡（HUD 档位变琥珀色 `R`，并提示“倒挡 R”），继续按住刹车即向后加速（限速约 45 km/h），倒车时打方向车头朝反方向摆动；松开刹车靠阻力减速，按油门立即退出倒挡前进。
- **横屏座舱**：横屏时真实座舱视角（3D 方向盘 + 手套 + Halo）在左侧大视野中显示，方向盘控件在左下、油门 / 刹车在右下、地图 / 走线 / 视角 / 复位在左缘竖列，右侧栏上方是带行车线的全局路线图、下方是实时排名（GP 显示前 7 名 + 你自己，TA 显示计时规则）。
- **实时排名**：每 0.12 秒重算一次名次与差距（按与领跑者的赛道距离 / 平均车速估算秒差），桌面 GP 显示前 10 名 + 玩家（不在前十时以 `• • •` 分隔），手机横屏显示前 7 名 + 玩家；玩家行高亮为 `YOU`，最快圈持有者行带紫底 `FL` 标。
- **大奖赛（GP）**：从五灯起步，与 19 名 AI 车手同场竞速（三档 AI 难度：新秀 / 职业 / 传奇）。默认以中游位置发车，可选 3 / 5 / 8 圈。发车格、DRS 区、维修区墙面、赛道边界判罚（切弯警告、单圈作废）与比赛成绩结算齐全。
- **计时赛（TA）**：单车刷圈，3 圈内取最快圈速，金 / 银 / 铜牌分别对应理想圈速的 109% / 116% / 127%。
- **天气**：干地与湿地任选；湿地抓地力大幅下降，AI 也会放慢节奏。雨天有雨幕、雾气与湿滑路面反光。
- **纪录**：每个赛道、模式、天气组合的最佳圈速保存在浏览器 `localStorage`（键 `apexgp2026.best.v1`）。
- **驾驶物理**：抓地力与侧滑、随速度变化的转向能力、下压力带来的高速弯能力、空气阻力、引擎功率曲线、刹车距离、出界降速、草地 / 缓冲区抓地力衰减等均由自研物理模拟驱动，纯 JavaScript + Three.js 实现。

## 25 条赛道

2026 赛季实际 23 站 + 原定巴林（Sakhir）与沙特（Jeddah），共 25 条真实赛道轮廓（米制等距重采样 720 点）：

| 区域 | 赛道 |
| --- | --- |
| 大洋洲 | 墨尔本 Albert Park |
| 亚洲 | 上海、铃鹿、雪邦、新加坡 Marina Bay |
| 中东 | 萨基尔、吉达、卢赛尔、阿布扎比 Yas Marina |
| 欧洲 | 摩纳哥（蒙特卡洛街道赛道）、巴塞罗那、施皮尔贝格 Red Bull Ring、银石、斯帕、布达佩斯、赞德沃特、蒙扎、马德里、巴库 |
| 美洲 | 迈阿密、蒙特利尔、奥斯汀、墨西哥城、圣保罗 Interlagos、拉斯维加斯 |

每条赛道都依据真实轮廓生成，带有各自的长度、弯道数、宽度、缓冲区宽度、主题景观与光照氛围（如蒙扎的树林公园、新加坡与拉斯维加斯的夜景霓虹、斯帕的阿登森林阴雨、阿布扎比的黄昏码头等）。

> 说明：F1 官方此前公布的 2026 赛历为 24 站，随后调整为 23 站（巴林大奖赛移师雪邦，沙特站取消）。为保证“全赛道”完整，游戏同时保留了原定 Sakhir 与 Jeddah 供自由选择，两条在菜单中标注为“经典”。

![手机横屏：右侧常驻实时排名与全局路线图，左侧驾驶区不遮挡](https://aka.doubaocdn.com/s/BK5KLIemOy)
![手机横屏座舱视角 + 侧边栏](https://aka.doubaocdn.com/s/0lyaovdg53)
![手机横屏 · 刷紫圈：紫圈横幅 + FL YOU](https://aka.doubaocdn.com/s/Ruoe8BOvZl)
![手机横屏 · S1 紫区 35.055](https://aka.doubaocdn.com/s/ApcrexaYqv)
![手机横屏 · 摩纳哥街道赛 + 侧边路线图](https://aka.doubaocdn.com/s/ig37aRxxgI)
![桌面 · S1 紫区与刷紫提示](https://aka.doubaocdn.com/s/qTVfu14qL4)
![桌面 · 实时排名前十 + FL 标记](https://aka.doubaocdn.com/s/DFYc7auScP)
![竖屏 · 把手机横过来提示与横屏全屏按钮](https://aka.doubaocdn.com/s/JVKeHJsvHX)
![发车格上的全局路线图](https://aka.doubaocdn.com/s/Qe4uJaVUUC)
![蒙扎 · 路面行车线与追逐视角](https://aka.doubaocdn.com/s/i9QWiVCxfb)
![蒙扎 · 座舱视角也能看到前方行车线](https://aka.doubaocdn.com/s/MTcIiMbJri)
![比赛中按 N 呼出全局路线图](https://aka.doubaocdn.com/s/lkUU7vCZuB)
![摩纳哥 · 街道赛走线](https://aka.doubaocdn.com/s/fb6Wg5z0rr)
![按住刹车停稳后挂入倒挡 R](https://aka.doubaocdn.com/s/W2A8zqUWv5)
![五灯起步](https://aka.doubaocdn.com/s/fkjVREuPl1)
![蒙扎追逐视角](https://aka.doubaocdn.com/s/rkkJopScFz)
![蒙扎座舱视角](https://aka.doubaocdn.com/s/9zXYO6bKG5)
![蒙扎座舱视角 · 转动方向盘入弯](https://aka.doubaocdn.com/s/jL1JEEb5os)
![新加坡夜赛](https://aka.doubaocdn.com/s/BqhgnJEIvZ)
![拉斯维加斯夜赛](https://aka.doubaocdn.com/s/oy4X7gJDgZ)

<p>
  <img src="https://aka.doubaocdn.com/s/aUjyf4jsmu" width="300" alt="手机端赛道选择">
  <img src="https://aka.doubaocdn.com/s/ySN381wQzq" width="300" alt="手机端比赛画面">
  <img src="https://aka.doubaocdn.com/s/biAiIxpgh9" width="300" alt="手机端座舱视角与方向盘控件">
</p>
<p>
  <img src="https://aka.doubaocdn.com/s/P7UVVMhJUt" width="300" alt="手机端发车格全局路线图">
  <img src="https://aka.doubaocdn.com/s/0yMAldaA8t" width="300" alt="手机端路面行车线与地图/走线按钮">
  <img src="https://aka.doubaocdn.com/s/6m4bIEisL6" width="300" alt="手机端全局路线图">
</p>

## 技术栈与构建

- 渲染：Three.js r169（WebGL），自研赛道 / 环境 / 车辆程序化建模，无外部贴图与模型资源。
- 音频：Web Audio API 实时合成引擎声、风噪、换挡、路肩颠簸与碰撞音效（无外部音频文件）。
- 打包：源码采用模块化结构（`main.js` / `sim.js` / `track.js` / `environment.js` / `cars.js` / `audio.js` / `style.css`），由 esbuild 压缩为 IIFE 并内联 CSS、JS 与 25 条赛道数据，输出单个自包含的 `index.html`（约 1.0 MB）。
- 自动化验证：Playwright 主流程回归 36 项全部通过（菜单筛选、选赛道、换涂装、起步、自动驾驶、DRS / ERS、暂停、三档视角与座舱方向盘 / 换挡灯 / 遥测屏、复位、完整 GP 与 TA、结算、本地纪录、出界判罚、湿地、再战等）；手机端方向盘拖拽 / 转向方向专项回归 9 项通过；路线与倒车专项回归 16 项通过（全局地图自动显示 / `N` 开关 / 画布实际绘制、行车线生成与 `L` 开关及偏好记忆、普通刹停不误挂倒挡、停稳按住进入 R、倒车速度上限 12.5 m/s、倒车转向反向、按油门回前进挡）；横屏 / 侧边地图 / 实时排名 / 刷紫分段专项回归 36 项通过（横屏侧边栏地图停靠与折叠恢复、排名榜常驻且 `pointer-events:none` 不挡操控、油门与方向盘拖拽仍可操作、无重叠；桌面 GP 前十 + FL 标记 + 名次升降箭头；TA 首圈 S1/S2/S3 三紫、紫圈横幅、FL 显示 YOU；竖屏横屏全屏按钮与旋转提示）；25 条赛道逐条建场景 + 自动驾驶冒烟测试全部通过。

```
index.html                 单文件可玩版本（由仓库 Pages 工作流获取并发布）
.github/workflows/pages.yml GitHub Pages 自动部署
src/ ...                   模块化源码（随构建产物交付）
scripts/                   构建与回归测试脚本
data/circuits/             原始赛道 GeoJSON（bacinger/f1-circuits）
screenshots/               截图
```

## 已知限制

- 这是浏览器端的轻型街机化模拟，物理与 AI 追求“好开、有竞争感、像那么回事”，并非官方级别的硬核模拟器；AI 完赛差距为按终点线位置的估算值。
- 无头浏览器 / 纯软件渲染环境帧率很低属于正常现象，真实 GPU 设备下可流畅运行。
- 音频由代码实时合成，未使用真实录音采样。

## 许可与致谢

本项目代码以 MIT License 发布，详见 [LICENSE](LICENSE)。第三方组件与数据许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

- [three.js](https://threejs.org/) — MIT License, © 2010-2024 three.js authors
- 赛道轮廓数据：`bacinger/f1-circuits`（MIT License, © 2019-2025 Tomislav Bacinger）—— `Circuit geometry adapted from bacinger/f1-circuits (MIT License, (c) 2019-2025 Tomislav Bacinger). Normalised to metres.`
