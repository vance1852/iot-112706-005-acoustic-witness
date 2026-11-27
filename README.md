# 桥面振动录波联调

接入环形采样盒、时标与原片读回。原片使用无声的合成加速度采样。 站点、班次和观测均为合成资料，设备端只在本机回环地址监听。

## 本地运行

使用 Python 3.11 和标准库。运行资料检查、启动设备接口并核对接口行为的命令如下。

```text
python device_peer.py inspect
python device_peer.py serve
python -m unittest -v
```

换一套演练时，给 inspect 或 serve 指定 --case，目录里放 station.json 和 wire.ndjson。端口默认 8076，可通过 --port 指定。

## 站点资料

nodes 的 reference_range 定义设备在本轮采样 tick 对应参考毫秒的偏差可能范围。heard_from 定义盒可观察的物理桥段。review_rules 给出调度优先、前后最少片长与独立座数要求。节点独立性按 mount 认定；两个同安装座的通道只算一个。

at 为毫秒，tick 与各盒采样索引独立。区间字段都为半开。片段容量及长度按样本数计。

## 设备接口

- GET /station 返回当前站点资料。
- POST /advance 接收含 through 的 JSON 对象，公布截至该游标的观测。开始时未公布任何观测。
- GET /events 使用 after 和 limit 按到达顺序读取已经公布的观测，返回 events 与 next。after 为已读的最后游标，默认 0。limit 默认为 100，最大 500。at 表示到达时刻，fields 内单独给设备观察时刻，可以比先前收到的观测早。
- POST /commands 接收包含 target、operation、ref 的 JSON，可带 params。202 表示设备侧收件，返回收件序号和 ref。
- GET /commands 返回本次模拟会话收到的请求，可在设备台交叉核对。事先采集的观测须由 /advance 公布。

freeze、fetch 与 release 面向采样盒，params 带 boot 和 range。请求仅在设备后续报告时才有冻结或释出凭据。

## 观测字段

- `trigger`  node、boot、tick、class、places、frame，为来自设备的触发候选。
- `ring`  node、boot、resident、held。resident 为仍可从活动环读取的区间，held 列出当前保全范围。
- `receipt`  node、ref、stage、boot、range；stage 可为 received、held 或 released。
- `clip`  node、boot、range、values。每个样本为一个有符号整数，长度须等于 range 的跨度。
- `review`  ref、place、state；state 为 opened、cancelled 或 accepted。
