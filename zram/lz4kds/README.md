# LZ4KD + SDDC（lz4kds）zram 压缩栈

本目录存放 `use_lz4kds` 开关使用的内核补丁。

## 补丁来源

| 项 | 值 |
|---|---|
| 上游仓库 | https://github.com/tanxue0118/lz4kds |
| 分支 | `android15-6.6`（ACK `common-android15-6.6` 基线） |
| 提交 | `d91f06446d0e2d3e875d1665c8ec26ae1591be50` |
| 原始文件 | `patches/ack/common-android15-6.6/0001-zram-lz4kds.patch` |
| 许可证 | GPL-2.0 |

## 补丁做了什么

- 在 `drivers/block/zram/` 内新增 `sddc/` 子系统：
  - `lz4kd/`：LZ4KD 编解码实现（scalar 路径，NEON 源码随包但不参与编译）
  - `zram_sddc.c` / `zram_sddc_codec.c`：SDDC 层，做相同页 alias 与相似页 delta
- 改写 `zcomp.c` / `zcomp.h`：新增 `lz4kds` 后端，走 zram 自带的 delta 接口
- 改写 `zram_drv.c` / `zram_drv.h`：slot 写入/读回/释放路径接入 SDDC
- 新增 Kconfig：`ZRAM_SDDC`（默认 n）、`ZRAM_SDDC_KUNIT_TEST`、`ZRAM_DEF_COMP_LZ4KDS`
- 新增 Makefile 对象：`zram-$(CONFIG_ZRAM_SDDC) += sddc/...`

## 相对上游原始补丁的改动

仅两处删减，逻辑代码一行未改：

1. **删除 `arch/arm64/configs/gki_defconfig` 整段 hunk**
   上游把 `CONFIG_ZRAM_SDDC=y`、`CONFIG_ZRAM_DEF_COMP_LZ4KDS=y` 直接写进 defconfig。
   本仓库的 bazel 流程要求 CONFIG 追加发生在「备份基准 defconfig」之后（`$DEFCONFIG` 与
   `$DEFCONFIG.orig` 的 diff 才是 kernel fragment），因此这两行由 `build.yml` 在补丁应用后追加。
2. **删除 `drivers/block/zram/Kconfig` 的首个 hunk**
   上游该 hunk 只做了一件事：给首行 `# SPDX-License-Identifier: GPL-2.0` 前面加一个 UTF-8 BOM
   （`EF BB BF`）。BOM 留在 Kconfig 首行会让 kconfig 解析器在部分版本上报
   `syntax error: unexpected character`，属于生成补丁时的编码污染，故整段丢弃。

因此补丁在真实 ACK `android15-6.6` 的 `drivers/block/zram/*` 上可 `patch -p1 -F 0` 干净应用，
且应用后 Kconfig 首字节仍为 `# SPDX`。

## 与 use_zram 的关系

`use_zram` 打的是 `SukiSU_patch` 的 `lz4kd.patch` + `lz4k_oplus.patch`，同样改写
`drivers/block/zram/zcomp.c`，与本补丁不共存。`build.yml` 中 `use_lz4kds` 先执行；若同时勾选了
`use_zram`（默认开启），会跳过 `use_zram` 的补丁栈并在构建摘要里注明。

## 适用版本

只覆盖 `android15-6.6`（4 KiB 页，ACK `common-android15-6.6`）。其它内核版本没有对应基线补丁，
`use_lz4kds` 会直接跳过并写构建摘要，不中断构建。
