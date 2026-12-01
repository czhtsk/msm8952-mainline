# msm8952-mainline

EBEN 80001 白牌平板（MSM8952/骁龙617, Android 6.0.1, bootloader 已解锁）原生 Linux 移植的云编译流水线。

## 做什么

用 GitHub Actions 在云端完成：

1. `b4 am` 从 lore.kernel.org 拉取 MSM8952 主线内核补丁系列 v8
   （Message-Id: `20261105-msm8952-initial-support-v8-0-311ae8e8f14b@mainlining.org`，11 个补丁）
2. clone torvalds/linux（depth 1）并 `git am -3` 应用补丁
3. `make ARCH=arm64 defconfig` + `Image.gz dtbs`
4. 上传 artifact `msm8952-boot`（Image.gz + msm8952*.dtb，含 msm8952-generalmobile-shamrock.dtb）

## 安全红线（刷机测试）

- **只做 `fastboot boot`**（临时引导，断电即恢复原系统，已实测 100% 可恢复）
- 绝不 `fastboot flash boot / modem / efs / aboot`（原厂 boot.img 无法备份，刷 boot = 变砖）
- 刷 userdata 分区前必须完整备份（fastboot backup 可恢复）

## 硬件情报（来自设备 dmesg / I2C sysfs 提取）

| 部件 | 型号 | 总线 |
|---|---|---|
| 面板 | nt35523 1536x2048@54fps 双 DSI | mdss_dsi |
| 触摸 | Synaptics DSX | I2C4 @ 0x20 |
| 电磁笔 | Wacom W9002 EMR | I2C6 @ 0x09 |
| 快充/PMIC | SMB1351 + smbcharger | — |
| 音频 | WSA881x x4 | soundwire? |
| LED | ktd202x | I2C |
| WiFi | Qualcomm WCN | — |
