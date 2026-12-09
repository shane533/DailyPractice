# 每日练习

把口算、拼音、笔顺、中译英四个训练工具整合为一个单页 PWA，面向幼小衔接 / 中小学阶段儿童，手机、平板优先。

## 功能

首页选择科目 → 选择难度 → 开始答题 → 结算 → 订正错题。四科各自保留原有题数、时限、难度、判题和订正逻辑：

| 科目 | 题数 | 时限 | 难度 |
|------|------|------|------|
| 口算 | 20 | 2 分钟 | 10/20/50 以内 × 进位/不进位，共 6 档 |
| 拼音 | 10 | 2 分钟 | 一二年级 1600 / 小学 3000 / 常用 3500 / 规范 8105，共 4 档 |
| 笔顺 | 10 | 5 分钟 | 一年级 467 字（≤10 笔）/ 一至二年级 1897 字 / 一至三年级 2074 字，共 3 档 |
| 中译英 | 20 | 1 分 30 秒 | 小学低年级 / 小学高年级 / 初中，共 3 档（看中文选英文） |

- 口算：九宫格数字键盘，支持退格、回车提交。
- 拼音：26 键全键盘，`v` 键输入 `ü`；声调可拖拽到元音上，也可点选声调再点元音；多音字任一标准读音均判对，支持轻声。
- 笔顺：分一年级 / 一至二年级 / 一至三年级三个难度，一年级只从 10 笔及以下的字中抽题。屏幕中间显示整字，下方按笔画数显示可点击的笔画卡片；按正确笔顺依次点击，选满后「确认」提交。答题过程中不提示对错，全部完成后统一结算；支持撤销、清空，点击已选卡片可取消。
- 中译英：三选一，中文题目与选项均可朗读，显示中文拼音提示。
- 四科均支持错题订正，答对才进入下一题，订正不改变原成绩。
- 答题页左上角可二次确认退出测试，返回主界面，不保存本次成绩。
- 每科开始测试时播放 Ready → Go! 开场动画与语音（系统 TTS），Go 播报结束后才开始计时。
- 结算时按成绩随机显示鼓励大字，并播放对应的预录制语音（全对 / 错 1 题 / 错 2 题以上）；超时档改用系统 TTS 播报。
- 结算表演逐项揭晓：鼓励语弹入、成绩与按钮错峰出现；全对时同时绽放多朵烟花，覆盖在成绩条目上方，带光晕、闪光环和闪烁拖尾（约 4 秒），并播放 Web Audio 合成的奖励音效。
- 历史记录按科目分别保存，沿用原应用的 localStorage key，可与旧版记录共存。

## 文件结构

```
DailyPractice/
├── index.html                 # 统一外壳 + 四科逻辑（内联 CSS/JS）
├── data/
│   ├── pinyin-data.js         # 8105 字读音 + 4 档字表（来自 PinyinQuiz）
│   ├── pinyin-words.js        # 汉字常见组词（来自 PinyinQuiz）
│   ├── en-words.js            # 课标英语词汇表（来自 WordQuiz2）
│   ├── stroke-manifest.js     # 笔顺字表元数据 + 分片清单（约 21KB）
│   ├── stroke-db-v2-1.js … -36.js # 笔顺笔画数据分片（每片约 100KB，按需加载）
│   └── STROKE_DATA_LICENSE.txt  # 笔画数据的 Arphic Public License
├── manifest.webmanifest       # PWA 元信息
├── sw.js                      # Service Worker（离线缓存）
├── Changelog.md               # 版本改动记录
├── 全对.m4a / 错一道.m4a / 错两道.m4a  # 结算语音素材（预录制，AAC）
├── icon.svg                   # 图标源文件
├── icon-192.png / icon-512.png / apple-touch-icon.png
├── favicon-32.png / favicon.ico
└── README.md
```

口算 / 拼音 / 英语数据通过 `<script src>` 在启动时加载；笔顺 `stroke-manifest.js` 只是约 21KB 的字表元数据，3.6MB 笔画数据拆成约 36 个 100KB 分片（`stroke-db-v2-1.js` … `-36.js`），进入笔顺时按需串行加载（带自动重试和进度提示，之后由浏览器 / Service Worker 缓存）。`file://` 双击打开也能正常使用；PWA 相关能力（离线缓存、添加到主屏幕）需要 HTTP(S)。

## 本地预览

```bash
cd DailyPractice
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

也可以直接双击 `index.html`。注意 `file://` 下 iOS Safari 可能在 7 天后清理 localStorage，长期使用建议部署后添加到主屏幕。

## 部署与更新

1. 把整个 `DailyPractice/` 目录推到 GitHub 仓库，在 Settings → Pages 选择分支根目录。
2. 用 Safari / Chrome 打开 GitHub Pages 链接，添加到主屏幕。
3. **每次发版需同步更新 `index.html` 的 `APP_VERSION` 与 `sw.js` 的 `CACHE_VERSION`**（两者保持一致，如 `1.0.1` / `v1.0.1`），否则旧 Service Worker 会继续命中旧缓存。
4. 笔顺数据由 `data/stroke-manifest.js` + `data/stroke-db-v2-1.js` … `-36.js` 组成，部署时请一起上传；旧的 `data/stroke-data.js`、`data/stroke-meta.js` 和 `data/stroke-db-1.js` … `-5.js` 可删除。
5. 新版本在用户下次启动时后台激活，再下一次启动生效；如果手机上仍显示旧版，完全关闭应用后重开两次。

## 版本管理

当前版本 **2.2.2**，显示在首页右下角，定义于 [index.html](index.html) 的 `APP_VERSION`。

版本号遵循 Semantic Versioning，完整规则见 [Changelog.md](Changelog.md)：

- **PATCH**：bug 修复和小优化。
- **MINOR**：功能变化。
- **MAJOR**：仅在明确要求时更新。

每次改动按上述规则确定新版本号，然后同步更新 `APP_VERSION`、`CACHE_VERSION`，并在 Changelog 记录改动。同一版本内的小迭代可用 `v2.2.2-2` 形式的缓存版本强制刷新，界面版本保持不变。

### 开发测试面板

首页底部有临时「测试」按钮，可模拟全对 / 错 1 题 / 错 2 题 / 超时四种结算，方便调试反馈效果；面板内还可以试听奖励音效、试听三段结算录音并停止播放、试听并切换系统语音，模拟结果不写入历史记录。确认效果后，把 [index.html](index.html) 中的 `DEV_PANEL` 改为 `false` 即可隐藏入口。

## 数据与旧版兼容

- 拼音数据由 PinyinQuiz 原样复制；英语词汇由 WordQuiz2 原样复制。更新数据时覆盖对应文件并自增缓存版本。
- 笔顺字库：部编版小学语文一至三年级生字表（[字帖365](https://tianzige365.com/shengzi/index.html) 公开整理）与项目原有一二年级字表（`PINYIN_LEVELS.l1`）合并去重，共 2074 字；按年级拆成三档：一年级 467 字（只保留 10 笔及以下）、一至二年级 1897 字、一至三年级 2074 字。笔画路径来自 Make Me a Hanzi / `hanzi-writer-data` 2.0.1，按 Arphic Public License 分发，许可证见 `data/STROKE_DATA_LICENSE.txt`。更新笔画数据时同时覆盖 `data/stroke-manifest.js`（字表元数据与 `window.STROKE_DB_FILES` 分片清单）和 `data/stroke-db-v2-*.js`（各分片向 `window.STROKE_DB` 合并自己的字）。
- 历史记录 key：`calcquiz_history`、`pinyinquiz_history`、`strokequiz_history`、`wordquiz2_history`。其中 `calcquiz_history`、`pinyinquiz_history`、`wordquiz2_history` 与旧应用相同，部署在同一 GitHub Pages 域名下时旧记录会自动显示；`strokequiz_history` 为 2.0.0 新增。旧口算记录使用 `difficulty` 字段，新版读取时兼容 `level || difficulty`。
- 原三个目录（CalcQuiz / PinyinQuiz / WordQuiz2）保持不动，可继续独立使用。

## 说明

- 结算语音为预录制素材（`全对.m4a` / `错一道.m4a` / `错两道.m4a`，AAC，各约 7 秒）。替换录音时直接覆盖同名文件，并按惯例自增 `CACHE_VERSION` 即可，代码无需改动；如需每档多句随机，可在 `FEEDBACK_AUDIO` 中扩展为数组。
- 结算语音靠首次点击预解锁播放，超时档不播录音而走系统 TTS；两者都不可用时界面照常显示，不会卡住流程。
- 英语模块保持 WordQuiz2 的「看中文选英文」方向，而非 WordQuiz 第一版需求文档中的「看英文选中文」。
- 拼音订正答错时沿用原版行为：保留已输入内容并抖动提示，便于修改，不直接显示正确答案。
- 笔顺测试每次从当前难度字库中随机抽取 10 个不重复的字（一年级 467 字、一至二年级 1897 字、一至三年级 2074 字）；单题按标准笔顺逐笔判定，答题过程中只显示选中状态，确认后才进入下一题，不提示对错。
- `index.html` 暴露了 `window.__daily` 测试钩子，供自动化测试读取当前会话状态，不影响正常使用。
