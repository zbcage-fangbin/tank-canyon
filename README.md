# Tank Canyon · 暮光穿越

![Tank Canyon gameplay screenshot](gameplay.png)

## 中文

### 这是什么

Tank Canyon 是一个可在浏览器中直接运行的 Three.js 峡谷越野游戏。玩家驾驶坦克 300 穿过暮色峡谷，寻找两名探险者并把她们接到车上，途中会遇到河道、碎石、飞跃点、树木和僵尸追逐。

游戏目前包含以下内容：

- 坦克 300 越野车辆和第三人称驾驶视角
- 峡谷、河流、树林、碎石和夕阳环境
- 涉水飞溅、泥沙、发动机、胎噪、碰撞和落地音效
- 大飞跃慢动作、撞击石块、僵尸追逐和翻车判定
- 探险者寻找与上车任务、计时和最快纪录
- 前大灯、昼夜时段、无人机视角和录屏功能
- 内置 3 首 MP3，可循环播放并用 `T` 切歌

### 怎么玩

打开 [游戏页面](https://zbcage-fangbin.github.io/tank-canyon/) 即可开始。游戏会在页面加载后准备内置音乐。浏览器限制自动播放时，先点击页面或按 `M`。

操作键位如下：

| 按键 | 功能 |
| --- | --- |
| `W` / `S` | 油门 / 刹车与倒车 |
| `A` / `D` | 左右转向 |
| `空格` | 手刹 |
| `C` | 切换追尾、车头、侧面、机盖、无人机和环绕视角 |
| `M` | 播放或暂停音乐 |
| `T` | 切换歌曲 |
| `L` | 开关前大灯 |
| `N` | 切换黎明、上午、午后、夕阳、暮光、黑夜和循环 |
| `R` | 录制最多 15 秒的游戏画面 |
| `P` | 暂停 |
| `H` | 车辆回正 |

### 本地运行

直接打开 `index.html` 通常即可运行。若浏览器限制本地模块或音频访问，请在仓库目录启动一个静态服务器，例如：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

### 仓库内容

- `index.html` 游戏主体，包含地图、车辆、角色和运行逻辑
- `music/` 内置 MP3 歌曲
- `gameplay.png` 游戏入口截图
- `.github/workflows/pages.yml` GitHub Pages 部署配置

发布版为了满足 GitHub 单文件限制，探险者的第二个高模槽位复用了同一套已内嵌的可播放角色资源。地图、车辆、玩法和交互逻辑保持不变。

## English

### What is it

Tank Canyon is a browser-playable Three.js off-road game. Drive a Tank 300 through a twilight canyon, find two explorers and pick them up, then reach the finish while crossing water, rough terrain, jump points, trees, rocks and zombie encounters.

The current build includes:

- Tank 300 off-road driving with third-person views
- A canyon environment with a river, trees, rocks and sunset lighting
- Water splash, dirt, engine, tire, impact and landing sound effects
- Large-jump slow motion, rock impacts, zombie pursuit and rollover rules
- Explorer pickup mission, timer and best-time record
- Headlights, time-of-day presets, drone views and short screen recording
- Three bundled MP3 tracks with looping playback and `T` track switching

### How to play

Open the [live game](https://zbcage-fangbin.github.io/tank-canyon/). The bundled music is prepared after the page loads. If the browser blocks autoplay, click the page or press `M` once.

| Key | Action |
| --- | --- |
| `W` / `S` | Accelerate / brake and reverse |
| `A` / `D` | Steer left / right |
| `Space` | Handbrake |
| `C` | Switch chase, front, side, hood, drone and orbit views |
| `M` | Play or pause music |
| `T` | Switch tracks |
| `L` | Toggle headlights |
| `N` | Cycle dawn, morning, afternoon, sunset, twilight, night and loop |
| `R` | Record up to 15 seconds of gameplay |
| `P` | Pause |
| `H` | Reset the vehicle |

### Run locally

Opening `index.html` directly usually works. If the browser blocks local modules or audio, start a static server in the repository folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

### Repository layout

- `index.html` contains the game, map, vehicle, character and runtime logic
- `music/` contains the bundled MP3 tracks
- `gameplay.png` is the gameplay screenshot used in this README
- `.github/workflows/pages.yml` deploys the site to GitHub Pages

To keep the published build within GitHub's single-file limit, the second high-detail explorer slot reuses the same embedded playable character resource. The map, vehicles, gameplay systems and interactions are unchanged.
