# KiwiVM面板怎么用：搬瓦工KiwiVM登录、重装、快照和API示例

**KiwiVM 是每台搬瓦工 VPS 自带的管理面板：开关机、重装系统、重置 root 密码、快照、迁移机房都在这里点，不用敲命令。** 从客户区 Services 点 VPS 右侧的齿轮、再点 Open KiwiVM 就能进，不用另外的密码；面板的地址是 kiwivm.64clouds.com。还没买的，[40G CN2 GIA-E](https://www.bwg-cn88.com/9.html?f=gh-kiwivm)（$89.99/季）买完就带 KiwiVM。

**目录**：[**在售套餐和价格**](#在售套餐买哪款都带-kiwivm) · [kiwivm面板是什么](#kiwivm面板是什么搬瓦工自带的服务器管理后台) · [搬瓦工登录](#搬瓦工登录从客户区进-kiwivm-三步) · [面板功能在哪](#kiwivm-面板常用功能在哪) · [重装系统](#搬瓦工重装系统install-new-os-四步) · [快照和备份](#快照和备份大改之前先拍一份) · [API 脚本](#kiwivm-api一条命令查状态流量和可迁移机房) · [登录不上](#kiwivm-登录不上怎么办) · [常见问题](#常见问题)

## 在售套餐：买哪款都带 KiwiVM

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换。** 价格优先选 40G KVM PROMO（年付 $99.99）；配置优先选 80G KVM PROMO（4 GB 内存，月付 $19.99）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">80G KVM PROMO</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$19.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">4 GB 内存 · 80 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">普通线路 · 3 TB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">月付 $19.99，不续即停</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-kiwivm">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-kiwivm">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/25.html?f=gh-kiwivm">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。要更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-kiwivm)。

## kiwivm面板是什么：搬瓦工自带的服务器管理后台

**kiwivm面板是搬瓦工自己开发的 VPS 管理后台，每台都有、不另外收费；它管机器，钱和账单在客户区。** 买完会用到三个地方，密码各是各的：

<table>
<thead>
<tr><th width="216" align="left">要登录的</th><th width="599" align="left">管什么</th><th width="307" align="left">用什么登录</th></tr>
</thead>
<tbody>
<tr><td align="left">客户区（Client Area）</td><td align="left">账单、续费、改付款周期、工单</td><td align="left">下单时的邮箱和客户区密码</td></tr>
<tr><td align="left">KiwiVM</td><td align="left">开关机、IP 和 SSH 端口、重装、root 密码、快照、迁移、API</td><td align="left">从客户区进不用密码</td></tr>
<tr><td align="left">服务器本身（SSH）</td><td align="left">装软件、建网站</td><td align="left">IP、SSH 端口、root 密码或密钥</td></tr>
</tbody>
</table>

## 搬瓦工登录：从客户区进 KiwiVM 三步

**平时从客户区进 KiwiVM，不用另外的密码；直接打开 KiwiVM 登录页，才要填 Server IP 和 KiwiVM Password。**

1. 打开搬瓦工主站 bandwagonhost.com，点右上角 Client Area，用下单时的邮箱和客户区密码登录。国内打不开主站时，用官方镜像，打开是同一个网站。
2. 点 Services，找到这台 VPS，点右侧的齿轮。
3. 点 Open KiwiVM，直接进入面板的主页面 Main controls。

<img src="images/login-to-kiwivm.svg" alt="从客户区进 KiwiVM 三步：登录客户区，Services 里点 VPS 右侧的齿轮，点 Open KiwiVM；不用另外的密码" width="100%">

*图：从客户区进 KiwiVM 的三步。*

搜“搬瓦工登录”出来的多是第三方网站。输入密码之前先看一眼地址栏：主站是 bandwagonhost.com，面板是 kiwivm.64clouds.com。

## KiwiVM 面板常用功能在哪

**最常用的 6 项都在左侧菜单：Main controls、Install new OS、Root password reset、Snapshots、Migrate to another DC、API。** 菜单是英文的，常用项的中文说明：

<table>
<thead>
<tr><th width="333" align="left">左侧菜单</th><th width="665" align="left">做什么</th></tr>
</thead>
<tbody>
<tr><td align="left">Main controls</td><td align="left">主页面：运行状态、IP、SSH 端口、开关机、本月流量</td></tr>
<tr><td align="left">Root shell</td><td align="left">网页终端，不经过 SSH 直接执行命令；SSH 连不上时用</td></tr>
<tr><td align="left">Install new OS</td><td align="left">重装系统，会清空全部数据</td></tr>
<tr><td align="left">Root password reset</td><td align="left">生成新的 root 密码</td></tr>
<tr><td align="left">SSH keys</td><td align="left">保存 SSH 公钥，重装时自动写入</td></tr>
<tr><td align="left">Detailed statistics</td><td align="left">流量和带宽图表</td></tr>
<tr><td align="left">Two-factor authentication</td><td align="left">KiwiVM 两步验证</td></tr>
<tr><td align="left">Audit log</td><td align="left">登录和操作记录</td></tr>
<tr><td align="left">Migrate to another DC</td><td align="left">迁移机房，IPv4 会变</td></tr>
<tr><td align="left">Snapshots</td><td align="left">手动快照，免费保存 30 天</td></tr>
<tr><td align="left">Backups</td><td align="left">官方自动备份，可导入成快照</td></tr>
<tr><td align="left">API</td><td align="left">查看 VEID 和 API Key</td></tr>
</tbody>
</table>

<img src="images/kiwivm-menu.svg" alt="KiwiVM 左侧菜单分三组：日常管理（Main controls、Root shell、Install new OS、Root password reset），安全和记录（Detailed statistics、两步验证、Audit log），进阶功能（Migrate、Snapshots、Backups、API）" width="100%">

*图：左侧菜单的三组，和每组里最常用的几项。*

主页面上的 Stop 是正常关机，Reset 是立即重启，Hard Stop 是强制断电。能登录系统时，优先在系统里执行 `reboot`。每一项的截图见 [KiwiVM 使用教程](https://www.bwhguide.com/tutorials/kiwivm/?f=gh-kiwivm)。

## 搬瓦工重装系统：Install new OS 四步

**重装会清空全部数据、IP 不变，测试机从开始重装到能 SSH 登录大约 5 分钟；动手前先拍快照。**

1. **先备份**：拍一个快照，或把要留的文件下载到自己电脑。
2. **选系统并确认**：左侧点 Install new OS，选系统，勾选 I acknowledge that this action will permanently erase all existing data on my VM.，点 Reload。提示 The server is currently running 时，先回主页面点 Stop。
3. **等完成**：期间不要关机或重复点击，完成后会收到 OS Reinstall Complete 的邮件。
4. **重新登录**：按提示记下 root 密码，没记下就在 Root password reset 重新生成；电脑提示指纹变了，执行 `ssh-keygen -R 你的IP` 再连。

测试机现在能选 16 个系统（下面的 API 脚本查到的）。不知道选哪个：

<table>
<thead>
<tr><th width="357" align="left">你的情况</th><th width="648" align="left">建议选</th></tr>
</thead>
<tbody>
<tr><td align="left">新手，跟着网上教程装软件</td><td align="left">debian-12、ubuntu-24.04</td></tr>
<tr><td align="left">习惯 CentOS 那一套</td><td align="left">almalinux-9、rocky-9</td></tr>
<tr><td align="left">想用新版本</td><td align="left">debian-13、almalinux-10、ubuntu-26.04</td></tr>
<tr><td align="left">不建议</td><td align="left">centos-7、ubuntu-18.04 这类已停止常规更新的</td></tr>
</tbody>
</table>

## 快照和备份：大改之前先拍一份

**快照免费、保存 30 天，创建时 VPS 会重启；重要数据还要再下载一份到自己电脑。**

<table>
<thead>
<tr><th width="128" align="left"></th><th width="322" align="left">快照 Snapshots</th><th width="261" align="left">自动备份 Backups</th><th width="217" align="left">下载到自己电脑</th></tr>
</thead>
<tbody>
<tr><td align="left">谁来做</td><td align="left">自己手动</td><td align="left">官方定期自动</td><td align="left">自己</td></tr>
<tr><td align="left">保存多久</td><td align="left">30 天，最多 2 个可永久</td><td align="left">页面没写</td><td align="left">一直在</td></tr>
<tr><td align="left">可靠程度</td><td align="left">可靠</td><td align="left">官方不保证可用</td><td align="left">最可靠</td></tr>
<tr><td align="left">怎么恢复</td><td align="left">在快照页恢复整台</td><td align="left">先导入成快照再恢复</td><td align="left">自己传回服务器</td></tr>
</tbody>
</table>

测试机实测：20G 硬盘、已用约 1.2GB，点 Create new snapshot 后约 20 秒快照出现在列表里，VPS 自动重启，1 分钟内恢复 SSH，快照压缩后约 400MB。申请退款时，快照和备份会和账户数据一起删除。

## KiwiVM API：一条命令查状态、流量和可迁移机房

**不登录面板，用 API 也能查这台 VPS 的状态和流量；我们的脚本只调用只读接口，不会开关机或重装。** 脚本放在这个组织的仓库里：

**[bandwagonhost-kiwivm-api](https://github.com/bandwagonhost-kiwivm/bandwagonhost-kiwivm-api)**：只用 bash、curl 和 python3，输出里不显示 IP、主机名和邮箱，截图发给别人也不会泄露。VEID 和 API Key 在 KiwiVM 左侧 API 页面，点 Show API Key 显示。

```bash
git clone https://github.com/bandwagonhost-kiwivm/bandwagonhost-kiwivm-api.git
cd bandwagonhost-kiwivm-api
export KIWIVM_VEID=你的VEID
export KIWIVM_API_KEY=你的API_KEY
bash kiwivm.sh info
```

下载不了时，在仓库页面点 Code → Download ZIP，解压后进目录运行同样的命令。下面是测试机上的真实输出，流量重置日已隐去：

```text
运行状态：running（开机）
套餐：kvmv2-20g，内存 1 GB，硬盘 20 GB（已用 1.7 GB）
系统：almalinux-9-x86_64
机房：USCA_2 · US: Los Angeles, California (DC2 AO)
本月流量：已用 1.45 GB / 共 1000 GB（下次重置 XXXX-XX-XX，示例里隐去）
负载：0.00 0.00 0.00
可用内存：898 MB
IP 数量：IPv4 1 个，IPv6 1 个（地址不显示）
暂停/违规：否 / 否
```

<table>
<thead>
<tr><th width="137" align="left">命令</th><th width="505" align="left">查什么</th><th width="286" align="left">调用的接口</th></tr>
</thead>
<tbody>
<tr><td align="left"><code>info</code></td><td align="left">状态、套餐、系统、机房、本月流量</td><td align="left">getLiveServiceInfo</td></tr>
<tr><td align="left"><code>usage</code></td><td align="left">近 24 小时的 CPU、网络、硬盘读写</td><td align="left">getRawUsageStats</td></tr>
<tr><td align="left"><code>os</code></td><td align="left">现在的系统和能重装的系统</td><td align="left">getAvailableOS</td></tr>
<tr><td align="left"><code>dc</code></td><td align="left">现在的机房和能迁移去的机房</td><td align="left">migrate/getLocations</td></tr>
<tr><td align="left"><code>snapshots</code></td><td align="left">快照列表</td><td align="left">snapshot/list</td></tr>
<tr><td align="left"><code>limit</code></td><td align="left">API 剩余调用额度</td><td align="left">getRateLimitStatus</td></tr>
</tbody>
</table>

<details>
<summary><code>bash kiwivm.sh dc</code> 的真实输出（点开看）</summary>

```text
现在的机房：USCA_2 · US: Los Angeles, California (DC2 AO)
可以迁移去：5 个（迁移后 IPv4 会变，迁移计入当月流量）：
    USCA_8    US: Los Angeles, California (DC8 ZNET)（流量倍数 1）
    USCA_FMT  US: Fremont, California（流量倍数 1）
    USNY_6    US: New York (Coresite NY1)（流量倍数 1）
    CABC_1    CA: British Columbia, Vancouver (AMD-F+NVMe)（流量倍数 1）
    EUNL_2    EU: Amsterdam, Netherlands DC2 (AMD)（流量倍数 1）
```

</details>

> [!WARNING]
> API Key 能关机、重装这台 VPS，和 root 密码一样重要：不要发给别人，不要提交到任何仓库。给别人看过，就在 KiwiVM 的 API 页面点 Reset API Key 换一个。

## KiwiVM 登录不上怎么办

**先分清是哪一个登录：客户区用邮箱和客户区密码，KiwiVM 从客户区进不用密码，SSH 用 root 密码。**

<table>
<thead>
<tr><th width="257" align="left">遇到的情况</th><th width="761" align="left">怎么办</th></tr>
</thead>
<tbody>
<tr><td align="left">客户区忘记密码</td><td align="left">登录页点 Request a Password Reset，填下单邮箱；收不到先看垃圾邮件</td></tr>
<tr><td align="left">直接打开 KiwiVM 要密码</td><td align="left">从客户区进就不用；忘了 KiwiVM Password 点 Forgot Password?，填服务器 IP</td></tr>
<tr><td align="left">主站在国内打不开</td><td align="left">用官方镜像，打开是同一个网站</td></tr>
<tr><td align="left">两步验证的手机丢了</td><td align="left">官方知识库没写自助办法，登录客户区提交工单</td></tr>
<tr><td align="left">SSH 连不上、root 密码不对</td><td align="left">在 KiwiVM 里 Root password reset；用 Root shell 网页终端排查</td></tr>
<tr><td align="left">服务显示暂停</td><td align="left">多半是续费账单超过 7 天没付，或者当月流量用完</td></tr>
</tbody>
</table>

每种情况的截图和出处见 [搬瓦工登录不上怎么办](https://www.bwhguide.com/tutorials/login/?f=gh-kiwivm)。

## 常见问题

### 打开 KiwiVM 需要另外的密码吗？

**不需要。** 从客户区 Services 里点 VPS 右侧的齿轮，再点 Open KiwiVM 就能进。只有直接打开 KiwiVM 登录页，才要填 Server IP 和 KiwiVM Password。

### 在 KiwiVM 里重装系统会换 IP 吗？

**不会。** 重装只是清空硬盘重新安装系统，IP 不变。要换 IP 只能迁移机房或者付费换。

### KiwiVM 里迁移机房要钱吗？

**迁移页面没有标注费用。** 迁移要传整个硬盘，会计入当月流量；迁完 IPv4 会变。IP 在封锁名单上时不能迁移。

### 用 KiwiVM API 安全吗？

**API Key 不外传就安全。** 这个仓库的脚本只调用只读接口，密钥用 POST 传、不写进网址，输出里也不显示 IP 和主机名。

### Stop、Reset、Hard Stop 有什么区别？

**Stop 是正常关机。** Reset 是立即重启，相当于按重启键；Hard Stop 是强制断电，只在系统卡死、Stop 没反应时用。

回到[在售套餐和价格](#在售套餐买哪款都带-kiwivm)。
