# Docker / iptables / nft 内核模块（Tx3 OpenWrt）

`tx3_mini_plus_wrt.fragment` 已按 ImmortalWrt **kmod** 包对齐，将 Docker 常用 netfilter/bridge 能力编为 **`.ko`**（`=m`）。
容器 cgroup 另启用 **`CONFIG_CGROUP_BPF=y`**（依赖已有 `CONFIG_BPF_SYSCALL=y`，用于 cgroup 附加 eBPF / 部分 Docker/CNI 场景）。

## OpenWrt 包 ↔ 内核 CONFIG ↔ 典型 `.ko`

| OpenWrt kmod | 内核 CONFIG（节选） | 典型模块 |
|--------------|---------------------|----------|
| **kmod-veth** | `VETH=m` | `veth.ko` |
| **kmod-br-netfilter** | `BRIDGE_NETFILTER=m` | `br_netfilter.ko` |
| **kmod-bridge**（隐含） | `BRIDGE=m` | `bridge.ko` |
| **kmod-nf-ipt** | `IP_NF_IPTABLES=m`, `NETFILTER_XTABLES=m` | `ip_tables.ko`, `x_tables.ko` |
| **kmod-ipt-core** | `IP_NF_FILTER/MANGLE=m`, `xt_*` limit/mac/comment/LOG… | `iptable_filter.ko`, `xt_limit.ko`, … |
| **kmod-ipt-conntrack** | `xt_state`, `xt_conntrack`, `xt_CT` | `xt_state.ko`, `xt_conntrack.ko`, … |
| **kmod-ipt-extra** | `NETFILTER_XT_MATCH_ADDRTYPE=m` 等 | `xt_addrtype.ko`, … |
| **kmod-ipt-nat** | `NF_NAT`, `xt_nat`, `xt_MASQUERADE`, `iptable_nat` | 见前文 MASQUERADE 一节 |
| **kmod-nf-nat** | `NF_NAT=m` | `nf_nat.ko` |
| **kmod-nf-conntrack** | `NF_CONNTRACK=m`, `NF_DEFRAG_IPV4=m` | `nf_conntrack.ko`, `nf_defrag_ipv4.ko` |
| **kmod-nf-log** | `NF_LOG_COMMON`, `NF_LOG_IPV4`（5.15） | `nf_log_common.ko`, `nf_log_ipv4.ko` |
| **kmod-nf-reject** | `NF_REJECT_IPV4/6=m` | `nf_reject_ipv4.ko` |
| **kmod-nft-core** | `NF_TABLES`, `NFT_*` | `nf_tables.ko`, `nft_ct.ko`, … |
| **kmod-nft-compat** | `NFT_COMPAT=m` | `nft_compat.ko` |

`kmod-ipt-addrtype` 在 ImmortalWrt 中通常由 **kmod-ipt-extra** 提供（`xt_addrtype.ko`）。

## 用户态（板子上）

```bash
opkg update
opkg install docker dockerd iptables-nft \
  kmod-veth kmod-br-netfilter \
  kmod-nf-ipt kmod-ipt-core kmod-ipt-conntrack kmod-ipt-extra \
  kmod-ipt-nat kmod-nf-nat kmod-nf-conntrack \
  kmod-nf-reject kmod-nf-log \
  kmod-nft-core kmod-nft-nat kmod-nft-chain-nat kmod-nft-compat
```

## 重建内核

```bash
cd /work/amlogic/code/linux-amlogic
rm -f output/kernel/5.15.170/.config
./wrt_build.sh --all
```

## 自检

```bash
CFG=output/kernel/5.15.170/.config
for s in VETH BRIDGE_NETFILTER NF_CONNTRACK NF_NAT IP_NF_IPTABLES \
  NETFILTER_XTABLES NETFILTER_XT_MATCH_ADDRTYPE NFT_COMPAT; do
  grep "^CONFIG_${s}=" "$CFG" || grep "# CONFIG_${s}" "$CFG"
done

find output/kernel/5.15.170 -name 'veth.ko' -o -name 'br_netfilter.ko' \
  -o -name 'xt_addrtype.ko' -o -name 'nf_conntrack.ko' 2>/dev/null | head
```

## `/etc/modules.d` 示例（Docker 启动前）

```text
br_netfilter
nf_conntrack
nf_defrag_ipv4
nf_nat
ip_tables
x_tables
iptable_filter
xt_addrtype
xt_state
xt_conntrack
nf_tables
nft_compat
nft_nat
nft_masq
veth
```

然后 `depmod -a` 并 `sysctl -w net.bridge.bridge-nf-call-iptables=1`（`kmod-br-netfilter` 安装包常带 sysctl 片段）。
