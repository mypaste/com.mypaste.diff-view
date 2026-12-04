# 高亮对比

MyPaste extension `com.mypaste.diff-view` (version `3.4.4`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「高亮对比」即可打开。

把这条文本与屏幕上相邻的一条文本逐行对照：先对齐整行，再只标出真正改动的词。也可以从设置里单独打开，两侧都由自己输入；剪切坞的快捷键把它开成独立窗口，并带入当前选中的记录。对比在本机完成，不联网；作为条目打开时只读相邻的一条文本。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo at commit `2af6675ab1473c9e38146ea0b6da68256a293440`. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `run.sh`, `src/`, `panel.html`, or `run`: package implementation.

## Build

```bash
bun install
bun run build
```

The generated `preview.html` is intentionally ignored; edit `src/preview.html` and `src/main.ts` instead.

## 致谢

对齐与词级高亮的思路参考 OmniDiff（AGPL-3.0-only）：https://github.com/ivankovic/omnidiff 。本扩展的实现是独立写的，不含其源码。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
