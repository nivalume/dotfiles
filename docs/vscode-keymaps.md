# VS Code 快捷键

这套配置使用 VSCodeVim，空格键是 Leader。表里的 `Space s S` 表示依次按空格、小写 `s`、大写 `S`，`Ctrl+k` 表示同时按键。`Alt` 在 macOS 上是 Option。以下收录 [settings.json](../modules/vscode/settings.json) 中的全部 235 条 Vim 映射，以及 [keybindings.json](../modules/vscode/keybindings.json) 中的工作台快捷键。

## 读代码速查

把光标放在调用处，按 `K` 看签名，按 `gd` 跳进去，按 `Ctrl+d` 往下读半屏。在 macOS 上按 `Ctrl+-` 回到调用处，按 `Ctrl+Shift+-` 再回到定义。连续追了几层，就按几次返回。

| 动作 | 快捷键 |
| --- | --- |
| 在当前位置预览定义 | macOS 用 `Option+F12`，看完按 `Esc` |
| 跳到定义、实现、类型定义 | `gd`、`gI`、`gy` |
| 找引用、上游调用者、下游被调用项 | `gr`、`gai`、`gao` |
| VS Code 跳转历史后退 / 前进 | macOS 用 `Ctrl+-` / `Ctrl+Shift+-`，Windows 用 `Alt+Left` / `Alt+Right`，Linux 用 `Ctrl+Alt+-` / `Ctrl+Shift+-` |
| Vim 跳转列表后退 / 前进 | Normal 模式下用 `Ctrl+o` / `Ctrl+i` |
| 搜索当前文件的符号 | `Space s s` |
| 搜索工作区符号 | `Space s S`，macOS 也可直接按 `Cmd+T` |
| 按文件名打开文件 | `Space Space` |
| 搜索当前文件的文本 | `/关键词`，再用 `n` / `N`。光标在词上时可按 `*` |
| 下翻 / 上翻半屏、把当前行放在屏幕中央 | `Ctrl+d` / `Ctrl+u`、`zz` |
| 跳到配对的括号或花括号 | `%` |
| 切换禅模式 | `Space u z` |

`gd` 调用的是 VS Code 的「转到定义」。要沿这条路径返回，优先用 VS Code 的跳转历史。平台默认键见 [VS Code 快捷键参考](https://code.visualstudio.com/docs/reference/default-keybindings)。

Leader 组合键等待下一键的时间是 1000 ms。组合键超时后，单独输入的大写 `S` 在 Normal 模式会清空当前行并进入插入模式。如果这是最后一次编辑，按 `Esc`、`u` 即可撤销。

## Normal 模式

### 编辑与基础操作

| 快捷键 | 动作 |
| --- | --- |
| `Esc`、`Space u r` | 清除搜索高亮 |
| `j`、`k` | 按屏幕显示行下移、上移，分别映射到 `gj`、`gk` |
| `Alt+j`、`Alt+k` | 将当前行下移、上移 |
| `Ctrl+Space` | 扩大语法选区 |
| `g x` | 打开光标处的链接 |
| `K`、`Space K`、`Space c d` | 显示悬浮信息 |
| `Space f n`、`Space .` | 新建未命名文件 |
| `Space l`、`Space c m` | 打开扩展视图 |
| `Space L` | 显示当前版本的发行说明 |
| `Space ?`、`Space s k` | 打开键盘快捷键设置 |
| `Space n`、`Space s n l`、`Space s n h`、`Space s n a` | 显示通知列表 |
| `Space u n`、`Space s n d` | 清空通知 |
| `g s a`、`g s d`、`g s r` | 分别映射到 `ys`、`ds`、`cs`，用于添加、删除、替换包围符 |
| `g c o`、`g c O` | 在下方、上方新建一行，执行 `gcc` 后进入行尾插入 |

### 编辑器标签页

| 快捷键 | 动作 |
| --- | --- |
| `H`、`[ b` | 切到上一个编辑器 |
| `L`、`] b` | 切到下一个编辑器 |
| `[ B`、`] B` | 将标签页在当前组内左移、右移 |
| `Space b b`、`` Space ` `` | 切回当前组里上一个最近使用的编辑器 |
| `Space b d` | 关闭当前编辑器 |
| `Space b D` | 关闭当前组的编辑器及该组 |
| `Space b o` | 关闭其他编辑器 |
| `Space b i` | 关闭未修改的编辑器 |
| `Space b p` | 固定当前编辑器 |
| `Space b P` | 关闭未固定的编辑器 |
| `Space b r`、`Space b l` | 关闭当前标签页右侧、左侧的编辑器 |
| `Space b j`、`Space ,`、`Space f b`、`Space f B` | 显示全部已打开的编辑器 |

### 分屏与编辑器组

| 快捷键 | 动作 |
| --- | --- |
| `Ctrl+h`、`Ctrl+j`、`Ctrl+k`、`Ctrl+l` | 向左、下、上、右切换工作台焦点 |
| `Space w h`、`Space w j`、`Space w k`、`Space w l` | 聚焦左、下、上、右的编辑器组 |
| `Space w w`、`Space Tab ]` | 聚焦下一组 |
| `Space Tab [` | 聚焦上一组 |
| `Space Tab f`、`Space Tab l` | 聚焦第一组、最后一组 |
| `Space Tab Tab` | 在右侧新建编辑器组 |
| `Space -`、`Space w s`、`Space w -` | 向下拆分编辑器 |
| `Space \|`、`Space w v`、`Space w \|` | 向右拆分编辑器 |
| `Space w d`、`Space w c`、`Space Tab d` | 关闭当前组内的编辑器 |
| `Space w =` | 均分编辑器组宽度 |
| `Space w m`、`Space u Z` | 切换当前组的最大化状态 |

### 文件与搜索

| 快捷键 | 动作 |
| --- | --- |
| `Space Space`、`Space f f`、`Space f F`、`Space f g` | 快速打开文件 |
| `Space f c` | 打开用户设置 JSON |
| `Space f r`、`Space f R`、`Space f p`、`Space q s`、`Space q S`、`Space q l` | 打开最近使用的文件和工作区 |
| `Space e`、`Space f e` | 打开资源管理器 |
| `Space E`、`Space f E` | 在资源管理器中定位当前文件 |
| `Space f t`、`Space f T` | 切换集成终端 |
| `Space /`、`Space s /`、`Space s B`、`Space s g`、`Space s G`、`Space s w`、`Space s W` | 在文件中搜索，均调用同一命令 |
| `Space s b` | 在当前编辑器中查找 |
| `Space :`、`Space s c`、`Space s C` | 打开命令面板 |
| `Space s R` | 打开搜索视图 |
| `Space s r` | 在文件中替换 |
| `Space s s`、`Space s S` | 搜索当前文件符号、工作区符号 |
| `Space s h` | 打开 VS Code 文档 |
| `Space s t`、`Space s T`、`Space x t`、`Space x T` | 按正则搜索 `TODO`、`FIXME`、`HACK`、`BUG`、`WARN`、`PERF`、`NOTE` |

### 代码导航与操作

跳转、调用层级等功能取决于当前语言的支持。

| 快捷键 | 动作 |
| --- | --- |
| `g d`、`g D` | 跳转到定义、声明 |
| `g r`、`g I`、`g y` | 查看引用、跳转到实现、跳转到类型定义 |
| `g K` | 显示参数提示 |
| `g a i`、`g a o` | 显示调用者、被调用项 |
| `] ]`、`Alt+n` | 跳到下一个高亮引用 |
| `[ [`、`Alt+p` | 跳到上一个高亮引用 |
| `Space c a`、`Space c A` | 打开快速修复、源代码操作 |
| `Space c c`、`Space c C` | 显示当前行的 CodeLens |
| `Space c f`、`Space c F` | 格式化整个文档 |
| `Space c r` | 重命名符号 |
| `Space c R` | 在资源管理器中定位当前文件并重命名 |
| `Space c o` | 整理导入 |
| `Space c l` | 切换输出面板 |
| `Space c s` | 聚焦大纲 |
| `Space c S` | 打开引用查找视图 |

### 诊断与搜索结果

| 快捷键 | 动作 |
| --- | --- |
| `] d`、`] e`、`] w` | 跳到下一条诊断，三个键调用同一命令 |
| `[ d`、`[ e`、`[ w` | 跳到上一条诊断，三个键调用同一命令 |
| `] q`、`[ q` | 聚焦下一个、上一个搜索结果 |
| `Space x x`、`Space x X`、`Space x L`、`Space x l`、`Space x Q`、`Space x q`、`Space s d`、`Space s D` | 打开「问题」面板 |

### Git

| 快捷键 | 动作 |
| --- | --- |
| `Space g g`、`Space g G`、`Space g s`、`Space g i`、`Space g p` | 打开源代码管理视图 |
| `Space g S` | 显示 stash 列表（GitLens） |
| `Space g L`、`Space g l` | 显示仓库提交历史（GitLens） |
| `Space g f` | 显示当前文件的提交历史（GitLens） |
| `Space g b`、`Space g h b` | 切换当前行的 blame（GitLens） |
| `Space g h B` | 切换整个文件的 blame（GitLens） |
| `Space g B` | 在远程仓库中打开当前文件（GitLens） |
| `Space g Y` | 复制当前文件在远程仓库中的链接（GitLens） |
| `Space g d`、`Space g h d` | 打开文件改动的 diff |
| `Space g D`、`Space g h D` | 与上一版本比较（GitLens） |
| `] h`、`[ h` | 跳到下一个、上一个改动 |
| `Space g h p` | 显示下一处改动的内联 diff |
| `Space g h s`、`Space g h u` | 暂存、取消暂存选中的改动范围 |
| `Space g h r` | 撤销选中的改动范围 |
| `Space g h S` | 暂存文件改动 |
| `Space g h R` | 执行 VS Code 的「丢弃更改」命令 `git.clean` |

### 界面与窗口

| 快捷键 | 动作 |
| --- | --- |
| `Space u w` | 切换自动换行 |
| `Space u b` | 在浅色、深色主题之间切换 |
| `Space u C` | 选择颜色主题 |
| `Space u i`、`Space u I` | 检查光标位置的语法作用域 |
| `Space u g` | 切换空白字符显示 |
| `Space u z` | 切换禅模式 |
| `Space q q` | 关闭 VS Code 窗口 |

### 调试与测试

| 快捷键 | 动作 |
| --- | --- |
| `Space d b`、`Space d B` | 切换断点、设置条件断点 |
| `Space d c`、`Space d l`、`Space d a` | 继续调试、启动调试、选择配置并启动调试 |
| `Space d C` | 运行到光标 |
| `Space d i`、`Space d o`、`Space d O` | 单步进入、跳出、跳过 |
| `Space d P`、`Space d t` | 暂停、停止调试 |
| `Space d r`、`Space d u` | 切换调试控制台、打开调试视图 |
| `Space d e` | 将选中内容发送到调试控制台 |
| `Space t t`、`Space t T` | 运行当前文件的测试、运行全部测试 |
| `Space t r`、`Space t l` | 运行光标处的测试、重新运行上次测试 |
| `Space t s` | 聚焦测试视图 |
| `Space t o`、`Space t O` | 显示最近的测试输出 |
| `Space t S` | 取消测试运行 |
| `Space t d` | 调试光标处的测试 |

## Visual 模式

| 快捷键 | 动作 |
| --- | --- |
| `j`、`k` | 按屏幕显示行向下、向上移动选区端点 |
| `Alt+j`、`Alt+k` | 将选中行下移、上移 |
| `>`、`<` | 增加、减少缩进，随后用 `gv` 恢复选区 |
| `Ctrl+Space`、`Backspace` | 扩大、缩小语法选区 |
| `a g`、`i g` | 通过 `ggVG` 选择整个文件 |
| `g s a` | 映射到 `S`，给选区添加包围符 |
| `Space s r` | 在文件中替换 |
| `Space s w`、`Space s W` | 在文件中搜索 |
| `Space c a` | 打开快速修复 |
| `Space c c` | 显示当前行的 CodeLens |
| `Space c f`、`Space c F` | 格式化选区 |
| `Space g B`、`Space g Y` | 打开远程文件、复制远程文件链接（GitLens） |
| `Space g h s`、`Space g h r` | 暂存、撤销选中的 Git 改动范围 |
| `Space d e` | 将选中内容发送到调试控制台 |

## Insert 模式

| 快捷键 | 动作 |
| --- | --- |
| `Alt+j`、`Alt+k` | 将当前行下移、上移 |
| `Ctrl+k` | 显示参数提示 |

## VS Code 工作台键位

下列绑定来自独立的 [keybindings.json](../modules/vscode/keybindings.json)。

| 快捷键 | 动作 |
| --- | --- |
| `Up Down` | 在支持多选的列表中依次按上、下方向键，向下扩展选区 |
| `Shift+Down` | 移除列表里默认的向下扩展选区绑定 |
| `Shift+Enter` | 终端有焦点时发送反斜杠和 CRLF |
| `Cmd+L` | 在 macOS 上调用 `chatgpt.addToThread`，需要对应扩展 |

`vim.handleKeys` 将 `Ctrl+a`、`Ctrl+b`、`Ctrl+c`、`Ctrl+e`、`Ctrl+f`、`Ctrl+n`、`Ctrl+p`、`Ctrl+x`、`Ctrl+y`、`Ctrl+z` 交给 VS Code 的快捷键系统。实际动作取决于当前焦点和键位设置。
