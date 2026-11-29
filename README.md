# tv-m3u

自用 TVBox / IPTV 直播源与点播配置仓库。直播列表按「4K 超高清、央视、卫视、地方频道、影视剧场、少儿动画、纪录、体育、其他」分组整理，已在播放列表头部挂载 EPG 节目单，并为可匹配频道补充台标。

## 订阅地址

### 直播源（M3U 聚合列表，共 183 个频道）

- GitHub Raw（主用）：
  ```
  https://raw.githubusercontent.com/aiwozsu/tv-m3u/main/tvbox_direct_4k.m3u
  ```
- jsDelivr 镜像（Raw 访问不畅时备用）：
  ```
  https://cdn.jsdelivr.net/gh/aiwozsu/tv-m3u@main/tvbox_direct_4k.m3u
  ```

### 点播采集站配置（TVBox JSON）

```
https://raw.githubusercontent.com/aiwozsu/tv-m3u/main/000tvbox.json
```

## 目录结构

| 文件 | 说明 |
| --- | --- |
| `tvbox_direct_4k.m3u` | 直播源聚合列表，含分组、EPG 挂载与台标配置 |
| `000tvbox.json` | TVBox 点播采集站、解析与标识过滤配置 |
| `README.md` | 项目说明文档 |

## 频道分类统计

| 分组 | 数量 |
| --- | ---: |
| 4K 超高清 | 6 |
| 央视 | 23 |
| 卫视 | 22 |
| 地方频道 | 108 |
| 影视剧场 | 5 |
| 少儿动画 | 3 |
| 纪录 | 4 |
| 体育 | 2 |
| 其他频道 | 10 |
| **合计** | **183** |

## 使用方法

### TVBox

1. 打开 TVBox，进入「我的 → 设置 → 配置地址」（或「添加订阅」）。
2. 粘贴上方**直播源 M3U 订阅链接**，确认后即可加载频道列表。
3. 点播采集站：在配置中导入 `000tvbox.json`，或把该 JSON 地址填入自定义配置入口。

### 其他播放器

支持 M3U 订阅的播放器（如 APTV、TiviMate、IPTVnator、PotPlayer、VLC 等），直接添加直播源 M3U 链接即可；EPG 节目单一般会随列表自动挂载，也可在播放器内手动指定 EPG 地址。

## EPG 节目单

直播列表头部已通过 `x-tvg-url` 自动挂载国内节目单：

- 主用：`https://epg.pw/xmltv/epg_CN.xml.gz`
- 备用：`http://epg.51zmt.top:8000/e.xml.gz`

## 台标说明

列表中可匹配的频道已自动填充 `tvg-logo` 台标，图标来源于开源图标库 [fanmingming/live](https://github.com/fanmingming/live)（`https://live.fanmingming.cn/tv/`）；暂未匹配到图标的地方频道与付费特色频道不强制填充，以免出现裂图。

## 免责声明

- 本仓库收录的直播源、采集站均来自公开互联网，**仅供个人学习、测试与研究使用，严禁用于任何商业用途**。
- 节目源可能随时失效、变更或被下架，本仓库不保证所有频道长期可播放；如遇卡顿或无法播放，属源站问题，请自行更换线路。
- 请尊重版权，观看内容请通过运营商官方 IPTV、正规流媒体平台等合法渠道。
- 下载、传播或使用本仓库内容所产生的责任，由使用者自行承担，与本仓库维护者无关。
