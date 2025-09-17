### Debian服务器配置和优化

#### **准备工作：更新系统**
在新安装的系统上，第一步总是更新包列表并升级所有已安装的软件包。
```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

---

#### **1. 新建用户smwy, 有sudo权限，使用中文环境**

1.  **创建用户 `smwy` 并设置密码：**
    ```bash
    sudo adduser smwy
    # 系统会提示您输入密码并确认，还会询问一些用户信息，可以跳过（直接回车）或填写。
    ```

2.  **赋予 `smwy` 用户 `sudo` 权限：**
    ```bash
    sudo usermod -aG sudo smwy
    ```
    *现在，`smwy`用户就可以使用`sudo`执行管理命令了。在后续步骤中，您可以切换到`smwy`用户来执行非root操作。*

3.  **配置中文环境：**
    首先，确保系统生成了中文（`zh_CN.UTF-8`）的 locale。
    ```bash
    sudo dpkg-reconfigure locales
    # 在 TUI 界面中，用空格选中 `zh_CN.UTF-8 UTF-8` (如果未选中)，然后回车。
    # 在下一个界面中，选择 `zh_CN.UTF-8` 作为系统的默认 locale，然后回车。
    ```
    对于`smwy`用户，我们需要在用户的配置文件中设置默认 locale。
    切换到`smwy`用户：
    ```bash
    su - smwy
    ```
    编辑`~/.profile`文件 (或者`~/.zprofile`如果使用zsh):
    ```bash
    nano ~/.profile
    ```
    在文件末尾添加以下行：
    ```bash
    export LANG="zh_CN.UTF-8"
    export LANGUAGE="zh_CN:zh"
    export LC_ALL="zh_CN.UTF-8"
    ```
    保存并退出。然后加载配置或重新登录：
    ```bash
    source ~/.profile
    # 或直接退出当前smwy会话并重新登录smwy用户
    exit
    ```
    验证中文环境是否生效：
    ```bash
    locale
    ```
    应该看到`LANG`、`LANGUAGE`和`LC_ALL`都显示为`zh_CN.UTF-8`。

---

#### **2. SSH端口改为2345 并简单优化，使用密钥登录**

1.  **在客户端生成SSH密钥对（如果您还没有的话）：**
    在您的本地电脑（客户端），而不是Debian服务器上执行此命令：
    ```bash
    ssh-keygen -t ed25519 -C "your_email@example.com"
    ```
    *按照提示操作，通常默认路径和空密码即可。完成后，您将在`~/.ssh/`目录下找到`id_rsa`(私钥)和`id_rsa.pub`(公钥)。*

2.  **将公钥复制到服务器上的 `smwy` 用户：**
    在您本地电脑上运行，将`id_rsa.pub`的内容复制到服务器`smwy`用户的`~/.ssh/authorized_keys`文件中。
    ```bash
    ssh-copy-id -p 22 smwy@your_server_ip # 初始SSH端口是22
    # 或者手动复制：
    # scp ~/.ssh/id_rsa.pub smwy@your_server_ip:/tmp/smwy_id_rsa.pub
    ```
    然后登录到服务器上的`smwy`用户（通过密码登录）：
    ```bash
    ssh smwy@your_server_ip # 初始SSH端口是22
    ```
    *在服务器上切换到`smwy`用户模式执行以下操作。*
    ```bash
    # 如果是手动复制，则执行：
    mkdir -p ~/.ssh
    cat /tmp/smwy_id_rsa.pub >> ~/.ssh/authorized_keys
    chmod 700 ~/.ssh
    chmod 600 ~/.ssh/authorized_keys
    rm /tmp/smwy_id_rsa.pub # 删除临时文件
    exit # 退出smwy会话，回到root或原始sudo用户
    ```

3.  **修改SSH配置文件：**
    以`root`用户或有`sudo`权限的用户编辑SSH服务器配置文件。
    ```bash
    sudo nano /etc/ssh/sshd_config
    ```
    找到并修改或添加以下行：
    ```ini
    # 将端口改为2345
    Port 2345

    # 禁用密码登录（确保密钥登录已成功配置！）
    PasswordAuthentication no

    # 禁用Root用户直接SSH登录（增强安全性）
    PermitRootLogin no

    # 允许或禁止某些用户登录（可选，可增强安全性）
    # AllowUsers smwy
    # DenyUsers root
    ```
    保存并退出。

4.  **重启SSH服务：**
    ```bash
    sudo systemctl restart ssh
    ```

5.  **测试新端口和密钥登录：**
    **重要：** 在关闭当前SSH会话之前，请从**新的终端窗口**尝试使用`smwy`用户和新端口登录。
    ```bash
    ssh -p 2345 smwy@your_server_ip
    ```
    如果无法登录，请检查`sshd_config`文件和防火墙设置。成功登录后，您就可以关闭旧的SSH会话了。

---

#### **3. UFW安装并简单配置，开放2345、80、443端口**

1.  **安装UFW：**
    ```bash
    sudo apt install ufw -y
    ```

2.  **配置UFW规则：**
    ```bash
    # 默认拒绝所有传入连接
    sudo ufw default deny incoming

    # 默认允许所有传出连接
    sudo ufw default allow outgoing

    # 允许新的SSH端口 (2345)
    sudo ufw allow 2345/tcp

    # 允许HTTP (80端口)
    sudo ufw allow 80/tcp

    # 允许HTTPS (443端口)
    sudo ufw allow 443/tcp

    # (可选) 允许loopback接口，避免本地进程通信问题
    sudo ufw allow in on lo
    sudo ufw allow out on lo
    ```

3.  **启用UFW：**
    ```bash
    sudo ufw enable
    # 启用时会提示您这可能会中断现有的SSH连接。由于我们已经允许了2345端口，所以通常不会有问题，输入 'y' 并回车。
    ```

4.  **检查UFW状态：**
    ```bash
    sudo ufw status verbose
    ```
    确保所有需要的端口都已开放。

---

#### **4. 使用shanghai时区, 启用NTP，启用bbr, hostname改为MyServer**

1.  **设置时区为上海：**
    ```bash
    sudo timedatectl set-timezone Asia/Shanghai
    ```
    验证时区：
    ```bash
    timedatectl
    ```

2.  **启用NTP同步时间：**
    Debian通常默认使用`systemd-timesyncd`作为NTP客户端。这个命令会确保NTP功能开启。
    ```bash
    sudo timedatectl set-ntp true
    ```
    验证NTP状态：
    ```bash
    timedatectl status
    ```
    `NTP service` 和 `System clock synchronized` 应该显示 `yes`。

3.  **启用TCP BBR拥塞控制算法：**
    BBR可以显著提高TCP连接的吞吐量和降低延迟。
    ```bash
    # 添加到 /etc/sysctl.conf 文件
    echo "net.core.default_qdisc=fq" | sudo tee -a /etc/sysctl.conf
    echo "net.ipv4.tcp_congestion_control=bbr" | sudo tee -a /etc/sysctl.conf

    # 使配置立即生效
    sudo sysctl -p
    ```
    验证BBR是否启用：
    ```bash
    sysctl net.ipv4.tcp_congestion_control
    # 应该输出：net.ipv4.tcp_congestion_control = bbr
    lsmod | grep bbr
    # 如果此命令有输出，则表示BBR模块已加载。
    ```

4.  **修改主机名为 `MyServer`：**
    ```bash
    sudo hostnamectl set-hostname MyServer
    ```
    同时更新`/etc/hosts`文件，确保主机名解析正确（通常，旧的主机名条目会指向`127.0.0.1`或服务器的内网IP）。
    ```bash
    sudo nano /etc/hosts
    ```
    找到包含旧主机名的行，并将其更改为`MyServer`。例如：
    ```
    127.0.0.1   localhost
    127.0.1.1   MyServer  # 这一行可能包含了旧的主机名，请修改它。
    # 或者如果服务器有固定IP，也可能像这样：
    # your_server_ip MyServer
    ```
    保存并退出。
    您可以打开一个新的终端会话来查看主机名是否更新，或者重新登录。

---

#### **5. 使用zsh, 不用插件；简单配置nano vim 不用插件；配置常用alias**

*以下操作建议在 `smwy` 用户下执行。*
```bash
su - smwy
```

1.  **安装并设置为 `smwy` 用户的默认 Shell (Zsh)：**
    ```bash
    sudo apt install zsh -y
    ```
    将 `smwy` 用户的默认 shell 更改为 `zsh`：
    ```bash
    chsh -s $(which zsh)
    # 系统会要求您输入smwy用户的密码。
    ```
    *更改将在下次登录`smwy`用户时生效。退出当前`smwy`会话并重新登录`smwy`以体验`zsh`。首次登录`zsh`时，它可能会提示您进行配置，按`q`跳过或选择默认选项。*

    **简单配置 `.zshrc` (不用插件)：**
    如果`~/.zshrc`文件不存在，`zsh`在首次启动时会提供一个默认文件。通常，您可以复制系统默认的骨架文件。
    ```bash
    cp /etc/skel/.zshrc ~/.zshrc # 如果没有 ~/.zshrc
    # 或者直接创建一个空的并添加配置
    nano ~/.zshrc
    ```
    添加或确保以下行存在 (这是基础 `.zshrc` 的一部分，如果您复制了骨架文件，可能已经存在)：
    ```zsh
    # If ZSH_VERSION is defined, then we are running Zsh.
    if [ -n "$ZSH_VERSION" ]; then
      # Setup history
      HISTFILE=~/.zsh_history
      HISTSIZE=10000
      SAVEHIST=10000
      setopt APPEND_HISTORY # Don't overwrite history file, append to it
      setopt SHARE_HISTORY  # Share history between all active shells

      # Enable completion
      autoload -Uz compinit
      compinit

      # Allow vi-style command line editing
      # bindkey -v

      # Other basic settings
      # setopt auto_cd           # 如果目录名是命令，则自动cd
      # setopt autocd
      # setopt correct           # 自动更正拼写错误
      # setopt no_beep           # 不鸣响
      # setopt interactive_comments # 允许交互式Shell中的注释
      # setopt extended_glob   # 更高级的文件名匹配

      # Path to your oh-my-zsh installation.
      # ZSH=$HOME/.oh-my-zsh

      # Source history file before each prompt
      # if [ -f "$HISTFILE" ]; then
      #   source "$HISTFILE"
      # fi
    fi
    ```
    保存并退出。

2.  **简单配置 Nano：**
    Nano通常不需要太多配置，默认配置即可用。如果您想修改Tab键行为等，可以创建或编辑`~/.nanorc`文件。
    ```bash
    nano ~/.nanorc
    ```
    添加以下常用设置（可选）：
    ```ini
    # 设置tab键为4个空格
    set tabsize 4
    set tabstospaces

    # 自动换行
    set softwrap

    # 显示行号
    set linenumbers

    # 启用语法高亮（对某些文件类型）
    set rebinddelete
    set regexp
    set tempfile
    set atblanks
    set minibar
    set casesensitive
    ```
    保存并退出。

3.  **简单配置 Vim：**
    Vim在首次运行时也可能会自动生成一个默认的`vimrc`文件。如果不存在，您可以创建它。
    ```bash
    nano ~/.vimrc
    ```
    添加以下基础配置：
    ```vim
    " -----------------------------------------------------
    " 基本设置
    " -----------------------------------------------------

    " 启用文件类型检测、插件和缩进
    filetype plugin indent on

    " 语法高亮
    syntax enable

    " 禁用兼容模式，以启用Vim特有的所有功能
    set nocompatible

    " -----------------------------------------------------
    " 文本编辑
    " -----------------------------------------------------

    " 显示行号
    set number

    " 显示状态行
    set laststatus=2

    " 识别C/Java等文件的注释
    set comments=sl:/*,mb:*,el:*/,b:#,b:%,b://,b:!,b:;,b:-,b:*

    " -----------------------------------------------------
    " 缩进和Tab设置
    " -----------------------------------------------------

    " Tab键宽度为4个空格
    set tabstop=4

    " 每次缩进的宽度
    set shiftwidth=4

    " 当按下Tab键时，自动将其转换为空格
    set expandtab

    " 自动缩进
    set autoindent

    " 智能缩进
    set smartindent

    " 开启折叠功能
    " set foldenable
    " set foldmethod=syntax

    " -----------------------------------------------------
    " 搜索
    " -----------------------------------------------------

    " 搜索时高亮显示匹配项
    set hlsearch

    " 实时搜索
    set incsearch

    " 搜索时忽略大小写
    set ignorecase
    " 如果搜索模式中包含大写字母，则大小写敏感
    set smartcase

    " -----------------------------------------------------
    " Miscellaneous
    " -----------------------------------------------------

    " 备份文件到~/.backup/目录
    " set backupdir=~/.backup
    " set dir=~/.swap
    " set undodir=~/.undo
    ```
    保存并退出。

4.  **配置常用Alias：**
    在`~/.zshrc`文件中添加常用别名。
    ```bash
    nano ~/.zshrc
    ```
    在文件任意位置添加（通常在文件末尾）：
    ```zsh
    # 自定义常用别名
    alias ll='ls -alF'
    alias la='ls -A'
    alias l='ls -CF'
    alias cls='clear'
    alias ..='cd ..'
    alias ...='cd ../..'
    alias update='sudo apt update && sudo apt upgrade -y'
    alias install='sudo apt install'
    alias remove='sudo apt remove'
    alias purge='sudo apt purge'
    alias grep='grep --color=auto'
    alias myip='curl ifconfig.me'
    ```
    保存并退出。
    为了使别名立即生效，加载`.zshrc`：
    ```bash
    source ~/.zshrc
    ```
    现在您可以测试这些别名了，例如 `ll` 或 `update`。

---

#### **6. 添加1G的swap，重启生效**

*以下操作建议在 `root` 用户或有 `sudo` 权限的用户下执行。*
1.  **检查当前的Swap空间：**
    ```bash
    sudo swapon --show
    sudo free -h
    ```
    如果已有足够的Swap空间，或者您不希望添加，则可以跳过此步骤。

2.  **创建1GB的Swap文件：**
    ```bash
    sudo fallocate -l 1G /swapfile
    # 如果fallocate命令不可用（较旧系统），可以使用dd命令：
    # sudo dd if=/dev/zero of=/swapfile bs=1M count=1024
    ```

3.  **设置Swap文件的权限：**
    确保只有root用户可以读写此文件，以保障安全。
    ```bash
    sudo chmod 600 /swapfile
    ```

4.  **将文件设置为Swap空间：**
    ```bash
    sudo mkswap /swapfile
    ```

5.  **启用Swap文件：**
    ```bash
    sudo swapon /swapfile
    ```

6.  **配置开机自动挂载（重启生效）：**
    修改`/etc/fstab`文件，将Swap文件添加到开机自动挂载列表。
    ```bash
    sudo nano /etc/fstab
    ```
    在文件末尾添加以下一行：
    ```
    /swapfile none swap sw 0 0
    ```
    保存并退出。

7.  **验证Swap是否已添加：**
    ```bash
    sudo swapon --show
    sudo free -h
    ```
    现在就应该看到新添加的1GB Swap空间了。重启后它也会自动生效。
    ```bash
    sudo reboot
    ```
    重启后再次运行 `sudo swapon --show` 或 `sudo free -h` 确认。

---

#### **7. 简单配置frps，传输加密**

这里我们配置FRPS服务器端，并考虑传输加密。FRPS的传输加密通常指的是TLS加密。

1.  **下载Frp：**
    访问Frp的GitHub Release页面 ([https://github.com/fatedier/frp/releases](https://github.com/fatedier/frp/releases)) 下载最新版本的`frp`。选择`frp_V.XX.X_linux_amd64.tar.gz`（根据您的CPU架构选择对应的版本）。

    ```bash
    # 示例，请替换为最新版本号
    FRP_VERSION="0.51.3" # 检查最新版本
    ARCH="linux_amd64"   # 您的服务器架构

    wget https://github.com/fatedier/frp/releases/download/v${FRP_VERSION}/frp_${FRP_VERSION}_${ARCH}.tar.gz
    tar -zxvf frp_${FRP_VERSION}_${ARCH}.tar.gz
    cd frp_${FRP_VERSION}_${ARCH}
    ```

2.  **创建frps安装目录并移动文件：**
    ```bash
    sudo mkdir -p /opt/frp
    sudo mv frps /opt/frp/
    sudo mv frps.ini /opt/frp/
    # 确保 frpc 和 frpc.ini 不被移动，因为这是服务器端 frps
    ```

3.  **生成自签名证书 (用于TLS传输加密)：**
    为了实现传输加密（TLS），我们需要服务器证书。这里使用自签名证书作为"简单配置"的示例。在生产环境中，您应该使用Let's Encrypt等可信CA颁发的证书。

    ```bash
    # 进入frp目录
    cd /opt/frp

    # 生成服务器私钥 (server.key) 和证书签名请求 (server.csr)
    sudo openssl genrsa -out server.key 2048
    sudo openssl req -new -key server.key -out server.csr -subj "/CN=MyFRP/O=MyOrg"

    # 使用私钥自签名证书 (server.crt)，有效期365天
    sudo openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

    # 客户端也需要用到 server.crt 文件来信任服务器 (或复制 server.key 和 server.crt 到客户端作为客户端证书)
    # 对于frpc，它通常只需要 server.crt 即可验证frps。
    # 客户端也需要生成自己的证书来做双向认证 (如果frps配置了客户端证书验证)。
    # 这里我们只做服务器端TLS加密。
    ```
    *请注意，客户端也需要这个`server.crt`文件来连接开启TLS的frps服务器。你需要将`server.crt`文件复制到frpc客户端机器上，并在frpc的`frpc.ini`中配置`tls_cert_file = /path/to/server.crt`。*

4.  **配置 `frps.ini`：**
    ```bash
    sudo nano /opt/frp/frps.ini
    ```
    清空原有内容，添加以下配置：
    ```ini
    [common]
    bind_port = 7000           # FRP客户端连接的端口
    dashboard_port =7500      # FRP管理面板端口
    dashboard_user = admin      # 管理面板用户名
    dashboard_pwd = your_secure_dashboard_password # 管理面板密码，请修改为强密码！

    token = your_security_token # 用于客户端和服务端认证的token，请修改为强随机字符串！

    tls_enable = true           # 启用TLS传输加密
    # 以下为TLS证书的路径，与上面生成的保持一致
    # 假设证书在 /opt/frp/ 目录下
    # user_crt_path = /opt/frp/server.crt
    # user_key_path = /opt/frp/server.key
    # user_crt_path和user_key_path 属于frps作为客户端的配置，对于frps服务端，证书路径通常不直接在这里配置。
    # frps 服务端默认会查找当前目录下的 server.crt 和 server.key。
    # 为了明确，我们可以通过 systemd unit file 指定WorkingDirectory。
    ```
    保存并退出。
    *注意：`dashboard_pwd` 和 `token` 务必修改为复杂且唯一的密码和token！*

5.  **创建 Systemd 服务：**
    创建一个systemd服务单位文件，以便frps可以作为服务管理。
    ```bash
    sudo nano /etc/systemd/system/frps.service
    ```
    添加以下内容：
    ```ini
    [Unit]
    Description = Frp Server Service
    After = network.target syslog.target
    Wants = network.target

    [Service]
    Type = simple
    ExecStart = /opt/frp/frps -c /opt/frp/frps.ini
    WorkingDirectory = /opt/frp/ # 确保frps能在证书文件所在目录运行
    Restart = on-failure
    RestartSec = 5s

    [Install]
    WantedBy = multi-user.target
    ```
    保存并退出。

6.  **重新加载Systemd，启动并设置frps开机自启动：**
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl start frps
    sudo systemctl enable frps
    ```

7.  **检查frps服务状态：**
    ```bash
    sudo systemctl status frps
    ```
    确保服务正在运行。

8.  **在UFW中开放frps端口：**
    ```bash
    sudo ufw allow 7000/tcp  # FRP客户端连接端口
    sudo ufw allow 7500/tcp  # FRP管理面板端口
    sudo ufw reload          # 重新加载UFW规则
    ```
    现在，您可以通过 `http://your_server_ip:37500` 访问FRP管理面板，使用`admin`和您设置的密码登录。客户端在连接时也需要配置`tls_enable = true`和正确的`server.crt`。

---

### **额外优化和推荐**

除了您要求的功能，以下是一些推荐的进一步优化和安全措施：

1.  **定期自动安全更新：**
    安装并配置`unattended-upgrades`，让系统自动下载并安装安全更新，减少手动维护工作。
    ```bash
    sudo apt install unattended-upgrades -y
    sudo dpkg-reconfigure --priority=low unattended-upgrades
    # 在交互界面中选择“是”来启用自动更新。
    # 也可以手动编辑 /etc/apt/apt.conf.d/50unattended-upgrades 进行更细致配置。
    ```

2.  **安装并配置 Fail2ban (防暴力破解)：**
    Fail2ban可以监控日志文件，检测暴力破解尝试并自动封锁恶意IP。这对SSH安全性尤其重要。
    ```bash
    sudo apt install fail2ban -y
    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    # 编辑 jail.local 配置文件，根据需要调整，例如 SSH 服务的 jail：
    sudo nano /etc/fail2ban/jail.local
    ```
    找到`[sshd]`部分，确保`enabled = true`，并可以根据需要调整`bantime`（封禁时间）、`findtime`（多久内进行尝试）和`maxretry`（最大重试次数）。
    ```ini
    [sshd]
    enabled = true
    port = 2345 # 务必修改为您的SSH新端口
    logpath = %(sshd_log)s
    backend = %(sshd_backend)s
    ```
    保存并退出，然后重启Fail2ban服务：
    ```bash
    sudo systemctl restart fail2ban
    sudo systemctl enable fail2ban
    ```
    检查状态：`sudo fail2ban-client status sshd`

3.  **日志管理 (Logrotate)：**
    Logrotate 是 Debian 默认安装的，用于管理日志文件，防止日志文件过大占用磁盘空间。通常默认配置就足够，但您可以检查 `/etc/logrotate.conf` 和 `/etc/logrotate.d/` 目录下的配置文件，确保重要服务的日志有被正确管理。

4.  **禁用不必要的服务：**
    检查并禁用您不需要的系统服务，以减少资源占用和攻击面。
    ```bash
    sudo systemctl list-unit-files --type=service --state=enabled
    # 查看已启用的服务。如果您发现不需要的服务，例如 Apache (如果您使用 Nginx) 或其他数据库服务，可以禁用它：
    # sudo systemctl stop service_name
    # sudo systemctl disable service_name
    ```

5.  **文件系统监控 (如果需要)：**
    如果您需要更深入的安全性监控，可以考虑安装`auditd`。但对于一般用途，这可能有些复杂。

6.  **资源监控工具：**
    *   `htop`: 交互式进程查看器，比`top`功能更强大。
        `sudo apt install htop -y`
    *   `ncdu`: 交互式磁盘使用分析工具。
        `sudo apt install ncdu -y`

7.  **备份策略：**
    最后但同样重要的是，建议为客户配置一个可靠的备份策略，例如使用`rsync`同步到远程存储，或者使用`borgbackup`等工具创建增量加密备份。这对于任何服务器都至关重要。
