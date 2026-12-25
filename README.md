# Trip

旅行行程合集，纯静态网页，无需登录。访客只能修改自己的本地完成进度，不能修改公共行程。

## 当前行程

- 2026 LA+死亡谷行程：2026-12-25 至 2026-12-31，V3.8；105条时间安排、41项准备清单。

- 南加州五日自驾：2026-11-26 至 2026-11-30，San Diego / Joshua Tree / Palm Springs，共 56 项。
- 按2026-11-14最新清单调整顺序；Torrey Pines四条旧步道资料留在详情中，标明施工期间不安排。
- 支持日期 tabs、Google Maps 导航、勾选完成、收起已完成事项、本地保存。

## 文件结构

```text
index.html / app.js / styles.css    简洁的行程目录
 data/trips.json                    目录中的旅行列表
trips/san-deigo/
  index.html / app.js / styles.css  本次旅行页面
  data/itinerary.json               本次完整行程数据
.github/workflows/pages.yml         推送 main 后自动发布
```

## 本地使用

在仓库根目录运行 `python3 -m http.server 8765 --bind 127.0.0.1`，访问 http://127.0.0.1:8765 。勿直接双击 HTML，页面需要通过 HTTP 加载 JSON。

## GitHub Pages

截至2026-12-18核对，仓库已为公开，GitHub Pages 已部署，主页为 https://xiaochangcheng.github.io/Trip/ 。以下保留发布配置说明。

启用时进入仓库 Settings → Pages，将 Source 设为 GitHub Actions；再到 Settings → Secrets and variables → Actions → Variables 新建仓库变量 `PAGES_ENABLED`，值为 `true`。然后推送 main，或在 Actions 手动运行 Publish travel itinerary。未设置此变量时发布任务自动跳过，避免尚未配置 Pages 时产生失败。部署成功的网址以 GitHub 返回结果为准，预计主页为 https://xiaochangcheng.github.io/Trip/ 。仓库上传和网站部署是两个独立步骤，只有部署任务成功才代表网站已上线。

配置只发布 index.html、app.js、styles.css、data 和 trips。参考 [GitHub Pages 官方文档](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)。

## 日后修改与添加城市

在有仓库写权限的 ChatGPT/Codex 会话中说明修改要求及仓库 XiaochangCheng/Trip。修改提交到 main 后自动更新；PR 则合并后更新。普通聊天不会自动修改 GitHub。

- 修改已有旅行：编辑对应 `trips/<旅行名称>/data/itinerary.json`。
- 新增城市：复制现有旅行目录为新目录，更新行程 JSON、页面标题和文案；将新目录的 app.js 中 KEY 改为独立键名，避免完成状态与其他旅行冲突。
- 在 `data/trips.json` 添加新旅行的 title、route、dates 和相对 url，首页自动显示。
- 事项 id 必须唯一且稳定，调整时间或文案不要修改 id。新增活动使用新 id。
- time 为页面显示时间；事项按数组顺序连续显示，不区分上午、下午或晚上。start/end为当地午夜起分钟数，end用于“收起上午行程”（不晚于12 PM结束）；不设上午/下午分组标题。
- notes 为备注数组；destination 为地图目的地，不明确时设为 null。

进度按浏览器保存，不跨设备同步，清理站点数据会清除进度。用户指定时间予以保留，其余时段和车程标注为规划估算；营业及道路情况出发前复核。JFK 出发为纽约时间，加州行程为太平洋时间。

旧地址 `trips/southern-california-2026/` 自动跳转到 `trips/san-deigo/`；日期链接和本地完成记录保留。


## 2026-11-14 行程内容更新

固定安排：11/26 Balboa Park 14:00–15:00；11/27 Gaslamp 17:30后；11/28市场08:00–09:00，Hidden Valley → Skull Rock → Keys View；周六住Joshua Tree Town（酒店未定）；周日仅Cholla后去Palm Springs，缆车15:15–18:15预留3小时；11/30 USS Midway只看外观，22:35 SAN起飞。

其他新时间段和车程为规划估算。每个景点详情默认关闭，展开后显示照片、中文介绍、地址、停车导航和官方来源。点击“展开全部”同时取消隐藏上午/已完成并展开当前日期详情。完成状态的旧存储键保持不变，移动到另一天的同一景点保留id。

新增JSON字段：kind（sight/drive/activity）、description、address、duration、parking数组（name/destination/fee）、details数组、sources数组（label/url）、photos数组（src/alt/credit/source/license/licenseUrl/changes）、next（title/time/mode）。photos和来源独立于展示代码，后续可直接编辑。

信息核对截至2026-11-14：Balboa感恩节停车收费豁免、植物馆城市假日闭馆；Torrey Pines自然保护区施工至2027年2月，海滩仍开放；缆车2026感恩节时段及票价/停车费已查官方。市场11/28是否营业及海胆供应尚未确认；NPS道路动态入口已检查，出发前须再查封闭地图，不能保证旅行日道路开放。

照片许可、来源和缩放说明见 `trips/san-deigo/data/photo-credits.json` 及图片下方署名；市场使用官网远程参考图，可能受外站可用性影响。


## 2026-12-24 LA+死亡谷行程 V3.7

原地址 `trips/christmas-california-2026/` 不变，按用户V3.7完整替换：Hollywood → Bakersfield → Death Valley → Pahrump → Death Valley → Los Angeles。29日华纳／天文台／Sun Nong Dan，30日Getty／Downtown，31日海岸／Venice Canals／返程。旧San Diego旅行不变。

本地存储键仍为 `christmas-california-2026-progress-v2`。同一景点移日期保留ID，新活动使用v37前缀；删除项目不参与当前总数，准备进度独立统计。Artist’s Drive与Playa del Rey只放额外备选区，不计入正式时间线进度。UCLA和MOCA仍是时间表内可取消项目。

导航使用明确的城市及州；Pahrump仅为市区占位，具体住宿地址待补。超市及还车点未确认，不虚构地图标记。31日按回Biltmore取行李预留时间，直达机场地图仅用于已有其他行李方案时。

预约以V3.7为准，华纳／Getty／Broad待确认。12/24查阅官方营业资料；NPS道路页仍标12/17更新，仅记历史信息，不能当作出行日路况。照片保留作者、来源、许可；图库为参考风貌而非实时照片。
## 2026-12-24 LA+死亡谷行程 V3.7

原地址 `trips/christmas-california-2026/` 不变，按用户V3.7完整替换：Hollywood → Bakersfield → Death Valley → Pahrump → Death Valley → Los Angeles。29日华纳／天文台／Sun Nong Dan，30日Getty／Downtown，31日海岸／Venice Canals／返程。旧San Diego旅行不变。

本地存储键仍为 `christmas-california-2026-progress-v2`。同一景点移日期保留ID，新活动使用v37前缀；删除项目不参与当前总数，准备进度独立统计。Artist’s Drive与Playa del Rey只放额外备选区，不计入正式时间线进度。UCLA和MOCA仍是时间表内可取消项目。

导航使用明确的城市及州；Pahrump仅为市区占位，具体住宿地址待补。超市及还车点未确认，不虚构地图标记。31日按回Biltmore取行李预留时间，直达机场地图仅用于已有其他行李方案时。

预约以V3.7为准，华纳／Getty／Broad待确认。12/24查阅官方营业资料；NPS道路页仍标12/17更新，仅记历史信息，不能当作出行日路况。照片保留作者、来源、许可；图库为参考风貌而非实时照片。

## 2026-12-25 已购华纳票调整

华纳确认12/29 15:30，15:00到场；天文台日落及Fern Dell移至12/30。部分Downtown移至29日上午；Broad建议29日11:00仍待预约，MOCA只留额外备选。华纳购票任务从清单删除，同一景点ID与本地进度保留。
