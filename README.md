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

- 每次运行都上传 `sbe1v1k-source-audit-<kernel_mode>-<run_id>`：`anchors.txt`、`qualcommbe-files.txt`、`linux-7.3.10.sha256`、`orig-patches/`（官方原始 6.18 target patches 与 orangeyoo 6.6 patches 原样快照）、`shaped-diff.stat`，另有 `dts-shaping.diff`、`audit-summary.txt`，probe 还记录从 `probe-010-handling.txt` 到 `probe-438-01-handling.txt` 的 13 份逐补丁处理记录。
- 编译失败：`sbe1v1k-<kernel_mode>-<run_id>-failure-logs`，包含 `build-tail-200.log`、保留原相对路径的 `*.rej` / `*.orig`、以及列明路径和计数的 `summary.txt`。
- 若以后 probe 成功：只上传 `*sbe1v1k*initramfs*.itb` 与 `sha256sums.txt`，不附带 sysupgrade/factory/chainloader 包。当前最新运行在 `target/linux/prepare` 应用 6.18 来源的 generic 7.3 backport 时失败，没有固件产物。

## 最新 probe 回执

- Run：<https://github.com/xiayuya12/sbe1v1k-orangeyoo-7310/actions/runs/51397562125>（workflow revision `f9ad79e23a0d57667d08472ffece563c9abd1c79`，结果 failure 于 `target/linux/prepare`；接续 run `51396328874`）。
- orangeyoo donor / `BASE_COMMIT`：`30c41ed5ae36984591962d49a5b879396672a3d3`。
- Linux 7.3.10：`42d0e97a7573f377b98f372b69a71c4e7551c9694937917134f076d4961030a1  linux-7.3.10.tar.xz`（kernel.org manifest 与下载后 `sha256sum -c` 均通过）。
- 010 单变量处理：Linux v7.3.10（`gregkh/linux` tag `v7.3.10`，commit `ea5adf2e9e933a41805de530979d773340ee0cc0`）的 `u-boot,env.yaml` 已有 `env-size` schema/example，`u-boot-env.c` 已用 `device_property_read_u32(dev, "env-size", &env_size)`。因此仅将 `010-v6.19-nvmem-layouts-u-boot-env-add-optional-env-size-property.patch` 从 `generic/backport-7.3` 的复制中排除；原 6.18 文件和其余补丁未改。
- 050 单变量处理：Linux v7.3.10 的 `drivers/nvmem/layouts/u-boot-env.c` 第 36–50 行已经没有 `if (bytes != MAC_ADDR_STR_LEN)` 提前返回，第 75 行已经是 `if (!strcmp(var, "ethaddr") && info.bytes == MAC_ADDR_STR_LEN)`；上游已是该补丁两个 hunk 的完整 post-image，因此无需变基或改写，仅将 `050-v7.3-nvmem-layouts-u-boot-env-check-earlier-ethaddr.patch` 从 `generic/backport-7.3` 的复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-050-handling.txt`。
- 113-01 单变量处理：Linux v7.3.10 的 `drivers/watchdog/orion_wdt.c` 第 613–636 行两处 IRQ 请求均已是单行 `if (ret < 0) goto disable_clk;`，两处 `dev_err(&pdev->dev, "failed to request IRQ\n")` 与其花括号均已不存在；上游就是该补丁两个 hunk 的完整 post-image（already-applied），因此仅将 `113-01-v7.3-watchdog-orion-Remove-redundant-dev_err.patch` 从 `generic/backport-7.3` 复制中排除，无损失、无需变基，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-113-01-handling.txt`（并保留 `probe-010-handling.txt`、`probe-050-handling.txt`）。
- 113-02 单变量处理：Linux v7.3.10 的 `drivers/watchdog/orion_wdt.c` 第 609–612 行和第 626–629 行已分别对两次 `platform_get_irq_optional()` 的负值错误（`irq != -ENXIO`）设置 `ret = irq` 并 `goto disable_clk`；上游已是该补丁两个 hunk 的完整 post-image（already-applied），因此仅将 `113-02-v7.3-watchdog-orion_wdt-Propagate-errors-from-optional-IR.patch` 从 `generic/backport-7.3` 复制中排除，无损失、无需变基，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-113-02-handling.txt`，前 3 份 handling 记录与 `audit-summary.txt` 均在。
- 200 单变量处理：Linux v7.3.10 的 `drivers/base/dd.c` 第 261 行已是 `static int driver_deferred_probe_timeout = CONFIG_DRIVER_DEFERRED_PROBE_TIMEOUT;`（旧 `#ifdef CONFIG_MODULES` 块不存在），且 `drivers/base/Kconfig` 第 76–83 行已有完全相同的 `DRIVER_DEFERRED_PROBE_TIMEOUT` Kconfig（默认 `0 if !MODULES` / `10 if MODULES`、相同 help）。两个 hunk 均为 already-applied、无语义缺口；仅将 `200-v7.1-driver-core-kconfig-deferred-probe-timeout.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据与结论记录在 source-audit 的 `probe-200-handling.txt`（`semantic_gap=none`），前 4 份 handling 记录及 `audit-summary.txt` 均在。
- 211-01 单变量处理：Linux v7.3.10 的 `include/linux/bitfield.h` 已定义 `__BF_FIELD_CHECK_MASK`（第 65 行）、`__BF_FIELD_CHECK_REG`（78）、拆分后的 `__BF_FIELD_CHECK`（83）、`__FIELD_PREP`（89）和 `__FIELD_GET`（95）；`FIELD_PREP`/`FIELD_GET` 已改为调用 `__BF_FIELD_CHECK_REG` 与新 helper（137–138、177–178 行）。四个 hunk 的 post-image 已全部存在，无语义缺口；仅将 `211-01-v6.19-bitfield-Add-less-checking-__FIELD_-GET-PREP.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件及 211-02+ 等其余补丁未改。依据记录在 source-audit 的 `probe-211-01-handling.txt`，前 5 份 handling 记录与 `audit-summary.txt` 均在。
- 211-02 单变量处理：Linux v7.3.10 的 `include/linux/bitfield.h` 第 21 行已有非 const mask 注释，第 261–277 行已定义 `__field_prep`/`__field_get`（用 `auto __mask` 与 `__ffs64`），第 295–297、315–317 行已定义 `field_prep`/`field_get` 并在常量 mask 时转用 `__FIELD_*`、否则使用小写 helper；等价于 211-02 的语义（上游 `auto` 与补丁的 `__auto_type` 等价），`semantic_gap=none`。仅将 `211-02-v6.19-bitfield-Add-non-constant-field_-prep-get-helpers.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-211-02-handling.txt`，前 6 份 handling 记录与 `audit-summary.txt` 均在。
- 434 单变量处理：Linux v7.3.10 已包含 ESMT F50L1G41LC 支持：`drivers/mtd/nand/spi/core.c` 第 1382 行注册 `&esmt_8c_spinand_manufacturer`；`drivers/mtd/nand/spi/esmt.c` 第 15 行定义 `SPINAND_MFR_ESMT_8C 0x8c`，第 189–201 行有 `esmt_8c_spinand_table` 与 `SPINAND_INFO("F50L1G41LC", ..., 0x2C)`（并带上游额外的 OTP metadata），第 243–249 行有 `esmt_8c_spinand_manufacturer`；`include/linux/mtd/spinand.h` 第 435 行有 extern 声明。三处均已是补丁 post-image、无语义缺口；仅将 `434-v6.19-mtd-spinand-esmt-add-support-for-F50L1G41LC.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-434-handling.txt`，前 7 份 handling 记录与 `audit-summary.txt` 均在。
- 435 单变量处理：Linux v7.3.10 的 `drivers/mtd/nand/spi/fmsh.c` 已包含 FM25S01BI3 全部支持：第 22–27 行定义 ECC status bits，第 133–157 行 `fm25s01bi3_ecc_get_status`，第 159–186 行 `fm25s01bi3_ooblayout_ecc/free`，第 193–196 行 ooblayout ops，第 228–237 行 `SPINAND_INFO("FM25S01BI3", ..., 0xd4, NAND_MEMORG(1,2048,128,64,1024,20,1,1,1), SPINAND_HAS_QE_BIT ...)`。上游已是补丁 post-image，`semantic_gap=none`；仅将 `435-v6.19-mtd-spinand-add-support-for-FudanMicro-FM25S01BI3.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-435-handling.txt`，前 8 份 handling 记录与 `audit-summary.txt` 均在。
- 436 单变量处理：Linux v7.3.10 已包含 HeYangTek HYF1GQ4UDACAE 支持：`drivers/mtd/nand/spi/Makefile` 第 3 行已编入 `heyangtek.o`（并有更新的 `dosilicon.o`）；`drivers/mtd/nand/spi/core.c` 第 1387 行注册 `&heyangtek_spinand_manufacturer`；`drivers/mtd/nand/spi/heyangtek.c` 已存在（`SPINAND_MFR_HEYANGTEK 0xc9`、表项 110–121、manufacturer 126–131）；`include/linux/mtd/spinand.h` 第 440 行已有 extern 声明。上游已是补丁 post-image/superset，`semantic_gap=none`；仅将 `436-v7.3-mtd-spinand-add-support-for-HeYangTek-HYF1GQ4UDACAE.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-436-handling.txt`，前 9 份 handling 记录与 `audit-summary.txt` 均在。
- 436-fmsh 单变量处理：Linux v7.3.10 的 `drivers/mtd/nand/spi/fmsh.c` 已有 FM25G01B / FM25G02B 支持：第 12–20 行 `FM25G01B_STATUS_ECC_*`，第 55–78 行 `fm25g01b_ooblayout_ecc/free`，第 80–113 行 `fm25g01b_ecc_get_status`，第 183–186 行 `fm25g01b_ooblayout`，第 199–218 行已有 `SPINAND_INFO("FM25G01B", ..., 0xd1, ...)` 与 `SPINAND_INFO("FM25G02B", ..., 0xd2, ...)` 表项及其 cache op variants/ECC info。上游已是补丁 post-image，`semantic_gap=none`；仅将 `436-v7.3-mtd-spinand-fmsh-add-support-for-FM25G01B-FM25G02B.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-436-fmsh-handling.txt`，前 10 份 handling 记录与 `audit-summary.txt` 均在。
- 437-fmsh 单变量处理：Linux v7.3.10 的 `drivers/mtd/nand/spi/fmsh.c` 第 47–53 行已定义专用 `fm25g_read_cache_variants`，其 1S-4S-4S 变体使用 `SPINAND_PAGE_READ_FROM_CACHE_1S_4S_4S_OP(0, 1, NULL, 0, 0)`（1 dummy byte），第 203 行 FM25G01B 与第 213 行 FM25G02B 的 `SPINAND_INFO_OP_VARIANTS` 都已使用 `&fm25g_read_cache_variants`。上游已是补丁 post-image，`semantic_gap=none`；仅将 `437-v7.3-mtd-spinand-fmsh-fix-FM25G01B-FM25G02B-Quad-IO-read-dummy-cycles.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-437-fmsh-handling.txt`，前 11 份 handling 记录与 `audit-summary.txt` 均在。
- 438-01 单变量处理：Linux v7.3.10 的 `drivers/spi/spi-qpic-snand.c` 第 1026 行已在 `qcom_spi_read_page()`（第 1087 行，调用点 1094）之前定义 `qcom_spi_cmd_mapping()`；该 helper 进一步重构为接收 `const struct spi_mem_op *op`，从 `op->cmd.opcode`/`op->data.buswidth` 派生 opcode 与 transfer mode，并增加 QUAD opcode 支持（上游 superset）。`qcom_spi_program_execute()` 在第 1357 行结束，紧接第 1359 行 `qcom_spi_write_page()`，旧位置已无第二份 `qcom_spi_cmd_mapping()` 定义。位置搬迁意图已应用且含后续重构，`semantic_gap=none`；仅将 `438-01-v7.4-spi-spi-qpic-snand-move-command-mapping-helper.patch` 从 `generic/backport-7.3` 复制中排除，原 6.18 文件与其他补丁未改。依据记录在 source-audit 的 `probe-438-01-handling.txt`，前 12 份 handling 记录与 `audit-summary.txt` 均在。
- 新 `shaped-diff.stat`：`694 files changed, 145314 insertions(+), 2 deletions(-)`，即在上一轮 695 文件基础上再减去这份 129 行的 438-01 补丁；stat 中已无 438-01，下一份 `438-02-v7.4-spi-spi-qpic-snand-add-quad-mode-support.patch` 仍在。
- 新 `rej_count=1`、`orig_count=1`：下一处冲突位于 `build_dir/target-aarch64_cortex-a53_musl/linux-qualcommbe_ipq95xx/linux-7.3.10/drivers/spi/spi-qpic-snand.c.rej`（SHA256 `78faf45b2b5f607599d9756eaec313c6237b47e36e54acced6d79bbdddc10ced`），由 `438-02-v7.4-spi-spi-qpic-snand-add-quad-mode-support.patch` 的 11 个 hunk 中 9 个失败产生（Hunk #1–#5、#7–#10 失败，Hunk #6、#11 以 fuzz 2 匹配）；本轮未处理这一新冲突。

## 测试边界

**仅用于 `http://192.168.255.1` 的 `Boot from RAM` 验证；不触碰 `System firmware`、`Chainloader` 或 `eMMC layout`。** 本仓库只做构建与日志审计，没有自动刷写、写盘或设备操作步骤。测试前另行确认默认路由仅剩 `WLAN 6`（`192.168.19.1`），监听精确绑定 `192.168.255.2:6666`；这些是主机侧注意事项，不属于本 workflow 的输出。
