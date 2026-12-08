---
title: "一加13T ColorOS 17 拿 Root + 过春秋（压到2项）实录，两个大坑别踩"
published: 2026-12-07
tags: [一加13T, ColorOS17, 搞机, Root, KernelSU]
category: android
draft: false
---

# 一加13T ColorOS 17 拿 Root + 过春秋（压到2项）实录，两个大坑别踩

升到 17.0.1.201 之后折腾了一圈，先说结论省流：
✅ **Root 能拿**：走 SukiSU Nova 的 LKM 模式，不用编译内核，不动 boot.img。
✅ **Fastboot 能救**：C17 封了通道，刷回 C16 的 `abl` 直接放行（ARB 仍是 1，没被顶）。
✅ **春秋 4.6.5**：从 6 项压到 **2 项**（其中 1 项是我自己没关的 USB 调试，算上就是 1 项）。
⚠️ **注意**：紫罗兰工具箱的“一键隐藏”默认配置有两处硬伤，直接套用会翻车。

设备信息放前面：
📱 机型：OnePlus 13T（PKX110 / OP60F5L1）
⚙️ 系统：ColorOS 17.0.1.201（Android 17 / 2026-11 补丁）
🐧 内核：`6.6.118-android15-8-gb1422e39c313-abogki552867473-4k`（KMI `android15-6.6`）

---

### 一、刷 C16 abl 救回 Fastboot

升上 17 后，`adb reboot bootloader` 进去直接失联，`fastboot devices` 空的，深度测试也弹“设备异常”。

不过用户态的 **fastbootd** 还能进（用紫罗兰工具箱拉就行）。fastbootd 不能 `fetch` 读分区，但能写分区。动手前先从 C17 官方全量包把原厂 `init_boot` 和 `boot` 提出来留底（救砖保命用）：

> `payload-dumper-go.exe -p init_boot -o out payload.bin`
> `payload-dumper-go.exe -p boot -o out_boot payload.bin`

既然 ARB 还是 1，直接用 C16 的 `abl` 覆盖回去：

> `fastboot flash abl_a abl_c16.img`
> `fastboot flash abl_b abl_c16.img`

刷完进 bootloader，`fastboot devices` 就恢复正常了。

---

### 二、LKM 方案拿 Root（SukiSU Nova）

只改 `init_boot` 的 ramdisk，相对干净：
1. 原厂 `init_boot.img` 丢进手机，用 SukiSU Nova 管理器（35000-6）修补。
2. 拖回电脑，先看当前槽位再刷（刷错槽不会砖，但没 root）：

> `fastboot getvar current-slot`
> `fastboot flash init_boot_a kernelsu_patched_xxx.img`（我是 a 槽，按实际输出填）

开机后确认一下 `ksuinit` 正常加载（Rust 写的 init 会动态改写 `vermagic`，所以预编译 `.ko` 后缀对不上也能直接用，不用自己编内核）：

> `adb shell su -c "cat /proc/modules | grep kernelsu"`
> `adb shell su -c "/data/adb/ksud feature list"`

确保 `su_compat`、`kernel_umount`、`selinux_hide`、`mount_hide`、`avc_spoof` 这几个全都是 `ENABLED`。

---

### 三、紫罗兰工具箱隐藏 + 两个必踩的坑

用的紫罗兰工具箱 v3.7.0 + 配套的 `隐藏环境资源包V7.0.7z`（65MB）。一键隐藏会自动按顺序装好 Zygisk Next、HMA-OSS、Oh My Keymint、Yurikey、LSPosed 和 Violet 共 6 个模块。

❗ **警告**：资源包里的 `susfs.zip` **千万别刷**！LKM 模式下内核根本没集成 SuSFS（管理器里显示“不支援”），强刷轻则无效，重则直接卡死不开机。

装完重启直接跑春秋会爆一堆红，问题出在下面两处：

**坑 1：HMA 模板绑错 + 包名没更新**
装完看 HMA 首页写着“已执行 0 次拦截”，压根没干活。扒出 `/data/adb/modules/Violet/config/config.json` 一看：
1. 配置里明明建了 `"春秋"` 模板，但春秋的 `scope` 里绑的却是 `"白名单"`；
2. 模板里写的包名还是老版 KernelSU 的 `me.weishu.kernelsu`，而 SukiSU Nova 是 `com.sukisu.nova`，等于把管理器本体漏在外面了。

**改法**：先备份 `config.json`（`cp config.json config.json.bak`），把春秋 `scope` 下的 `applyTemplates` 改成 `["春秋"]`、`useWhitelist` 改成 `false`，再把 `com.sukisu.nova` 加进 `"春秋"` 模板的 `appList`，改完重启。

**坑 2：Yurikey 没自动拉取，挂着 AOSP 测试根**
春秋同时报 `AOSP 密钥` 和 `TEE伪造(2-c)`，其实是同一回事——Yurikey 默认关了自动拉取（`state=idle`），导致 `/data/misc/keystore/omk/keybox.xml` 用的还是自带的 AOSP 测试根（5573 字节）。

进终端手动跑一次拉取脚本：

> `su -c 'sh /data/adb/modules/Yurikey/Yuri/yuri_keybox.sh'`

看到 `Done (written: omk)` 就行了（注意它写的是 `/data/misc/keystore/omk/keybox.xml` 这份运行时文件，模块目录里的模板大小不会变）。改完立刻变 `Bootloader locked — Verified` + `L1`。

---

### 四、实测结果 & 边界说明

- **春秋 4.6.5**：从刚装完的 6 项异常，压到 **2 项**（`USB调试` + `隐藏应用列表生效(2)`）。关掉 USB 调试就是 1 项。
- **Luna 1.4.3.6**：可信环境 **8/8 全绿**。
- **Momo**：Android 17 上一开就闪退（`libmahoshojo.so` 崩了），不用参考了。

**说下极限在哪**：
1. BL 绿标只是 props 伪装（`ro.boot.verifiedbootstate=green`），`/proc/cmdline` 里的 `orange` 硬件传参 LKM 模式改不了，真要改得上 KPM 或自编译内核。
2. 开 HMA 藏包名就会报“隐藏应用列表生效”，不开就报“风险应用”，纯模块方案到 **2 项**基本就到底了，日常银行、支付和游戏完全够用。

回滚备份留好原厂 `init_boot` 和 C17 `abl` 就行，刷机有风险，动手前看清槽位。
