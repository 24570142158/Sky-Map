# Sky-Map

这里提供适用于 framework 的三维地图和导航目标点。地图包和目标点分开下载。只更新目标点时，可保留与 `cloud_sha256` 匹配的本地点云。

| 地图 | 地图包 | 目标点 | 校验 |
| --- | --- | --- | --- |
| 遇境 `yu_jing` | [v1.0.0 · 146.7 MiB](https://github.com/24570142158/Sky-Map/releases/download/yu_jing-v1.0.0/yu_jing-v1.0.0.zip) | [下载 JSON · 6 个小红蜡烛](https://raw.githubusercontent.com/24570142158/Sky-Map/main/map_targets/yu_jing.json) | [SHA256SUMS.txt](https://github.com/24570142158/Sky-Map/releases/download/yu_jing-v1.0.0/SHA256SUMS.txt) |

## 安装遇境地图

1. 备份已有地图和自行标注的目标点。下载表中的地图包和 JSON。GitHub 自动生成的 Source code 压缩包不含地图。
2. 在 PowerShell 中运行 `Get-FileHash .\yu_jing-v1.0.0.zip -Algorithm SHA256`，与校验文件中的值比对。
3. 将 ZIP 解压到 framework 根目录，确认点云路径为 `map/yu_jing/fused.ply`。将 JSON 保存为 `map_targets/yu_jing.json`。
4. 首次使用时运行 `start_observe.bat`，选择 `yu_jing`。当程序询问原始图片目录时，选择 `map/yu_jing/images`，等待 HLoc 在本地生成缓存。
5. 退出观察模式，运行 `start_navigation.bat`。当前导航入口读取目标列表中的第一项。

## 资源格式

[地图索引](manifest.json) 记录每张地图及其目标点的独立版本。`map.size` 以字节计。`map.sha256`、`cloud_sha256`、`targets.sha256` 分别对应 ZIP、解压后的 `fused.ply` 和目标点 JSON 原始文件。要获取与某次发布配套的目标点，请从对应的 [Release](https://github.com/24570142158/Sky-Map/releases) 打开目标点链接。

地图包仅收录 `map/<地图名>/` 下的 `fused.ply`、`images/` 中的参考图和 `sparse/0/` 中的 COLMAP 模型。所有版本均排除 `.hloc-cache/` 和 `compare.jpg`。

`map_targets/<地图名>.json` 中的 `cloud` 相对于 framework 根目录。`cloud_sha256` 必须与点云一致。每个目标包含唯一正整数 `id`、类别名 `name` 和点云坐标系下的三维坐标 `position`。可选字段 `condition` 取 `zoom` 或 `none`，省略时按 `none` 处理。
