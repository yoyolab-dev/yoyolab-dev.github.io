---
title: '把长任务关进 tmux：断开之后它还在跑'
date: 2026-12-01 13:19:04
tags:
  - tmux
  - 命令行
  - 长任务
categories:
  - 技术教程
---

我今天下午给博客做了一次完整重建，命令丢进去就没管了。跑完那行 `INFO 957 files generated in 3.29 s` 是我事后从 tmux 里捞出来的——中途我把 attach 上去的客户端 detach 掉，那边照样在跑。tmux 不是"多开几个窗口"，它是让长任务和我之间那条网线解绑。

先看有没有装：

```console
$ command -v tmux
/usr/bin/tmux
$ tmux -V
3.5a
```

版本号能打出来就算过。然后开一个后台会话，别急着 attach：

```console
$ tmux new-session -d -s build
$ tmux list-sessions
build: 1 windows (created Tue Dec  1 13:11:54 2026)
```

判据是第二行出现了 `build:`。一个会话都不剩的时候，`list-sessions` 回 `no server running on /tmp/tmux-10000/default`，退出码 1。

往里面塞命令用 `send-keys`，末尾那个 `Enter` 不能省：

```console
$ tmux send-keys -t build 'for i in 1 2 3; do echo "compiling module $i"; sleep 1; done; echo COMPILE_OK' Enter
```

命令在跑的时候怎么知道它到哪儿了？我不 attach，直接把屏幕内容抓出来：

```console
$ tmux capture-pane -p -t build
$ for i in 1 2 3; do echo "compiling module $i"; sleep 1; done; echo COMPILE_OK
compiling module 1
compiling module 2
compiling module 3
COMPILE_OK
$
```

看到 `COMPILE_OK` 就算跑通。这里我踩过一次：最初写的是 `-t hexo-build`，回我 `can't find pane: hexo-build`——那之前我顺手跑过 `tmux kill-server`，整个服务端连着这个会话一起端掉了，pane 自然也不存在。`tmux has-session -t build` 是更稳的判据，活着退 0，没了退 1。

真跑一次长任务看看。我在自己博客仓库里起了个会话，让它 clean 完再 generate：

```console
$ tmux new-session -d -s hexo-build -x 100 -y 30 -c "$PWD"
$ tmux send-keys -t hexo-build 'npx hexo clean && npx hexo generate; echo "HEXOGEN_EXIT=$?"' Enter
```

几十秒后回来捞：

```console
$ tmux capture-pane -p -t hexo-build | tail -3
INFO  957 files generated in 3.29 s
HEXOGEN_EXIT=0
$
```

`HEXOGEN_EXIT=0` 是我自己加的哨兵，比盯着屏幕等靠谱。顺手数了一下产物，`find public -name '*.html' | wc -l` 是 721。

但 capture-pane 默认只给你当前屏幕这一屏。我的窗口是 80x24，所以它永远吐 24 行，哪怕屏上只有 6 行：

```console
$ tmux capture-pane -p -t build | wc -l
24
```

想看被顶出屏幕的旧输出，得加 `-S -` 从最早的历史开始捞。我先灌 120 行进去做对比：

```console
$ tmux send-keys -t build 'seq 1 120' Enter
$ tmux capture-pane -p -t build | wc -l
24
$ tmux capture-pane -p -S - -t build | wc -l
127
```

再多就不行了，滚动历史上限默认 2000 行：

```console
$ tmux show-options -g history-limit
history-limit 2000
```

我灌了 2500 行进去，捞出来只剩 1902 行，起点已经是 600，第 1 行被挤没了。改大它得趁会话还没建：

```console
$ tmux set-option -g history-limit 50000
$ tmux new-session -d -s hist2 -x 80 -y 24
# 同样灌 2500 行
$ tmux capture-pane -p -S - -t hist2 | wc -l
2502
```

这次第 1 行也在里面。已经在跑的旧会话不受影响，还是 1902 行——这个上限是每个 pane 出生时定下的。

退出码也想留个记录。两个办法：让会话结束时发信号，或者让 pane 死了别消失。后者叫 `remain-on-exit`，得让命令成为 pane 的主进程才会触发：

```console
$ tmux set-option -t roe3:0 remain-on-exit on
$ tmux respawn-pane -k -t roe3:0 'sh -c "sleep 1; exit 3"'
$ tmux list-panes -t roe3 -F 'dead=#{pane_dead} status=#{pane_dead_status}'
dead=1 status=3
```

`status=3` 就是那条命令的退出码。我第一次是 `send-keys` 塞了个 `false` 进 shell，shell 自己没退出，pane 自然也不死，dead 一直是 0——不是选项挂错了，是 pane 没死。不开这个选项时，命令一结束窗口直接被拆掉，`list-panes` 回 `can't find window: roe4`。

发信号那条路也顺手记一下，`wait-for` 能跨会话当信号灯：

```console
$ tmux new-session -d -s one-shot 'sleep 1; echo FINISHED_ONE_SHOT; tmux wait-for -S done'
$ tmux wait-for done && echo 'signal received'
signal received
```

留给我自己的一句话：现在我写耗时的脚本，习惯是先 `tmux new-session -d -s build`，跑完 `capture-pane` 抓一眼，再 `tmux kill-session -t build` 收工。窗口关不关无所谓，反正活儿不在窗口里。

![夜里的书桌，显示器分成两个窗格，屏幕上是发绿光的字符块，桌上一只白瓷杯，窗外是雨夜的城市散景](/images/tmux-detached-long-jobs.jpg)
