# emby-direct

Emby 直连分流规则，供 Quantumult X 的 `[filter_remote]` 引用。

## 引用方法

在 Quantumult X 配置的 `[filter_remote]` 里加一行：

```
https://raw.githubusercontent.com/fos-max/emby-direct/main/Emby.list, tag=emby-直连, force-policy=direct, update-interval=3600, opt-parser=true, enabled=true
```

## 加规则

编辑 `Emby.list`，一行一条：

- 域名：`host-suffix, emby.example.com, direct`
- IP：`ip-cidr, 192.168.1.100/32, direct`
