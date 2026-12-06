# tvbox-config

fei 的 TVBoxOSC 配置，永久地址，定期更新。

## 配置地址（放进 TVBox APP）

```
https://raw.githubusercontent.com/Xboy1101/tvbox-config/main/tvbox-osc-config-fei.json
```

国内访问快的话也可以用 jsDelivr 镜像（内容一样）：

```
https://cdn.jsdelivr.net/gh/Xboy1101/tvbox-config@main/tvbox-osc-config-fei.json
```

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `tvbox-osc-config-fei.json` | 主配置：56 个点播站 + 直播源，直播地址指向下面两个 txt |
| `cctv-stable.txt` | 央视多源：CCTV-1～17 + CCTV-5+，18 个台，每台 2–3 条不同主机的地址 |
| `weishi-stable.txt` | 卫视多源：25 个主流卫视，每台 2–3 条不同主机的地址 |
| `yangshipin.py` | 央视频 spider（央视频 tab 的备用，投屏线路） |

## 更新

直播源定期复测更新，坏的删掉、好的补上，配置地址不变，APP 里不用动。
