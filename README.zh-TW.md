# dollkit

**把角色設定圖做成可以換裝的 3D 模型。**
給 [Claude Code](https://code.claude.com/docs/en/overview) 用的技能，加上一套 Blender 程式。[English](README.md)

![設定圖、同角度的模型、設定圖加上模型外框](docs/images/person_compare.jpg)

*上：設定圖。中：模型，同一個鏡頭。下：設定圖加上模型的外框（紅線）。都是 [`example_person.py`](skills/dollkit/scripts/example_person.py) 產生的，連設定圖也是它自己畫的。*

給 Claude 一張設定圖（三面、四面或八面），它會以像素為單位讀出輪廓和線條的位置，用程式建出曲面，再用同一個鏡頭把模型和原圖並排，哪裡不一樣就改哪裡。

## 跟生成式 3D 差在哪

| | 生成式模型 | dollkit |
|---|---|---|
| 得到什麼 | 通常是黏成一塊的網格 | 身體、頭、頭髮、每件衣服、每樣道具各自獨立，共用一副骨架 |
| 換衣服 | 要自己切開、補洞 | 開關部件就好，衣服底下是完整、有穿內搭的身體 |
| 改顏色 | 改烘死的貼圖 | 每件改一個顏色數值 |
| 修細節 | 重新生成，或手動雕 | 改一個數字，重跑 |
| 時間 | 幾分鐘 | 完整角色要數小時 |
| 品質看什麼 | 模型與運氣 | 你的設定圖，以及比對得多仔細 |

今晚就要一百個背景小物，請用生成的。這套是給你會一直改下去的角色用的。

![同一個身體、兩套衣服](docs/images/person_outfits.jpg)
![拆開來看：身體、頭髮、上衣、洋裝、靴子、畫筆](docs/images/person_parts.jpg)
![繞一圈](docs/images/person_turntable.jpg)

另一個範例是一隻小雪怪，用一百多行示範怎麼從圖上量輪廓、鋪髮片、模擬披風：

<img src="docs/images/mascot_compare.jpg" width="420" alt="小雪怪：設定圖、模型、疊圖">
![小雪怪繞一圈](docs/images/mascot_turntable.jpg)
![小雪怪拆件](docs/images/mascot_parts.jpg)

## 安裝

需要 [Claude Code](https://code.claude.com/docs/en/overview) 和 [Blender](https://www.blender.org/download/) 4.2 以上。

**用外掛安裝**（更新用 `claude plugin update dollkit@king78122`）：

```
claude plugin marketplace add king78122/dollkit
claude plugin install dollkit@king78122
```

**或手動複製：** 把 `skills/dollkit` 整個資料夾放進 `~/.claude/skills/`，讓 `~/.claude/skills/dollkit/SKILL.md` 存在（Windows 是 `%USERPROFILE%\.claude\skills\dollkit\SKILL.md`）。

接著跑一次準備程式。第一次用這個技能時 Claude 會自己跑，也可以自己在 `skills/dollkit/scripts` 裡執行：

```bash
bash setup.sh                                   # macOS、Linux、Git Bash
bash setup.sh --blender /路徑/blender           # 找不到 Blender 時
```
```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
powershell -ExecutionPolicy Bypass -File setup.ps1 -Blender "路徑\blender.exe"
```

它會從 PyPI 下載 numpy、scipy、OpenCV、trimesh、embreex（約 100 MB，解開約 350 MB）；電腦上沒有 gcc、clang、cl 時，再加一個 Zig 編譯器（約 100 MB，解開約 360 MB）。全部放在 `~/.cache/dollkit`，想換地方就設環境變數 `DOLLKIT_HOME`，刪掉那個資料夾就等於解除安裝。不會動到你的 Blender 和系統的 Python。

沒有裝 Blender 的話，`--use-bpy`（Windows 是 `-UseBpy`）會改用 PyPI 上的 Blender 套件，但 Python 版本必須剛好符合（寫這份說明時是 3.13）。

## 第一次使用

```bash
bash run.sh example_person.py out/person        # Windows：.\run.ps1 example_person.py out\person
bash run.sh compare.py out/person/Person.blend out/person/work/views.json out/compare.jpg
bash run.sh check.py out/person --layers "Tunic>Body,Coat>Body,Boots>Body,Hair>Head" --poses out/person/work/poses.json
bash run.sh turntable.py out/person/Person.blend out/turn.jpg --preset sweep --style colour,holes
```

`out/person` 裡會有 `Person.blend`、`Person_dressed.glb`（含三段動作）、`Person_all_parts.fbx`、`parts/`（每件一個 GLB）、貼圖，以及 `manifest.json`，告訴遊戲每件放哪個欄位、穿上時要關掉什麼。

（PowerShell 不讓你跑指令檔時，改用 `powershell -ExecutionPolicy Bypass -File run.ps1 …`。）

做自己的角色時，把設定圖附上，這樣說就可以：

> 把這張設定圖做成 3D 模型。帽子、外套、包包要能分開拿掉。要用在 Unity，大約五萬面。

## 裡面有什麼

| 程式 | 用途 |
|---|---|
| `compare.py` | 同一個鏡頭的「設定圖／模型／疊圖」 |
| `refcheck.py` | 設定圖自己的各個視圖合不合，重疊率最高可能到多少 |
| `turntable.py` | 繞一圈、從上從下、只拍頭、灰模、**找洞**（背面顯示成洋紅色）、看裡布、逐件拆開 |
| `check.py` | 檔案、權重、貼圖完整；每個姿勢都沒有東西戳出來 |
| `motions.py` | 動作接得起來不跳、沒有一格之內翻面、腳不滑 |
| `wrists.py` | 只轉手掌時手腕被擰得多扁，以及修好它 |
| `flips.py` | 手臂或腿在一格之內翻過去，以及修好它 |
| `lod.py`、`darkfaces.py` | 輕量版；修好進引擎會變黑的面 |
| `gaps.py` | 把輕量版或刪過面的檔跟完整版擺成同一段動作來比，找破洞、頂出來的裡布 |
| `dollkit/` | 建模工具：曲線、曲面、頭髮、布料、眼睛、從袖攏長出來的袖子、上色、骨架、匯出 |

![wrists.py --fix 修之前與修之後](docs/images/wrist_repair.jpg)

![從七個角度檢查下巴，上色與灰模](docs/images/person_chin.jpg)

[`references/`](skills/dollkit/references) 是做法與經驗，寫成「現象、原因、修法」。這些筆記和 `SKILL.md` 正文是繁體中文，程式、註解與訊息是英文。

## 限制

- **很吃時間。** 範例一分鐘就跑完，是因為工作已經做完了。自己的角色要細緻，需要 Claude 做上數小時，也會用掉相對應的用量。
- **一定要有人看圖。** 這套方法就是比對圖片。Claude 要能看圖，你最好也一起看；印出來的數字只告訴你去看哪裡。
- **不會比設定圖更好。** 視圖互相矛盾、描邊太粗、臉太小、沒有側面圖，都會反映在成品上。`refcheck.py` 可以先告訴你。
- 適合卡通、風格化的角色。寫實人體、蓬鬆的毛、很複雜的蕾絲不是它擅長的。
- 兩階的卡通明暗要靠你的引擎，模型帶的是貼圖和描邊。
- 範例的手是連指手套的樣子。同一套工具可以做手指，但沒有附現成的手。
- 頭髮和布的骨鏈，要靠引擎的彈簧骨，或自己把擺動烘進動作。

**測過：** Windows 11 加 Blender 5.2.2，PowerShell 與 Git Bash 都跑過，資料夾名稱有空白和中文也可以；`bpy` 5.3.1 套件也跑過。**未測：** macOS、Linux、較舊的 Blender，以及用 gcc、clang、cl 編譯（測試的電腦用的是 Zig）。GLB 和 FBX 有重新用 Blender 打開確認，沒有放進 Unity、Unreal、Godot 試。歡迎回報。

## 常見問題

**不用 Claude Code 可以用嗎？** 可以，就是一般的 Python 程式。讀兩個範例，寫自己的角色檔。

**做出來的東西可以賣嗎？** 模型是你的。但要確認你有權使用那張設定圖。

**需要顯示卡嗎？** 不用，檢查用的圖是用處理器算的。

**出現「no working C compiler」。** 連上網路再跑一次準備程式，讓它抓 `ziglang`，或自己裝 gcc、clang。

**進引擎整個是黑的，或有黑色碎片。** 跑 `darkfaces.py`。如果是一整片黑，用 `turntable.py --style holes` 看是不是面朝反了。

**Windows 上程式跑到一半就停。** 後面不要接 `Select-Object -First`，那會把程式提早結束。

## 更新紀錄

見 [CHANGELOG.md](CHANGELOG.md)。

## 授權

[MIT](LICENSE)。Blender 和各個 Python 套件是另外下載的，各有自己的授權，列在 [NOTICE.md](NOTICE.md)。
