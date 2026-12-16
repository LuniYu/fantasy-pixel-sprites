# 像素小人生成示例

[← 回到生成指南](./README.md)　·　[通用提示词](./prompt.txt)　·　[制作规格](./guide.md)

这 15 个角色展示了同一套像素画法在不同体型上的效果。想试自己的设定，可以先看一行里的 **绘图提示词 → 生成原图 → 角色 PNG**，对照哪些细节在 64×64 下还能看清。

![浮空旅团 15 个像素角色总览。第一排从赤尾邮差到紫晶翼猫，第二排从云鲸领航员到樱瓣花精，第三排从暗夜精灵女巫到哥布林。](./roster.png)

## 从生成原图到游戏尺寸

[赤尾邮差](./sprites/01-fox-courier.png) 的三种文件用途如下。游戏中用最左边的 PNG，放大检查像素边缘时用中间的预览图。

| [64×64 成品](./sprites/01-fox-courier.png) | [512×512 预览](./previews/01-fox-courier.png) | [1254×1254 生成原图](./sources/01-fox-courier.png) |
| :---: | :---: | :---: |
| <img src="./sprites/01-fox-courier.png" width="64" alt="赤尾邮差原尺寸"> | <img src="./previews/01-fox-courier.png" width="256" alt="赤尾邮差像素放大图"> | <img src="./sources/01-fox-courier.png" width="256" alt="赤尾邮差生成原图"> |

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

示例使用 AI 辅助绘制。同一提示词在不同模型或随机种子下会有变化。复用暗夜精灵女巫的提示词时，可以删去针对初始截图的改绘说明，改附女巫的预览图。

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
