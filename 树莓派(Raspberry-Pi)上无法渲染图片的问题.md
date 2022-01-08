典型报错为 

```
render： genshin-overview 功能绘图失败：Error: Failed to launch the browser process! spawn chromium ENOENT
```

因为 Raspbian 自带的 `chromium` 版本过于老旧（ V90 之后的版本一直 build fail 也没人管），切换到 `chromium-browser` 即可正常使用

```
sudo apt install chromium-browser
```