# NCM 客户端发布仓库

Windows 免安装版（portable）客户端的发布仓库。服务端产物（`install.sh` / `panel_install.sh` / `gost-*` / `docker-compose-*`）不在这里，见 `sylanxp/NCM`。

## 更新契约（客户端 updater 依赖）

客户端 `electron/portable-updater.cjs` 会请求：

```
GET https://api.github.com/repos/sylanxp/ncm-client/releases?per_page=30
```

判定规则：

1. 跳过 `draft` 与没有 tag 的 release；
2. **只认资产名匹配 `-portable.zip` 的 release**（其它资产忽略）；
3. 在这些 release 里取版本号最高者，与本地 `app.getVersion()` 比较；
4. 一个匹配的 release 都没有 → 视为「无更新」，不提示。

## 发版要求

- tag：`v<版本>`，例如 `v0.1.92`；
- 资产名：`NCM-<版本>-portable.zip`，例如 `NCM-0.1.92-portable.zip`；
- 版本号必须高于要升级的客户端版本，否则客户端不会升级（这是正确行为）。