# Wallpaper Changer v4.7.4-zh-fixed2 发布说明

> 个人逆向修改备份版本 · 双仓库同步发布
> `bdpq/wallpaper` · `bdpqer/wallpaper-changer-zh-mod`

## 1. 版本信息

| 项目 | 内容 |
|---|---|
| 版本标签 | `v4.7.4-zh-fixed2` |
| 基线版本 | Wallpaper Changer v4.7.4 |
| 交付文件 | `Wallpaper Changer_v4.7.4_zh-fixed2.apk` |
| 文件大小 | 1,909,734 字节 |
| 签名 | 自签名证书 `CN=WallpaperFix`（v1 + v2） |
| 分支 | `main` |

## 2. 本版包含的修改

1. **中文本地化修正**：修复简体中文、繁体中文、英文字符串混用问题（`decode_out/res/values*`）。
2. **相簿数量限制移除**：ALBUMS 页面可通过右下角 `+` 自由新建相簿并添加文件夹。
3. **相簿消失缺陷修复（关键）**：新建相簿并添加图片后，相簿行被删除、图片不显示的问题。

### 2.1 关键缺陷的根因

应用内置反篡改自检：扫描线程 `settings/d.smali` 会读取 `classes.dex` 的未压缩体积，与固化的 `version = 1806176` 比对；不一致即调用 `a(-42)`，**删除所有 `id > 0` 的相簿行及其图片**。重打包后 dex 体积改变，导致该自检恒定失败，每次添加文件夹都会清空自建相簿；而 `ordner`（文件夹）表未被清理，残留孤儿行造成图片串到错误相簿。开机/定时广播 `receiver/WallpaperController.smali` 存在第二处相同触发点。

### 2.2 修复方式

- 在 `settings/d.smali` 与 `receiver/WallpaperController.smali` 中跳过 `-42` 清库调用，保留原有扫描与自动重扫功能。
- 在 `a.smali` 的相簿删除分支补充 `ordner` 表级联清理，杜绝孤儿行与跨相簿串图。
- 真机（NX809J / Android 16）验证：自动重扫后 album 1~5 行全部存活，图片正确关联并显示。

## 3. 安装注意

- 自签名与原开发者签名不同，**需先卸载原版再安装**，卸载会清空应用数据。
- 修改版不会收到官方更新，也不会通过 Play 商店校验。

## 4. 仓库内容

| 目录/文件 | 说明 |
|---|---|
| `decode_out/` | 反编译并修改后的 smali 源码（不含 apktool 构建缓存） |
| `analysis/` | 反编译分析与本地化修复报告 |
| `generate_strings.py` | 字符串生成脚本 |
| `Wallpaper Changer_v4.7.4.apk` | 原始基线 APK |
| `Wallpaper Changer_v4.7.4_zh-fixed2.apk` | 本版修复包 |

签名密钥、个人设备信息、SDK 工具与中间构建产物均已由 `.gitignore` 排除。

## 5. 声明

本项目仅为**个人学习、研究与自用备份**。Wallpaper Changer 的著作权归原作者 de.j4velin 所有。请尊重原开发者权益，支持官方版本；请勿将本修改版用于商业用途或公开传播。
