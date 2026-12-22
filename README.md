# CardGame 独立服务器 · Linux 部署教程

> **这是教程的文字版**，内容和网页版一样，给连不上 GitHub 网页的人看。
>
> - 网页版（GitHub Pages）：https://delete0.github.io/cardgame-server-guide/
> - 国内镜像（Gitee）：https://gitee.com/dEleteM/cardgame-server-guide

**目录**

1. 先选一种情况
2. 拿到服务器包
3. 架一台自己的服务器（有公网地址）
4. 开在家里、没有公网地址：走隧道
5. 进公开名单（让别人在游戏里找得到）
6. 架设官方服务器
7. 官方服务器清单 official-servers.json
8. 常见问题
9. English summary

任何人都可以用自己的机器开一台 CardGame 服务器：同一台程序既能当玩家自建的服务器，也能当官方服务器，区别只在一个配置文件里的一项。本页讲怎么在 Linux 上架设、怎么让外面连进来、怎么维护官方服务器清单。

> **说明：**连不上 GitHub（国内常见）：**Gitee 上有一份一样的**——本教程的文字版在 [gitee.com/dEleteM/cardgame-server-guide](https://gitee.com/dEleteM/cardgame-server-guide)，服务器包在 [Gitee 上的下载页](https://gitee.com/dEleteM/cardgame-servers/releases)，官方服务器清单也在那边放了一份，游戏自己会去取。GitHub 上有改动，几分钟内自动同步到 Gitee。

## 1. 先选一种情况

### 我只是想在 Windows 上和朋友开一间房

不用看下面的内容：打开游戏 → 登录页或主界面点「服务器」→ 点「用这台电脑开服」。游戏自己把安装目录里带的服务器程序起起来并连上；路由器里把 UDP 端口转发过来，别人就能进。这样开的服务器跟着游戏走，退出游戏就关。

### 我有一台 Linux 机器，有公网地址

云主机、VPS、机房里的机器。按第 3 节做：解压、改配置、放开 UDP 端口、启动，几分钟的事。x64 和 arm64（树莓派、ARM 小主机、电视盒子）都有现成的包。

### 我的 Linux 机器在家里，没有公网地址

先按第 3 节把服务器跑起来，再按第 4 节用一条 HTTPS 隧道把外面接进来（走 WebSocket）。延迟比直连高一点，但不用动路由器。

## 2. 拿到服务器包

到 [cardgame-servers 仓库的 Releases 页面](https://github.com/dElete0/cardgame-servers/releases)下载，按机器的架构选。打不开 GitHub 的话，[Gitee 上的镜像](https://gitee.com/dEleteM/cardgame-servers/releases)里有同样的两个文件：

| 文件 | 给哪种机器 |
|----|----|
| `cardgame-server_linux-x64_日期.zip` | 普通的电脑、云主机（Intel／AMD） |
| `cardgame-server_linux-arm64_日期.zip` | 树莓派 4／5、各种 ARM 小主机、电视盒子（64 位系统） |

包里自带 .NET 运行时，服务器上不用另外安装任何运行环境。系统要求：带 glibc 的发行版（Ubuntu 20.04 及以上、Debian 11 及以上、Armbian、RHEL／Rocky 8 及以上等）；Alpine 这类用 musl 的不行。

> **说明：**包里是什么：`Bin/`（服务器程序）、`Config/`（配置表、服务器配置、密钥文件的空模板）、`start.sh`（启动脚本）、`README.md`（每一项配置的说明）。`Logs/` 运行后生成。

## 3. 架一台自己的服务器（有公网地址）

1.  上传压缩包，解压到一个固定的目录（下面都按 `/opt/cardgame-server` 说）：

        sudo mkdir -p /opt/cardgame-server
        sudo unzip cardgame-server_linux-x64_日期.zip -d /opt/cardgame-server
        ls /opt/cardgame-server        # 应该看到 Bin  Config  start.sh  README.md

    arm64 的机器换成 arm64 那个压缩包。

2.  改配置 `Config/dedicated_server.json`。每一项的意思都写在同目录的 `dedicated_server.default.json` 里，常用的就这几项：

        {
          "serverName": "我的服务器",
          "port": 21100,
          "maxPlayers": 32,
          "registry": { "enabled": true }
        }

    | 项 | 缺省 | 意思 |
    |----|----|----|
    | `serverName` | CardGame 服务器 | 服务器名单里显示的名字（不能带「官方」「Official」） |
    | `port` | 21100 | 对外的 UDP 端口 |
    | `maxPlayers` | 200 | 同时在线人数上限，0 = 不限 |
    | `advertiseAddress` | 空 | 对外公布的地址 `域名:21100`。有域名就填，以后换机器只改域名解析 |
    | `registry.enabled` | true | 要不要进公开名单；只给拿到地址的朋友玩就改成 false |
    | `reconnectGraceSeconds` | 180 | 对局中掉线保留座位多少秒 |

    文件是纯 JSON，不能写注释。改完要重启服务器。

3.  放开 UDP 端口。云主机在控制台的安全组里放行 **UDP 21100**（或你改的端口）；机器自己开了防火墙的也要放：

        sudo ufw allow 21100/udp        # Ubuntu/Debian 用了 ufw 的话

4.  先手动跑一次，看看能不能起来：

        cd /opt/cardgame-server && sudo bash start.sh

    看到下面这一行就是开好了（`Ctrl+C` 关服）：

        [独立服] 「我的服务器」启动完成：对外UDP端口 21100，自建服，同时在线上限 32，…

5.  写成系统服务，让它一直挂着、开机自启、崩了自己拉起来：

        sudo useradd -r -s /usr/sbin/nologin cardgame 2>/dev/null
        sudo chown -R cardgame:cardgame /opt/cardgame-server
        sudo chmod +x /opt/cardgame-server/Bin/App      # 第 4 步手动跑过一次的话已经有了，补一下不碍事

    新建 `/etc/systemd/system/cardgame-server.service`（本页所在仓库的 `systemd/` 目录下有现成的）：

        [Unit]
        Description=CardGame Dedicated Server
        After=network-online.target
        Wants=network-online.target

        [Service]
        WorkingDirectory=/opt/cardgame-server/Bin
        ExecStart=/opt/cardgame-server/Bin/App --Process=1 --StartConfig=StartConfig/Dedicated --Console=1 --RoomIsolation=Fiber
        Restart=always
        RestartSec=5
        User=cardgame

        [Install]
        WantedBy=multi-user.target

        sudo systemctl daemon-reload
        sudo systemctl enable --now cardgame-server
        journalctl -u cardgame-server -f        # 看日志，Ctrl+C 退出查看

6.  想让别人在游戏的服务器列表里直接找得到，接着做第 5 节。

## 4. 开在家里、没有公网地址：走隧道

家里的机器通常没有公网地址，或者在多层路由器后面开不了端口。这时可以用一条 **HTTPS 隧道**（ngrok、Cloudflare Tunnel、frp 这一类）把外面的连接接到家里来。游戏支持用 **WebSocket** 连服务器，就是为这种情况准备的。

    玩家 ──wss://──▶ 隧道服务商 ──https──▶ 你家里机器上的隧道程序 / 反向代理 ──▶ 服务器（127.0.0.1:21110）

### 4.1 服务器这一头

服务器缺省就在 `127.0.0.1` 上开了一个只给本机连的 WebSocket 口，端口 = UDP 端口 + 10（UDP 21100 时是 `http://127.0.0.1:21110/`）。配置里把对外的网址填上：

    {
      "serverName": "我的服务器",
      "port": 21100,
      "webSocketPublicUrl": "wss://你的隧道域名/cardgame-server/",
      "registry": { "enabled": true }
    }

改完重启服务器，日志里会有 `[独立服] WebSocket 监听起来了：http://localhost:21110/`。

### 4.2 隧道这一头

**ngrok**（在跑服务器的那台机器上运行；免费账号可以先申请一个固定域名）：

    # 隧道直接转到服务器的 WebSocket 口
    ngrok http --url=你的固定域名.ngrok-free.dev http://127.0.0.1:21110

那么 `webSocketPublicUrl` 就填 `wss://你的固定域名.ngrok-free.dev/`（后面不带路径）。

**同一个域名还要给别的服务用**（机器上已经有 nginx／OpenResty／1Panel 这些反向代理）：让隧道转到反向代理的 80 口，由反向代理按路径分发：

    # nginx / OpenResty 的 server { } 里加一段；1Panel 在「网站 → 配置文件」里改
    location /cardgame-server/ {
        proxy_pass http://127.0.0.1:21110/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

这时 `webSocketPublicUrl` 填 `wss://你的隧道域名/cardgame-server/`（要和 `location` 的路径一致）。

**Cloudflare Tunnel**（自己的域名托管在 Cloudflare 时免费）：

    # 临时试一下（每次运行给一个随机网址，会变）
    cloudflared tunnel --url http://localhost:21110

    # 固定的：在 ~/.cloudflared/config.yml 里给这个域名加一条
    ingress:
      - hostname: play.example.com
        path: ^/cardgame-server/
        service: http://localhost:21110
      - service: http_status:404

> **注意：**只走隧道的玩家延迟比 UDP 直连高一些，隧道服务商的免费档一般也限流量和连接数。能开端口就用 UDP。服务器页上走隧道的那一台会标着「隧道」。

## 5. 进公开名单（让别人在游戏里找得到）

服务器起来以后不会自动进名单——登记要用一个人的 Steam 身份（登录着 Steam 并拥有本游戏），所以由开服的人在游戏里点一下：

1.  在一台电脑上打开游戏，登录页或主界面点「服务器」。
2.  在地址栏填这台服务器的地址连上它（就在这台机器上开的填 `127.0.0.1:21100`；远端的填 `域名:21100`，走隧道的填它的 `wss://…` 网址）。
3.  点「登记到公开名单」。成功后所有玩家的服务器列表里就有它。

之后的事都是自动的：服务器每 8 秒报一次心跳；关服、或断网半分钟左右自动从名单上下掉；登记处（官方服务器）重启过会自己补登记。同一个 Steam 号名下最多 2 台服务器；名单最多 2000 台。

不想进名单：把 `registry.enabled` 改成 `false`，把地址发给朋友，他们在服务器页面填地址直连。

## 6. 架设官方服务器

官方服务器和自建服务器是同一份程序，多了三件事：它是**服务器登记处**（自建服务器到它这里登记，玩家向它要名单）、它是**所有玩家的默认服务器**、它**永远验 Steam 登录票据**。

1.  按第 3 节把服务器跑起来，再把 `Config/dedicated_server.json` 改成：

        {
          "serverName": "官方服务器",
          "isOfficial": true,
          "officialServerId": "official-1",
          "advertiseAddress": "play.example.com:21100",
          "webSocketPublicUrl": "",
          "maxPlayers": 200,
          "reportBugs": false,
          "steam": { "requireTicket": true }
        }

    开在家里走隧道的话 `advertiseAddress` 留空、`webSocketPublicUrl` 填隧道网址。`officialServerId` 是这台在官方服务器清单（第 7 节）里的编号。

2.  填密钥。包里 `Config/secrets/` 下的文件都是空的：

    | 文件 | 填什么 |
    |----|----|
    | `Config/secrets/steam.json` | `{"steamWebApiKey": "…"}` —— Steam 网页接口密钥（Steamworks 后台申请）。没有它谁都登录不了，服务器启动时会报错说明 |
    | `Config/secrets/official.json` | `{"peerKey": "…"}` —— 几台官方服务器之间对排位账本用的口令，自己随便定一串长字符；有多台（或者以后要加第二台）时才要填，各台填一样的 |

    > **注意：**密钥只放在这台服务器上，不要发给别人、不要提交进任何代码仓库。

3.  重启服务器。日志里要有 `[密钥] 读取完毕：Steam 密钥有`、`[登记处] 开张`、`官方服（兼服务器登记处）` 这几行。

4.  把这台写进官方服务器清单（第 7 节）：改 [cardgame-servers 仓库里的那一份](https://github.com/dElete0/cardgame-servers/blob/main/official-servers.json)，再照着改一份放进这台服务器对外发清单的那个目录（下面一段说的那个文件）。

官方服务器那一份放在它对外的网站上，路径是游戏里写死的 `/cardgame/official-servers.json`。服务器走反向代理时加一段把它发出去（下面的例子按文件放在 `/opt/cardgame/` 里）：

    location /cardgame/ {
        alias /opt/cardgame/;
        default_type application/json;
    }

> **说明：**走隧道的官方服务器，这一份和第 4.2 节里的 `/cardgame-server/` 那一段放在同一个 `server { }` 里就行。

## 7. 官方服务器清单 official-servers.json

玩家进游戏时先从网上取这份清单，所以**加服务器、换服务器、换默认服务器都不用更新游戏**。游戏按下面的先后取，拿到一份就不再往下取；一处连不上时，等它的时间由剩下的几处平分，所以排在后面的也轮得到：

| 顺序 | 从哪取 | 说明 |
|----|----|----|
| 1 | 官方服务器上的那一份 | 和服务器放在一处，改完立刻生效 |
| 2 | GitHub Pages（cardgame-servers 仓库） | 服务器那一份取不到时的备用；改仓库里的文件，一两分钟后生效 |
| 3 | Gitee 镜像（国内；连不上 GitHub 时走它） | 和 GitHub 上是同一份；两边互相同步，在哪边改都行，几分钟内跟上 |
| 4 | CDN 镜像（jsDelivr） | 再备用；镜像有缓存，最长约 12 小时才更新 |

格式：

    {
      "version": 1,
      "updatedAt": "2026-12-22",
      "defaultId": "official-1",
      "servers": [
        { "id": "official-1", "udp": "play.example.com:21100", "ws": "", "lan": "", "priority": 0 }
      ]
    }

| 项 | 意思 |
|----|----|
| `defaultId` | 所有玩家默认进哪一台（`servers` 里某一条的 `id`） |
| `id` | 这一台的编号，和服务器配置里的 `officialServerId` 对上 |
| `udp` | UDP 直连地址 `域名:端口`；走隧道的机器留空 |
| `ws` | WebSocket 网址 `wss://域名/路径`；不开放就留空 |
| `lan` | 同一个局域网里可以直连的内网地址（可选）；玩家按 UDP → WebSocket → 内网的先后试 |
| `priority` | 数字小的排在前面 |

### 7.1 怎么改

1.  在 GitHub 上打开 [cardgame-servers 仓库的 `official-servers.json`](https://github.com/dElete0/cardgame-servers/blob/main/official-servers.json)（右上角铅笔图标），改完点「Commit changes」。一两分钟后 [这个网址](https://delete0.github.io/cardgame-servers/official-servers.json)上就是新的。连不上 GitHub 的话，在 Gitee 上改[同一份文件](https://gitee.com/dEleteM/cardgame-servers/blob/main/official-servers.json)也一样，几分钟后两边都是新的。
2.  官方服务器那一份照样改一份（第 6 节说的那个文件），改完就是新的，不用重启服务器。嫌两处都要改麻烦，可以在服务器上放一个定时任务从仓库里同步，就不用手工改第二处。
3.  想让 CDN 镜像立刻跟上，在浏览器里打开一次 `https://purge.jsdelivr.net/gh/dElete0/cardgame-servers@main/official-servers.json`。

> **说明：**GitHub 和 Gitee 两边不用自己对：家里的服务器每 5 分钟把两边对齐，**在哪边改都行**（Gitee 上改的，不到一分钟 GitHub 上就是新的）。只有两边在同一会儿都有人改、改到互相冲突的时候要人来合。只有**服务器包换了新版本**的时候要另外动手：新包要再传一份到 [Gitee 的发行版](https://gitee.com/dEleteM/cardgame-servers/releases)上，那两个包不在这 5 分钟的自动同步里。

> **说明：连不上的服务器会被自动摘掉**：清单上的服务器连续 3 轮连不上（照玩家连它的方式握手；一般几分钟内），家里的服务器就把它从 GitHub 和 Gitee 上的清单里摘掉，恢复以后连续 3 轮连得上再放回原来的位置。某台临时下线、临时断网，不用手工去改清单。有一台从小主机那里连不上、玩家却连得上的，在它的那一条里加上 `"skipCheck": true`，就不会被摘。

### 7.2 换服务器、加服务器（新老交接不空档）

1.  新服务器先架起来，两台官方服务器的 `peerKey` 填成一样的：它们会互相同步排位账本和服务器名单，玩家连哪台都是同一本账。
2.  清单里把新服务器加进去（老的先留着）。此时玩家两台都连得上。
3.  确认新服务器稳定以后，把 `defaultId` 改成新服务器的编号，再过一阵把老的那一条删掉（老的服务器关掉不开了的话，它连不上以后会被自动摘掉，见上面）。
4.  只是改了地址（比如换了域名解析）：直接改那一条的 `udp`／`ws` 就行。

## 8. 常见问题

**问：启动报「不是可执行文件」「Permission denied」**

用 `bash start.sh` 启动（脚本会自己加执行权限）；或者 `chmod +x Bin/App`。

**问：启动后马上退出，提示端口被占（Address already in use）**

这台机器上已经有一台在用同一个端口：改 `port`，或者把那一台关掉。

**问：玩家连不上**

按顺序查：① 服务器日志里有没有「启动完成」；② 云主机安全组和系统防火墙放行了 **UDP** 端口（只放 TCP 没用）；③ 走隧道的话，在服务器那台机器上执行 `curl -i http://127.0.0.1:21110/` 要有回应，再看隧道程序是不是在跑、`webSocketPublicUrl` 和隧道网址是不是一致；④ 玩家那边游戏的服务器页面直接填地址试。

**问：玩家进游戏提示「游戏版本和服务器的不一致」**

服务器包的版本要和玩家手里的游戏版本一致。游戏更新后要换新打的服务器包（Releases 里下新的，替换 `Bin/` 和 `Config/Excel/`，保留 `Config/dedicated_server.json`、`Config/secrets/` 和 `Config/registry.json`）。

**问：「登记到公开名单」失败**

登记要用能验证的 Steam 身份：这台电脑上要登录着 Steam、这个 Steam 账号要拥有本游戏、游戏要以 Steam 方式启动。另外同一个 Steam 账号名下最多 2 台服务器，服务器名不能带「官方」「Official」。

**问：日志在哪**

`Logs/` 文件夹（和 `Bin`、`Config` 平级），按小时归档、保留最近 7 天；出了问题看 `*.Error.log` 和 `*.Warn.log`。做成系统服务的，`journalctl -u cardgame-server` 也能看。

**问：一台机器想开多台**

每一台各解压一份、`port` 用不同的端口即可。

## English summary

Anyone can host a CardGame server on Linux with the packages from the [cardgame-servers repository's Releases](https://github.com/dElete0/cardgame-servers/releases) page (`linux-x64` and `linux-arm64`; the .NET runtime is included; any glibc distribution works, Alpine/musl does not). A mirror on Gitee — [this guide as plain text](https://gitee.com/dEleteM/cardgame-server-guide) and [the same packages](https://gitee.com/dEleteM/cardgame-servers/releases) — is kept for players in mainland China who cannot reach GitHub; it is kept in sync with GitHub in both directions every few minutes.

1.  Unzip to e.g. `/opt/cardgame-server`.
2.  Edit `Config/dedicated_server.json` (`serverName`, `port` = UDP 21100 by default, `maxPlayers`, `advertiseAddress`). Every option is explained in `Config/dedicated_server.default.json`.
3.  Open the UDP port in the cloud firewall / security group and in the OS firewall.
4.  Run `bash start.sh`, or install the provided systemd unit (`systemd/cardgame-server.service`).
5.  To appear in the public in-game server list: open the game on any PC → “Servers” → connect to this server's address → “Register Server”. Registration requires a Steam session that owns the game.

Behind NAT / without a public IP: set `webSocketPublicUrl` to an `wss://` URL served by an HTTPS tunnel (ngrok, Cloudflare Tunnel, frp…). The server listens for WebSocket on `127.0.0.1`, port = UDP port + 10; point the tunnel (or a local reverse proxy with WebSocket upgrade) at it.

The official server list `official-servers.json` in the cardgame-servers repository tells every game client which servers are official and which one is the default, so servers can be added or moved without a game update. Servers that stay unreachable are removed from the list automatically (and put back when they return).

---

CardGame 独立服务器 · 本页在 [dElete0/cardgame-server-guide](https://github.com/dElete0/cardgame-server-guide) 维护；官方服务器清单 `official-servers.json` 和服务器程序在 [dElete0/cardgame-servers](https://github.com/dElete0/cardgame-servers)。

*本文件由 `index.html` 生成，更新于 2026-12-23；要改内容请改 `index.html`。*
