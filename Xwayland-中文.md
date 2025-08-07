Ura 不支持 Xwayland，或者更准确地说，不内建对 Xwayland 的支持。因为在内部支持 Xwayland 意味着需要额外处理一种表面，这无疑会增加合成器的维护难度。一个非常受欢迎的合成器，Niri，也出于同样理由选择不实现 Xwayland，见：[why-doesnt-niri-integrate-xwayland-like-other-compositors](https://github.com/YaLTeR/niri/wiki/FAQ#why-doesnt-niri-integrate-xwayland-like-other-compositors)

但是，可以通过另外的方式来使用 Xwayland。其中最推荐的方式是使用 [xwayalnd-satellite](https://github.com/Supreeeme/xwayland-satellite)。

## 安装

它通常可以在发行版的包管理器中找到。如果你使用 ArchLinux，可以使用如下方式安装：

```shell
sudo pacman -S xwayland-satellite
```

## 使用

在启动 `xwayland-satellite` 或应用程序之前，需要先指定`DISPLAY`环境变量。它可以通过以下方式工作：

```shell
export DISPLAY=:0

xwayland-satellite &

steam
```

## 配置

Ura 并没有也没有计划实现对 `xwayland-satellite` 的内建支持，因为这很容易办到。你所需要做的只是在 `ready` 钩子中加入两行命令：

```lua
ura.hook.set("ready", function()
-- ...
  ura.fn.set_env("DISPLAY", ":0")
  os.execute("xwayland-satellite &")
-- ...
end)
```

在合成器启动时，会拉起 `xwayland-satellite`，从而支持运行在其之后的所有X11应用程序。因此，应当将这两句命令放在任何X11程序启动之前。

注意，不能将此处的 `set_env` 像其他大多数环境变量那样放在 `prepare` 钩子中，否则可能造成合成器无法启动（因为 `DISPLAY` 存在，会导致 `wlroots` 在创建后端时错误地创建了X11后端）。 

