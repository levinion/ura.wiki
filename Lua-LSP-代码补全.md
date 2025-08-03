本指南详细介绍了如何在 Neovim 中为 `ura` 的 Lua API 配置智能代码补全，前提是使用 `lua-language-server` 作为 LSP（语言服务器协议）。通过集成 `ura` 的类型定义文件，您将获得强大的自动补全、诊断和文档支持，大幅提升编写 `ura` 配置或脚本时的效率。

## 理解 `ura` 的补全文件

`ura` 提供了一个专门的类型定义文件，用于描述其 Lua API。这份文件对于语言服务器理解 `ura` 的函数、方法和全局变量至关重要。

- **补全文件所在位置：**  
  通常位于 `/usr/share/lua/5.1/ura/type.lua`。后续配置中，我们会让 `lua-language-server` 将此路径加入其库搜索目录。

## 为 `ura` 补全配置 `lua-language-server`

我们将借助 `nvim-lspconfig` 和 `lazy.nvim`，让 `lua-language-server` 识别并加载 `ura` 的 API。

### 使用 `lazy.nvim`

如果您使用 `lazy.nvim` 管理 Neovim 插件，可在插件配置中直接加入 `lua-language-server` 的相关设置。

**在 `lua/plugins/` 目录下的某个配置文件中，添加或修改如下内容：**

```lua
return {
    "neovim/nvim-lspconfig",
    config = function()
        local lspconfig = require("lspconfig")
        local library = {
            vim.env.VIMRUNTIME,
            -- 将 /usr/share/lua/5.1 加入补全库
            "/usr/share/lua/5.1/",
        }
        lspconfig.lua_ls.setup {
            settings = {
                Lua = {
                    runtime = {
                        version = 'LuaJIT',
                    },
                    workspace = {
                        library = library,  -- 指定补全时扫描的目录
                    },
                    telemetry = {
                        enable = false,      -- 关闭遥测
                    },
                    diagnostics = {
                        globals = { "vim", "ura" },  -- 将 vim 和 ura 声明为全局变量
                    },
                },
            },
        }
    end
}
```
**配置说明：**

1. **插件来源**  
   使用 `"neovim/nvim-lspconfig"` 插件，它是 Neovim 中常用的 LSP 配置管理工具。

2. **加载模块**  
   通过 `local lspconfig = require("lspconfig")` 引入 LSP 配置模块。

3. **library 列表**  
   - `vim.env.VIMRUNTIME`：包含 Neovim 自带的运行时文件，可为 `vim.*` API 提供补全。  
   - `"/usr/share/lua/5.1/"`：`ura` 的类型定义文件所在目录（`type.lua`），确保语言服务器能扫描并解析 `ura` 的 API。

4. **lua_ls.setup 配置**  
   ```lua
   lspconfig.lua_ls.setup {
     settings = {
       Lua = {
         runtime = {
           version = "LuaJIT",           -- 指定 Lua 运行时版本
         },
         workspace = {
           library = library,            -- 将上述目录纳入补全扫描范围
         },
         telemetry = {
           enable = false,               -- 关闭遥测，保护隐私
         },
         diagnostics = {
           globals = { "vim", "ura" },   -- 声明全局变量，避免“未声明全局”警告
         },
       },
     },
   }

## 最后步骤与验证

1. **安装 `lua-language-server`**  
   如果尚未安装，可通过系统包管理器（如 `apt`、`brew` 等）或参考其 [GitHub 仓库](https://github.com/sumneko/lua-language-server) 的说明进行安装。

2. **重启 Neovim**  
   关闭并重新打开 Neovim，确保新的 LSP 配置生效。

3. **测试补全功能**  
   - 打开与 `ura` 相关的 Lua 文件（如 `init.lua`）。  
   - 输入 `ura.`，此时应能看到 `ura` 的所有函数和方法补全提示。  
   - 继续输入类似 `ura.ws.`，即可获取与工作区（workspace）相关的方法列表。  
