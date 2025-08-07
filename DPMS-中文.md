DPMS，全称VESA Display Power Management Signaling，即 VESA 显示器电源管理信号，是由 VESA 联盟制定的一项显示器电源管理标准。DPMS在桌面环境中十分常用，如闲置一段时间后熄屏就是 DPMS 的功劳。

Ura 在其内部有对 DPMS 的支持。当接受到输入设备信号（包括鼠标、键盘事件）后，会遍历并唤醒由DPMS关闭的显示器。

Ura 实现了 [wlr-output-power-management-unstable-v1](https://wayland.app/protocols/wlr-output-power-management-unstable-v1) 协议，从而允许实现了该协议的客户端设置显示器的 DPMS 模式。当前实现了该协议的客户端有 [wlopm](https://sr.ht/~leon_plickat/wlopm/)。因此你可以用以下命令来让显示器进入待机模式：

```shell
wlopm --off DP-5
```

另外，Ura 也公开了一个用来设置DPMS模式的 lua api，示例如下：

```lua
local index = ura.output.get_current().index
ura.output.set_dpms(index, false)
```

如果使用uracil，可以这样做：

```shell
uracil -c "local index = ura.output.get_current().index ura.output.set_dpms(index, false)"
```

当触发鼠标或键盘事件后，显示器会再次唤醒。

结合 [swayidle](https://github.com/swaywm/swayidle) 使用可以让显示器在闲置一段时间后熄屏：

```shell
swayidle -w timeout 300 "wlopm --off DP-5"
# 或
swayidle -w timeout 300 'uracil -c "local index = ura.output.get_current().index ura.output.set_dpms(index, false)"'
```

嫌`uracil`命令太长？没有问题。你可以在 Ura 的配置文件中定义一个全局函数，如：

```lua
function PowerOff()
  local index = ura.output.get_current().index
  ura.output.set_dpms(index, false)
end
```

然后再使用 `uracil` 调用它：

```shell
uracil -c "PowerOff()"
```