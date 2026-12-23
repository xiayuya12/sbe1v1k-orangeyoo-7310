# sbe1v1k-orangeyoo-7310

独立实验仓库：基于 `orangeyoo` 的 `SBE1V1K` 底座做 `base-6.6` 对照与 `Linux 7.3.10` 试探（仅产出 RAM-boot 测试包，不碰 eMMC 现网 `6.18.70`）。

## 基线信息
- 上游底座：`https://github.com/orangeyoo/SBE1V1K-RTQ7300T-IPQ9574-OpenWrt-iStoreOS-WiFi7`
- 底座实际生态：高通 QSDK 14 / OpenWrt 24.10 / Linux 6.6 + `qca-nss-ppe`（非原生 `Linux 7.3.10` 主线开源 `qcom-ppe`）
- 目标设备：`qualcommbe/ipq95xx` / `askey_sbe1v1k`
- 试探目标：先跑通 `base-6.6` 对照与目录核对，再以 `probe-7.3.10` 剥离 NSS/iStoreOS 强依赖试探内核迁移

## 阶段划分
- **Stage 1（对照与内核试探）**：先验证 `orangeyoo` 底座结构，再用 `probe-7.3.10` 替换内核源码并保留 `.rej` / `build-tail-200.log`
- **Stage 2（单变量开源加速）**：内核能起或拿到明确日志后，再单独合入开源 `qcom-ppe`

## 测试边界
- 仅在 `http://192.168.255.1` 上传 `initramfs-fit-uImage.itb` 并点 `Boot from RAM`
- 不碰 `System firmware`、`Chainloader`、`eMMC layout`
- 测试前确认 `Get-NetRoute -DestinationPrefix "0.0.0.0/0"` 仅剩 `WLAN 6`（`192.168.19.1`），监听精确绑定 `192.168.255.2:6666`
