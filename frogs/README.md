# I picked a frog. I got a koala. 🐨

[**Download the four skins · 下载四蛙皮肤包**](https://github.com/DCopyCat/Batates/raw/refs/heads/waibu/frogs/WAIBU-Batates-Skins.zip) · [Skin PR #4](https://github.com/yosefahab/Batates/pull/4) · [Loader fix #3](https://github.com/yosefahab/Batates/pull/3)

![Four pixel frogs on a moonlit pier, shown together in a browser preview](preview.gif)

I used Sharven’s pixel editor to give the four frogs from WAIBU a home in Youssef’s desktop pet app. When I tested them from source, every single frog came out a koala. Batates found its example folder and stopped looking. One extra check later, Finn showed up with his coffee.

用 Sharven 的画笔给 Youssef 的桌宠画了四只蛙。从源码启动，选谁都是考拉。原来程序找到示例目录就停了，没看里面有没有这只蛙。多查了一步，Finn 终于端着咖啡来了。

[WAIBU](https://waibu.app/en) · [Batates](https://github.com/yosefahab/Batates) v0.2.0 · [.pxl](https://github.com/sharvenp/pxl)

Pick one for your desktop. Finn brought coffee, Felix forgot to take off his work badge, Frank drew you a heart and Floyd is still reading.

四只蛙里选一位上班。Finn 带了咖啡，Felix 忘了摘工牌，Frank 正在画一颗心，Floyd 还在看书。

| Skin · 皮肤 | Config · 配置 |
| --- | --- |
| Finn | `skin = "finn"` |
| Felix | `skin = "felix"` |
| Frank | `skin = "frank"` |
| Floyd | `skin = "floyd"` |

## Install · 安装

1. Quit Batates. Copy the desired folder, for example `finn`, into the directory below. You should have `skins/finn/skin.ron` and `skins/finn/sheet.png`. If you have a skin with the same name, back it up first.
2. Set `skin` under the existing `[app]` section of your [Batates config](https://github.com/yosefahab/Batates#configuration). Add the section if it is missing. Restart Batates.
3. To switch back, restore your old setting or use `skin = "koala"`.

1. 退出 Batates，选一个文件夹（例如 finn），整个复制到下方对应的目录。如果有同名皮肤，请先备份。
2. 在 [Batates 的配置文件](https://github.com/yosefahab/Batates#configuration) 中找到或新建 `[app]`，修改下方的 skin 值，然后重启。别重复添加 `[app]`。
3. 想换回去时恢复原配置，或设为 `skin = "koala"`。

- Windows · `%APPDATA%\batates\batates\data\skins\`
- macOS · `~/Library/Application Support/com.batates.batates/skins/`
- Linux · `$XDG_DATA_HOME/batates/skins/` (default · 默认 `~/.local/share/batates/skins/`)

```toml
[app]
skin = "finn"
```

For a source checkout of v0.2.0, place the selected folder in `assets/skins/`. See [the lookup fix](https://github.com/yosefahab/Batates/pull/3). The desktop app uses one skin at a time. The four together appear in a separate browser preview. The package contains only skins and documentation. No installer. No Windows hardware test.

如果用 v0.2.0 源码运行，请把所选文件夹放进仓库的 `assets/skins/`。详见[目录查找修复](https://github.com/yosefahab/Batates/pull/3)。原生程序每次选择一种皮肤，四蛙同屏是单独制作的浏览器演示。包内只有皮肤、说明和许可文件，Windows 桌面未实机验证。

## Credits · 制作

Ray / WAIBU, using Codex and Sharven's .pxl for Youssef's Batates. The four PNG sprite sheets and their skin.ron manifests in this pack are released under the [MIT License](LICENSE). [Skin contribution](https://github.com/yosefahab/Batates/pull/4).

本包中的四张 PNG 图集和四份 skin.ron 配置采用 MIT 许可。欢迎修改和分享，分发时请保留版权及许可声明。
