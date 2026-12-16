# 浮空旅团 · Fantasy Pixel Sprites

15 个朝右悬浮待机的奇幻 RPG 角色。每个角色都有 **64×64 透明 PNG**、8 倍预览、生成原图和绘图提示词。想给旅团增加新成员，可以用随包提供的离线提示词生成器。

**[下载整套 ZIP](https://github.com/LuniYu/fantasy-pixel-sprites/archive/refs/heads/main.zip)**　·　[浏览单张 PNG](./sprites/)　·　[查看制作规格](./guide.md)　·　[复制通用母提示词](./prompt.txt)

![浮空旅团 15 个像素角色总览。第一排从赤尾邮差到紫晶翼猫，第二排从云鲸领航员到樱瓣花精，第三排从暗夜精灵女巫到哥布林。](./roster.png)

## 快速上手

### 直接取用一张角色图

在 [角色索引](#角色索引) 里点角色名，再点 GitHub 图片页右上角的下载按钮。也可以用 **Code → Download ZIP** 下载仓库，解压后在 `sprites/` 找到对应编号。

[赤尾邮差](./sprites/01-fox-courier.png) 的三种文件用途如下。游戏中用最左边的 PNG，放大检查像素边缘时用中间的预览图。

| [64×64 成品](./sprites/01-fox-courier.png) | [512×512 预览](./previews/01-fox-courier.png) | [1254×1254 生成原图](./sources/01-fox-courier.png) |
| :---: | :---: | :---: |
| <img src="./sprites/01-fox-courier.png" width="64" alt="赤尾邮差原尺寸"> | <img src="./previews/01-fox-courier.png" width="256" alt="赤尾邮差像素放大图"> | <img src="./sources/01-fox-courier.png" width="256" alt="赤尾邮差生成原图"> |

### 用生成器设计新角色

1. 解压下载的 ZIP，在浏览器中打开 `index.html`。页面可以离线运行，无需安装依赖。GitHub 上直接点 HTML 文件会显示源码。
2. 点击一个角色缩略图填入设定，或自己写一句话。选好「身体结构」和「画布规格」。想和本套素材搭配，可以选「标准 · 64×64」。
3. 点「复制完整提示词」，粘贴到支持图像生成的绘图工具。**制作规格已写进完整提示词，只需粘贴一次。** 支持独立负面提示词输入框的工具还可以使用「负面提示词」。
4. 想沿用画风时，勾选参考图说明，并在绘图工具中附上一张 `previews/` 里的图。生成器只在本地组合文字，绘图和附图在绘图工具中完成。

例如，点选「蓝焰灯灵」，把角色设定换成下面这段，保留「元素与无定形」和 64×64 画布。

```text
守夜的萤火灯灵。苔绿色短斗篷，兜帽中只有两点暖黄眼睛。
右侧提着一盏圆形小灯，灯与衣袖之间留出透明空隙。
下半身收成向左弯的幽灵尾巴，没有双脚。朝右悬浮待机。
```

也可以直接复制 [母提示词](./prompt.txt)，把第二行的 `【角色设定】` 整行换成上面的文字。想了解长躯、翅膀、骑乘组合等体型的处理方法，可看 [完整制作指南](./guide.md)。

## 导入精灵图集

[atlas.png](./atlas.png) 是透明图集，配套的 [atlas.json](./atlas.json) 记录每个角色的矩形、中文名和文件路径。编号按总览图从左到右、从上到下排列。每格都是独立角色，整张图包含 15 个单帧。

| 参数 | 数值 |
| --- | --- |
| 图集大小 | 320×192 px，RGBA |
| 网格 | 5 列 × 3 行，每格 64×64 px |
| 边距与间隔 | 均为 0 px |
| 坐标原点 | 左上角，x 向右，y 向下 |
| 纹理过滤 | 最近邻（Nearest / Point），建议关闭 Mipmaps |

例如，14 号龙骑士位于第 3 行第 4 列，取图矩形为 `x=192, y=128, w=64, h=64`。在 Canvas 中可以这样放大到 4 倍。将下面的片段保存为与 `atlas.png` 同目录的 HTML 文件，用浏览器打开即可预览。

```html
<canvas width="256" height="256"></canvas>
<script>
  const ctx = document.querySelector('canvas').getContext('2d')
  const atlas = new Image()
  atlas.onload = () => {
    ctx.imageSmoothingEnabled = false
    ctx.drawImage(atlas, 192, 128, 64, 64, 0, 0, 256, 256)
  }
  atlas.src = './atlas.png'
</script>
```

## 角色索引

点角色名查看 64×64 成品。「绘图提示词」保留了当次生成使用的文本。离线生成器中的缩略图会载入适合继续修改的简版设定。

| 编号 | 角色 PNG | 放大预览 | 生成原图 | 绘图提示词 | 当时的参考图 |
| :---: | --- | --- | --- | --- | --- |
| 01 | [赤尾邮差](./sprites/01-fox-courier.png) | [预览](./previews/01-fox-courier.png) | [原图](./sources/01-fox-courier.png) | [TXT](./prompts/01-fox-courier.txt) | [哥布林](./previews/15-goblin.png) |
| 02 | [森铃祭司](./sprites/02-grove-keeper.png) | [预览](./previews/02-grove-keeper.png) | [原图](./sources/02-grove-keeper.png) | [TXT](./prompts/02-grove-keeper.txt) | [天马射手](./previews/12-pegasus-archer.png) |
| 03 | [蓝焰灯灵](./sprites/03-wisp-warden.png) | [预览](./previews/03-wisp-warden.png) | [原图](./sources/03-wisp-warden.png) | [TXT](./prompts/03-wisp-warden.txt) | [暗夜精灵女巫](./previews/11-night-elf-witch.png) |
| 04 | [黄铜守卫](./sprites/04-clockwork-guard.png) | [预览](./previews/04-clockwork-guard.png) | [原图](./sources/04-clockwork-guard.png) | [TXT](./prompts/04-clockwork-guard.txt) | [哥布林](./previews/15-goblin.png) |
| 05 | [紫晶翼猫](./sprites/05-crystal-cat.png) | [预览](./previews/05-crystal-cat.png) | [原图](./sources/05-crystal-cat.png) | [TXT](./prompts/05-crystal-cat.txt) | [哥布林](./previews/15-goblin.png) |
| 06 | [云鲸领航员](./sprites/06-cloud-pilot.png) | [预览](./previews/06-cloud-pilot.png) | [原图](./sources/06-cloud-pilot.png) | [TXT](./prompts/06-cloud-pilot.txt) | [龙骑士](./previews/14-dragon-knight.png) |
| 07 | [赤伞菇童](./sprites/07-mushroom-scout.png) | [预览](./previews/07-mushroom-scout.png) | [原图](./sources/07-mushroom-scout.png) | [TXT](./prompts/07-mushroom-scout.txt) | [哥布林](./previews/15-goblin.png) |
| 08 | [潮汐歌姬](./sprites/08-tide-singer.png) | [预览](./previews/08-tide-singer.png) | [原图](./sources/08-tide-singer.png) | [TXT](./prompts/08-tide-singer.txt) | [暗夜精灵女巫](./previews/11-night-elf-witch.png) |
| 09 | [霜羽狮鹫](./sprites/09-frost-griffin.png) | [预览](./previews/09-frost-griffin.png) | [原图](./sources/09-frost-griffin.png) | [TXT](./prompts/09-frost-griffin.txt) | [龙骑士](./previews/14-dragon-knight.png) |
| 10 | [樱瓣花精](./sprites/10-blossom-fairy.png) | [预览](./previews/10-blossom-fairy.png) | [原图](./sources/10-blossom-fairy.png) | [TXT](./prompts/10-blossom-fairy.txt) | [天马射手](./previews/12-pegasus-archer.png) |
| 11 | [暗夜精灵女巫](./sprites/11-night-elf-witch.png) | [预览](./previews/11-night-elf-witch.png) | [原图](./sources/11-night-elf-witch.png) | [TXT](./prompts/11-night-elf-witch.txt) | 初始截图，未收录 |
| 12 | [天马射手](./sprites/12-pegasus-archer.png) | [预览](./previews/12-pegasus-archer.png) | [原图](./sources/12-pegasus-archer.png) | [TXT](./prompts/12-pegasus-archer.txt) | [暗夜精灵女巫](./previews/11-night-elf-witch.png) |
| 13 | [野猪骑士](./sprites/13-boar-knight.png) | [预览](./previews/13-boar-knight.png) | [原图](./sources/13-boar-knight.png) | [TXT](./prompts/13-boar-knight.txt) | [天马射手](./previews/12-pegasus-archer.png) |
| 14 | [龙骑士](./sprites/14-dragon-knight.png) | [预览](./previews/14-dragon-knight.png) | [原图](./sources/14-dragon-knight.png) | [TXT](./prompts/14-dragon-knight.txt) | [野猪骑士](./previews/13-boar-knight.png) |
| 15 | [哥布林](./sprites/15-goblin.png) | [预览](./previews/15-goblin.png) | [原图](./sources/15-goblin.png) | [TXT](./prompts/15-goblin.txt) | [天马射手](./previews/12-pegasus-archer.png) |

## 制作与检查

- **画风**　用大色块搭轮廓，每种材质保留两三档明暗。可以从 [32 色参考色板](./rpg-32.gpl) 选色。[初版风格笔记](./style-notes.md) 记录了原始参考图的比例和取色过程。
- **生成**　示例使用 AI 辅助绘制。相同提示词在不同模型或随机种子下会有变化。复用暗夜精灵女巫的提示词时，可以删去针对初始截图的改绘说明，改附女巫的预览图。
- **交付**　生成工具可能输出大图。导出前核对实际宽高和透明通道，检查帽尖、翅膀和尾巴是否完整，再分别用深浅底查看边缘。以整数倍最近邻放大检查，用原尺寸判断角色能否一眼认出。

---

**English** · 15 single-frame fantasy RPG characters, each with a transparent 64×64 PNG, an enlarged preview, a source image and a generation prompt. Download the ZIP and open `index.html` locally to use the Chinese prompt builder. For games, import `sprites/` or slice `atlas.png` into a 5×3 grid of 64×64 cells.
