---
title: 备忘
published: 2025-02-10
description: ''
image: ''
tags: ['']
category: 'Misc'
draft: false 
lang: ''
---

## ssh


```sh
# 链接
ssh -p port root@ip
# 懒得输入密码了
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 root@1.2.3.4
```

```
# .ssh/config
Host MyServer
    HostName ip
    Port 1234
    User root
    RemoteForward 7897 127.0.0.1:7897 # 转发代理
```

```sh
export http_proxy="http://127.0.0.1:7897"
export https_proxy="$http_proxy"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
```

## tmux

退出：按 `Ctrl-b` 再按 `d`

```sh
tmux ls                    # 查看所有会话
tmux attach -t xxx         # 恢复指定会话
tmux kill-session -t xxx   # 结束指定会话
tmux new -s xxx            # 新建另一个会话
```

## git

```sh
git config --global pager.branch false # 永久关闭 branch 分页
```

## uv

<https://docs.astral.sh/uv/>

```sh
uv venv --python 3.12
uv pip install ...
```

## zsh-fzf

ctrl + r: 搜索历史命令

ctrl + t: 搜索文件（当前目录下）

option + c: 搜索目录并跳转（当前目录下）

