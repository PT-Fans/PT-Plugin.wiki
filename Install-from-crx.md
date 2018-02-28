# 从安装包安装
1. 前往 [发布页](https://github.com/ronggang/PT-Plugin/releases) 下载最新的 `crx` 文件；
2. 将 `crx` 文件拖放至 `Chrome` 即可完成安装；

但该方法在新版的浏览器下，不能直接启用，需要在启动 `Chrome` 时增加额外的参数，方法如下：
* 鼠标右击 `Chrome` 浏览器桌面快捷方式；
* 选择 `属性` -> `快捷方式`；
* 然后在 `目标` 框最后添加参数 ` --enable-easy-off-store-extension-install` ，注意`--`前边有个空格；
* 点击确定，然后重新打开 `Chrome` 就可以正常启用了。