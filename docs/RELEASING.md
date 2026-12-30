# 发布流程（如何新增一个可下载资源）

本仓库只保存**索引与说明**，实际二进制文件（APK、固件、电路图 PDF/图片、压缩包）通过 **GitHub Release 资产** 托管。

原因：GitHub 仓库单文件上限 100 MB，APK 约 101 MB，且二进制入 git 会让仓库迅速膨胀。

## 1. 建立 / 更新 Release

仓库 → **Releases** → **Draft a new release**

| 字段 | 值 |
|---|---|
| Tag | `apk`（固定不动，链接永久有效） |
| Title | `SolidMove Chess APK` |
| 说明 | 见下方文案 |

上传资产：`SolidMoveChess-2.0.4-24.apk`（若已存在同名资产，勾选 **Replace existing asset** 覆盖即可，链接不变）。

## 2. 固定下载链接

```
https://github.com/liyue1974git/solid_move_chess_downloads/releases/download/apk/SolidMoveChess-2.0.4-24.apk
```

因为 tag 固定为 `apk`，**每次发新版只需替换同名资产，链接永不失效**。

## 3. 更新索引与校验值

在仓库根目录的 `README.md`「📦 下载索引」表格中更新版本号与大小，并在「🧾 校验值」写入 SHA-256：

```zsh
shasum -a 256 apk/SolidMoveChess-2.0.4-24.apk
```

## 4. 其他资源（电路图 / 固件）

同样按 Release 资产托管，可用独立 tag 区分，例如：

- 电路图：`releases/download/schematics/solidmove-eboard-schematics-v1.pdf`
- 固件：`releases/download/firmware/eboard-firmware-v1.2.hex`

建议文件命名统一：`{类别}-{名称}-v{版本}.{扩展名}`。

## 5. 同步到下载页

官网下载页 `solid_move_eboard_app/website/apk-download/index.html` 的 APK 按钮可指向 GitHub Release 链接（海外访问更快、免服务器带宽），或保留阿里云直链（国内更快）。可同时提供两个入口。
