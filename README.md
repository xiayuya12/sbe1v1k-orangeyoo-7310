# sbe1v1k-orangeyoo-7310

独立实验仓库：只做 SBE1V1K 的 RAM-boot 内核试探，不修改现网 `6.18.70`，也不修改归档分支 `sbe1v1k-openwrt-73`。

## 基线边界

- **orangeyoo donor**：`https://github.com/orangeyoo/SBE1V1K-RTQ7300T-IPQ9574-OpenWrt-iStoreOS-WiFi7`，默认 pin 在 `source-1.0` 的 `30c41ed5ae36984591962d49a5b879396672a3d3`；`base_ref` 可覆盖。此仓库只作为只读的板级/内核基线 donor，不 fork。
- 上游没有 `target/linux/qualcommbe`：orangeyoo 的实际板级目录是 `target/linux/feeds/ipq95xx`（6.6 / QSDK 目标）。`config/stage1-sbe1v1k.config` 选择的是开源 OpenWrt 的 `qualcommbe/ipq95xx/askey_sbe1v1k`，因此 workflow 用官方 `openwrt/openwrt` 固定在 `1052fed557250603b0c22be59e2dd6c77da1565f` 的开源 target 作为构建框架，再从 orangeyoo 提取并保留板级锚点；构建的 `openwrt` 检出完全独立于本仓库。
- `config/stage1-sbe1v1k.config` 保持原样（SHA256 `2d4ba5ce6edcba21b958a0d1f3826a4cdea5646794ad3c810a27de5c83b483ed`）。日常变更仅在 `.github/workflows/build-sbe1v1k.yml`（README 随说明同步）。

## workflow_dispatch 输入

- `kernel_mode`：`probe-7.3.10` 或 `base-6.6`，默认 `probe-7.3.10`。
- `base_ref`：orangeyoo donor 的 commit/tag/branch，留空使用 `source-1.0`。

### 当前两个模式的实际能力

- **probe-7.3.10**：下载并校验 `linux-7.3.10.tar.xz` 到 `openwrt/dl/`；将 `target/linux/qualcommbe/Makefile` 的 `KERNEL_PATCHVER:=6.18` 切到 `7.3`，写入 `LINUX_VERSION-7.3 = .10` 和 `LINUX_KERNEL_HASH-7.3.10`，复制 `config-*`/`patches-*`/`generic backport|pending|hack-*` 的 7.3 槽位后执行 `target/linux/prepare`、工具链/内核编译与 world。Stage 1 配置中最小的 initramfs 路径本身没有 `qca-nss`/`ecm`/`istore` 选择；整形仍会清掉这些标记的包选择，日志会打印实际删除数（真实运行中为 0）。
- **base-6.6**：orangeyoo 6.6 donor 的**只读源码基线审计**。官方 OpenWrt main 没有可用的 6.6 `qualcommbe` 槽位，本 workflow 不会把 main 的 6.18 内核冒名为 `base-6.6` 编译；此模式仅产出 source-audit，不产出固件。真正的 6.6 控制镜像需要另走 orangeyoo QSDK 工具链，不在当前 probe workflow 的边界内。

## 锚点与不改动项

共享 shape 在两种模式都执行：

- 设备映射 `KERNEL_LOADADDR := 0x42000000`、`DEVICE_DTS_DELIMITER := @`；`mkits` 生成 `kernel@1` / `fdt@1` 的 FIT 节点（probe 在 prepare 阶段失败，未宣称已经生成镜像）。
- 在开源 `target/linux/qualcommbe/dts/ipq9570-sbe1v1k.dts` 的 reserved-memory 中保留 orangeyoo 的 `qcn9224_pcie1@50f00000`、`qcn9224_pcie2@54100000`、`qcn9224_pcie3@57300000`（各 `0x3200000`）和 `ramoops@90000000`（`0x140000`）。
- 复用 orangeyoo 的 `ath12k-sbe1v1k-caldata` / `sbe1v1k-caldata-lib.sh`，保留 `find_mmc_part` 与 `/dev/mmcblk0p20` 回退，只读取 ART；QCA8081 2.5G PHY 的 `active-low` LED 极性没有改写。
- **不触碰分区表、eMMC layout、U-Boot / Chainloader / System firmware**。`stage1` 只选 initramfs；workflow 没有写盘或烧写步骤。

## 工件约定

- 每次运行都上传 `sbe1v1k-source-audit-<kernel_mode>-<run_id>`：`anchors.txt`、`qualcommbe-files.txt`、`linux-7.3.10.sha256`、`orig-patches/`（官方原始 6.18 target patches 与 orangeyoo 6.6 patches 原样快照）、`shaped-diff.stat`，另有 `dts-shaping.diff`、`audit-summary.txt`。
- 编译失败：`sbe1v1k-<kernel_mode>-<run_id>-failure-logs`，包含 `build-tail-200.log`、保留原相对路径的 `*.rej` / `*.orig`、以及列明路径和计数的 `summary.txt`。
- 若以后 probe 成功：只上传 `*sbe1v1k*initramfs*.itb` 与 `sha256sums.txt`，不附带 sysupgrade/factory/chainloader 包。当前最新运行在 `target/linux/prepare` 应用 6.18 来源的 generic 7.3 backport 时失败，没有固件产物。

## 最新 probe 回执

- Run：<https://github.com/xiayuya12/sbe1v1k-orangeyoo-7310/actions/runs/51357563311>（workflow revision `fef372aac0a7a096a74b6d241d2ae4cafaffb40b`，结果 failure 于 `target/linux/prepare`）。
- orangeyoo donor / `BASE_COMMIT`：`30c41ed5ae36984591962d49a5b879396672a3d3`。
- Linux 7.3.10：`42d0e97a7573f377b98f372b69a71c4e7551c9694937917134f076d4961030a1  linux-7.3.10.tar.xz`（kernel.org manifest 与下载后 `sha256sum -c` 均通过）。
- `shaped-diff.stat`：`707 files changed, 146510 insertions(+), 2 deletions(-)`（696 份补丁复制到 7.3 槽位 + 11 项板级/配置/映射整形）。
- 首批 `.rej`：`build_dir/target-aarch64_cortex-a53_musl/linux-qualcommbe_ipq95xx/linux-7.3.10/Documentation/devicetree/bindings/nvmem/layouts/u-boot,env.yaml.rej` 与 `.../drivers/nvmem/layouts/u-boot-env.c.rej`，由 `010-v6.19-nvmem-layouts-u-boot-env-add-optional-env-size-property.patch` 在 7.3.10 上回放失败产生。

## 测试边界

**仅用于 `http://192.168.255.1` 的 `Boot from RAM` 验证；不触碰 `System firmware`、`Chainloader` 或 `eMMC layout`。** 本仓库只做构建与日志审计，没有自动刷写、写盘或设备操作步骤。测试前另行确认默认路由仅剩 `WLAN 6`（`192.168.19.1`），监听精确绑定 `192.168.255.2:6666`；这些是主机侧注意事项，不属于本 workflow 的输出。
