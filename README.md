# CQCU-IPTV

重庆联通 IPTV 直播频道列表，附带全套频道台标。

> [!WARNING]
> 本频道列表**无法在非重庆联通网络环境下使用**。播放地址为重庆联通 IPTV 专网地址，仅在重庆联通 IPTV 业务网络内可访问；移动、电信、其他地区联通、境外网络及普通公网均无法播放，请勿在公网环境尝试。

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `iptv.m3u` | M3U 播放列表，收录 **130** 个频道，按分组排序，全部为 `rtsp` 源 |
| `logo/` | 频道台标，共 **130** 张 PNG（Git LFS 存储），与播放列表中的 `tvg-logo` 一一对应 |
| `logo/README.md` | 台标目录的详细说明：分类统计、完整清单、图片规格与引用方式 |

## 频道分组

| 分组 | 数量 | 频道示例 |
| --- | ---: | --- |
| 4K | 17 | CCTV16 奥林匹克 4K、CCTV 4K 超高清、华数TV 4K、重庆卫视 4K |
| 央视及数字频道 | 32 | CCTV1 综合 ~ CCTV17 农业农村、CGTN、CCTV 风云剧场、CCTV 世界地理 |
| 卫视 | 37 | 北京卫视、东方卫视、湖南卫视、浙江卫视、重庆卫视、金鹰卡通 |
| 影视轮播 | 19 | IPTV 光影、IPTV 爱电影、IPTV 热播剧场、IPTV 经典电影 |
| 重庆本地 | 10 | 重庆新闻、重庆影视剧、重庆文体娱乐、重庆社会与法、重庆红岩文化 |
| 专业频道 | 10 | 求索纪录、动漫秀场、CITY 都市剧场、游戏风云、快乐垂钓 |
| 教育 | 5 | CETV1、CETV4、CETV 早期教育、中学生、金色学堂 |
| **合计** | **130** | — |

## 播放列表格式

文件为 UTF-8 编码、CRLF 换行的标准 M3U 扩展格式，首行声明了 EPG 地址：

```m3u
#EXTM3U x-tvg-url="https://baoer.org.cn/e.xml.gz" url-tvg="https://baoer.org.cn/e.xml.gz"
#EXTINF:-1 tvg-id="16" tvg-name="CCTV16 奥林匹克 4K" tvg-logo="https://media.githubusercontent.com/media/9988X/CQCU-IPTV/main/logo/CCTV16%20%E5%A5%A5%E6%9E%97%E5%8C%B9%E5%85%8B%204K.png" group-title="4K",CCTV16 奥林匹克 4K
rtsp://123.147.112.17:8089/04000001/01000000004000000000000000000448?AuthInfo=xxx&userid=
```

- `tvg-id`：频道编号，与 EPG 节目单对应。
- `tvg-logo`：台标地址，指向本仓库 `logo/` 目录下的同名图片。
- `group-title`：分组名称，与上表一致。
- 播放地址：统一为 `rtsp://123.147.112.17:8089/...` 形式，其中的 `AuthInfo` 与 `userid` 已脱敏为 `xxx` / 空值，需替换为有效鉴权信息后才能播放。

## 使用方法

1. 确认播放设备处于重庆联通 IPTV 网络内，并已开通 IPTV 业务。
2. 在支持 `rtsp` 的播放器（如 PotPlayer、VLC、Kodi、TiviMate、DIYP 等）中导入 `iptv.m3u`，或直接填写列表地址。
3. 需要节目单时，将 EPG 地址设置为 `https://baoer.org.cn/e.xml.gz`。
4. 播放器需具备 RTSP 传输能力；部分仅支持 HTTP-FLV / HLS 的播放器无法播放本列表。

## 台标

台标按频道名命名，扩展名为 `.png`，可直接用于 M3U 的 `tvg-logo` 字段：

```m3u
#EXTINF:-1 tvg-logo="https://media.githubusercontent.com/media/9988X/CQCU-IPTV/main/logo/CCTV1%20%E7%BB%BC%E5%90%88.png",CCTV1 综合
rtsp://example.com/live/cctv1
```

引用时需对文件名中的中文、空格、`+` 进行 URL 编码（空格 → `%20`，`+` → `%2B`）。图片通过 Git LFS 存储，请使用 `media.githubusercontent.com/media/...` 地址；`raw.githubusercontent.com` 会返回 LFS 指针文本而非图片。详见 `logo/README.md`。

## 获取仓库

```bash
git lfs install
git clone https://github.com/9988X/CQCU-IPTV.git
git lfs pull
```

若跳过 LFS，`logo/` 下的图片将只是指针文件，无法显示。

## 说明

- 本项目仅整理频道清单与台标，不提供任何账号、鉴权或破解手段。
- 播放地址、频道可用性及鉴权参数由运营商控制，可能随时变更或失效。
- 请仅在合法授权的网络与设备环境中使用，遵守当地法律法规及运营商服务条款。
