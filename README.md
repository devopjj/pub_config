
### git

#### 多环境开发同步（推荐）

开发中、尚未整理成正式提交的修改，使用 WIP 分支同步，避免 `git-sync` 自动提交到 `master` 造成提交线混乱。

```bash
# 离开当前机器前：同步开发中代码到 wip/<user>/<repo>
gsw "handoff env.j work"

# 另一台机器接手：切到对应 WIP 分支
gswi

# 预览 WIP 同步内容
gswv "preview handoff"

# 查看当前 repo 默认 WIP 分支名
gswb
```

完成开发后整理正式提交：

```bash
# 从 WIP 分支 squash 到正式分支并提交
gimprove improvement/env-j-workflow "feat(env): improve env.j development workflow"

# 验证完成后，合并回 master 并推送（优先 fast-forward；分叉时创建 merge commit）
gmastermerge
```

批量同步任务 `/home/jim/wsl/sync_task.sh` 已采用混合策略：

| 状态 | 同步方式 |
| --- | --- |
| 有未提交修改或未追踪文件 | `git-sync-wip` -> `wip/<user>/<repo>` |
| 工作区 clean | `git-sync` |
| `sre_work` | 固定 `git-sync` |

#### 方案1: 手動控制同步目標
```
# 只推送到origin，讓GitHub Actions處理同步
git sync -r origin -m "update env config"

# 需要立即同步到github時
git sync -r github -m "urgent sync"
```


#### bash 自动安装脚本

```
curl -fsSL https://raw.githubusercontent.com/devopjj/pub_config/master/install-bashrc.sh | bash
```
强制安装
```
curl -fsSL https://raw.githubusercontent.com/devopjj/pub_config/master/install-bashrc.sh | bash -s -- -f
```

##### 進階用法：
```
# 正常升级检查
./install-bashrc.sh

# 强制全新重装
./install-bashrc.sh --force
./install-bashrc.sh -f

# 查看帮助
./install-bashrc.sh --help
./install-bashrc.sh -h

# 远程执行强制重装
curl -fsSL https://raw.githubusercontent.com/devopjj/pub_config/master/install-bashrc.sh | bash -s -- --force
```
#### ops-toolkis
只讀拉取
PAT_READONLY="XXX"
owner="devopjj"
repo="ops-toolkit"
git clone https://devopjj:$PAT_READONLY@github.com/${owner}/${repo}.git

### .bash_profile

- .myfuncrc：發送訊息 `sendslack  jim test`

### PIMA

1. `/data/nm/` 是公用的網管區。
2. `Source`: **/nmdata** ->**/NAS/nmdata/**
3. `.rc配置`皆 以 symbolink 至 /home/jim/gitrepo/env.j, 直接以git進行維護更新。

```sh
.bashrc -> gitrepo/env.j/.bashrc
.cshrc -> gitrepo/env.j/.cshrc
.screenrc -> gitrepo/env.j/.screenrc
.vimrc -> gitrepo/env.j/.vimrc
.vim -> gitrepo/env.j/.vim
.wgetrc -> gitrepo/env.j/.wgetrc
.tmux.conf -> gitrepo/env.j/.tmux.conf
myfunc.sh -> gitrepo/env.j/myfunc.sh
.commonrc->-> gitrepo/env.j/.commonrc
```

4. `ssh key`:`~jim/.private.j/key` symoblink `/NAS/cloud/JJ-Sec/id_rsa_2048_key`

### 通用設定

1. ~jim/env.j/.\*rc
2. ~jim/env.j/.ssh/

### rsync

1. SSH private key存放於：/NAS/cloud/JJ-Sec/id_rsa_2048_key/，与授权PC进行同步。
2. id_rsa key 同步只能使用 `rsync`一次性下戴回本機端。

### PIMA以外的用法

~~rc link : symbolic `~jim/env.j/.rc`~~

#### 1.下載檔案

```sh
cd ~
~ git clone http://git.jj.me/cdim/env.j.git~
第一次下戴：git clone http://git.jj.me/cdim/env.j.git
修改git repo:
vi ~/env.j/.git/config

```

#### 2.符號連結

```
env.j/init-env.sh
```

#### 3. ssh key ：rsync 至 `~jim/.private.j/`

```sh
rsync -av4 --delete -e 'ssh' jim@10.11.11.2:/NAS/cloud/SyncJJ/JJ-Sec/id_rsa_2048_key/ ~/.private.j```
```
