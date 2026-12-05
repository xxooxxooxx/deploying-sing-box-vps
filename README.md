# deploying-sing-box-vps

Agent Skill — 在 VPS 上部署 sing-box 三合一入站（SS + ShadowTLS / Hysteria2 端口跳跃 / VLESS-XTLS-Vision），托管为 systemd 服务，并直接输出 Shadowrocket 二维码。

## 安装

两种方式**只选一种**。同时存在会产生同名技能冲突（`name "deploying-sing-box-vps" collision`），只有一份生效。

### Pi（推荐，作为 Pi package）

```bash
pi install git:github.com/xxooxxooxx/deploying-sing-box-vps
```

安装后重启 `pi` 或执行 `/reload`，技能名 `deploying-sing-box-vps`，也可用 `/skill:deploying-sing-box-vps` 强制加载。卸载：`pi remove git:github.com/xxooxxooxx/deploying-sing-box-vps`。

### 手动克隆（任意支持 Agent Skills 的 Agent）

```bash
git clone https://github.com/xxooxxooxx/deploying-sing-box-vps ~/.agents/skills/deploying-sing-box-vps
```

技能本体在 `skills/deploying-sing-box-vps/`，`~/.agents/skills/` 是递归发现，这样放仍能被识别。其他位置同理，例如 `~/.claude/skills/deploying-sing-box-vps`。

已经从手动克隆切到 `pi install` 的，记得删掉旧克隆目录（`~/.agents/skills/deploying-sing-box-vps`），否则它会盖住 pi 管理的副本，`pi update` 的更新也不会生效。

也可以直接对 AI 说：安装这个 skill `https://github.com/xxooxxooxx/deploying-sing-box-vps`。

## 用法

| 场景 | 提示词 |
| --- | --- |
| 本机 agent 经 SSH 操作 VPS | 在 vps `xx.xx.xx.xx` 部署 sing-box |
| agent 直接跑在 VPS 上 | 部署 sing-box |

常用补充：`以动态用户身份运行`（降权，非 root）、`只部署 Hysteria2`。  
此外也能直接生成非AI环境的SH脚本，提示词如下：
```
不要使用这个技能deploying-sing-box-vps 的实际动作，
直接在 vps上生成一个可以给用户直接部署使用的一键脚本，
这是 vps xx.xx.xx.xx 直接在root目录生成一个叫 sb.sh 的脚本。
```
https://github.com/xxooxxooxx/sing-box-vps

## 依赖

- VPS：systemd，iptables 或 ufw；`python3`、`openssl`、`qrencode`、`zbarimg`。
- 本机 agent 模式：已配置 SSH key 免密登录，能在本机执行 `ssh` / `scp`。

## 仓库结构

```text
package.json                        # Pi package 清单
skills/deploying-sing-box-vps/
├── SKILL.md                        # 技能正文
├── references/shadowrocket-qr.md   # 二维码 / 链接细节
└── scripts/
    ├── make-qr.py                  # 生成 Shadowrocket 二维码
    └── pick-sni.sh                 # 挑选可用 SNI
```

## 注意事项

- 尽量不用国产模型跑这个 skill，配置与排错步骤对指令跟随要求较高。
- 默认以 root 运行服务；若在意，在提示词里加「以动态用户身份运行」。
- 凭据只在 VPS 本地生成并写入 `/etc/sing-box/secrets.env`（600），不要写进仓库或聊天。
