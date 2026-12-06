# 终极井字棋 · Ultimate Tic-Tac-Toe

一个**零依赖、单文件**的终极井字棋（Ultimate Tic-Tac-Toe）网页游戏，内置带 Alpha-Beta 剪枝的 AI，分五档难度。

> Ultimate Tic-Tac-Toe — a single-file, zero-dependency web game with a negamax AI in 5 difficulty levels.

## 玩法规则 / Rules

- 大棋盘是 3×3，每一格里又是一个 3×3 的小井字棋（共 9 个小子盘）。
- 你在某个子盘落子后，对手**必须去对应位置编号的那个子盘**落子；若该子盘已结束，则可任选未结束的子盘。
- 率先在大棋盘上连成一线（横向/纵向/斜向 3 个子盘）者获胜。
- 网页连接：https://nyehtrogen.github.io/Ultimate-Tic-Tac-Toe
## 难度阶梯 / Difficulty

| 档位 | 定位 | 每手行为 |
|---|---|---|
| **BASIC(EZ)** | 纯新手 | 60% 随机 + 40% 贪心，不搜索 |
| **ADVANCED(HD)** | 略高于普通玩家 | 少量失误 + 约半数浅算 3~6 层 |
| **EXPERT(IN)** | 困难 | 稳定深算 5~12 层 |
| **MASTER(AT)** | 大师 | 长考深算，几乎不失误 |
| **Re:MASTER(SP)** | 最强 | 强化评估（分叉/落点/残局）+ 深算；收敛即返回，45s 仅兜底上限 |

## 技术栈 / Tech

- **Vanilla JS，无任何依赖**，单 `index.html`。
- AI 搜索：**迭代加深 negamax** + **Alpha-Beta 剪枝** + **置换表（TT）**。
- 走法排序启发：**killer moves** + **history heuristic**（只影响搜索顺序，不改变棋力与结果）。
- 局面评估：大棋盘连线 + 子盘内线 + 落点战略。
- Web Worker 后台搜索，不阻塞 UI；主线程作为降级回退。
- 开局/存档/回溯。

## 本地运行 / Run locally

直接双击 `index.html` 即可。

> 提示：以 `file://` 打开时浏览器会拦截 blob Worker，AI 走主线程回退、思考时间被截短。想要 AI 完整发挥，建议使用pages。

## 在线试玩 / Deploy

推荐用 **GitHub Pages**：`Settings → Pages → Source: main branch / (root)`，几分钟后即可通过仓库 URL 访问。

## License

[MIT](./LICENSE)
