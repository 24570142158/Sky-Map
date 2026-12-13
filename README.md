# Sky-Map

[map/](map/) 存放三维地图原文件，[map_targets/](map_targets/) 存放导航目标点。可以从仓库复制所需文件，也可以按地图下载压缩包。

| 地图原文件 | 发布页 | 地图包 | 目标点 | 校验 |
| --- | --- | --- | --- | --- |
| [遇境](map/yu_jing/) | [yu_jing](https://github.com/24570142158/Sky-Map/releases/tag/yu_jing) | [v1.0.0 · 146.7 MiB](https://github.com/24570142158/Sky-Map/releases/download/yu_jing/yu_jing-v1.0.0.zip) | [下载 JSON · 6 个小红蜡烛](https://raw.githubusercontent.com/24570142158/Sky-Map/yu_jing/map_targets/yu_jing.json) | [SHA256SUMS.txt](https://github.com/24570142158/Sky-Map/releases/download/yu_jing/SHA256SUMS.txt) |

## 安装遇境地图

备份已有地图和自行标注的目标点，选择一种方式安装。

- **从仓库复制**。将 `map/yu_jing/` 和 `map_targets/yu_jing.json` 复制到 framework 根目录下的对应位置，保留目录结构。
- **从发布页下载**。下载表中的地图包和 JSON。在 PowerShell 中运行 `Get-FileHash .\yu_jing-v1.0.0.zip -Algorithm SHA256`，与校验文件中的值比对。将 ZIP 解压到 framework 根目录，将 JSON 保存为 `map_targets/yu_jing.json`。

确认点云路径为 `map/yu_jing/fused.ply`。首次使用时运行 `start_observe.bat`，选择 `yu_jing`。当程序询问原始图片目录时，选择 `map/yu_jing/images`，等待 HLoc 在本地生成缓存。退出观察模式，运行 `start_navigation.bat`。当前导航入口读取目标列表中的第一项。

## 发布和更新

每张地图只维护一个 Release，以地图目录名作为固定标签，例如 `yu_jing`。更新时将该标签指向配套的仓库提交，编辑原发布的标题、版本说明和附件。版本号写在发布标题、地图包文件名及 [地图索引](manifest.json) 中。需要复现旧版时，可按 Git 提交记录查找对应文件。

地图和目标点分别记录版本。只更新目标点时，可保留与 `cloud_sha256` 匹配的本地点云。`map.size` 以字节计。`map.sha256`、`cloud_sha256`、`targets.sha256` 分别对应 ZIP、解压后的 `fused.ply` 和目标点 JSON 原始文件。

## 资源格式

每张地图的仓库目录和发布包均收录 `map/<地图名>/` 下的 `fused.ply`、`images/` 中的参考图和 `sparse/0/` 中的 COLMAP 模型。所有地图均排除 `.hloc-cache/` 和 `compare.jpg`。

`map_targets/<地图名>.json` 中的 `cloud` 相对于 framework 根目录。`cloud_sha256` 必须与点云一致。每个目标包含唯一正整数 `id`、类别名 `name` 和点云坐标系下的三维坐标 `position`。可选字段 `condition` 取 `zoom` 或 `none`，省略时按 `none` 处理。
