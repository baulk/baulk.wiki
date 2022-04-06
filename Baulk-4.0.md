## Baulk 4.0.2 News

+  Add wind -Streamlined file download tool
+  Improve unscrew 7z support
+  baulk/unscrew Appx is now Test Signed: [baulk-debug.cer](https://github.com/baulk/baulk/blob/master/msix/baulk-debug.cer)
+  chromium zlib sync zlib 1.2.12
+  baulk-exec supports the `--` parameter as a flag to start parsing subcommands

## Baulk 4.0 News

Baulk 4.0 adds a vfs mechanism to avoid mixing program data and installed packages when installing packages. It also adds the following features: 

- Better **VFS** design
- More C++20/23 experience
- Better file extraction experience, add `baulk extract` command.
- Limited compatibility with scoop manifest (Compatibility mode operation, with certain limitations) 
- baulk breakpoint download support
- Integrate a better memory allocator, such as mimalloc
- baulk brand command (such as neofetch)
- Add a simple GUI extract command `unscrew`, ProgressBar base of `IProgressDialog`, support Windows 11 menu.
- Windows 11 context menu support

Note: since there is no developer account, the user needs to generate a signature and install the integrated windows 11 context menu.
在 Baulk 4.0 中，我们添加了 VFS 机制，改进了包管理器并改进或提供了如下功能

- 更好的 **VFS** 设计
- 代码更多的使用 C++20/23 风格编写
- 更好的文件解压体验, 新增 `baulk extract` 命令.
- 对 scoop manifest 的有限兼容 (兼容模式，无法使用 baulk 高级特性)。
- baulk 有限断点下载支持。
- 集成内存管理器 mimalloc，改进解压缩时的内存分配。
- 添加 baulk brand 命令 (类似 neofetch)
- 添加图形化文件解压命令 `unscrew`，进度条基于 `IProgressDialog`，支持添加到 Windows 11 菜单。
- baulk-terminal Windows 11 上下文菜单支持。

注意：由于没有开发者账号，集成 Windows 11 上下文菜单需要用户自己去生成签名并安装。

