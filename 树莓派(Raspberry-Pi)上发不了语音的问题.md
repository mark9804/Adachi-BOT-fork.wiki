典型报错为 
`音频转码到amr失败，请确认你的ffmpeg可以处理此转换`； 和
`Automatic encoder selection failed for output stream #0:0. Default encoder for format amr (codec amr_nb) is probably disabled. Please choose an encoder manually.`

树莓派自带的 `ffmpeg` 没有启用 `libopencore_amrnb` 库，你需要自己编译一个 `ffmpeg`。

步骤如下。

## 1. 安装依赖

```bash
sudo apt install build-essential libxvidcore-dev libx264-dev libmp3lame-dev
sudo apt build-dep ffmpeg
```

### 1.1 添加src源
```bash
sudo nano /etc/apt/sources.list
```
然后把里面的 `deb-src` 那行的注释去掉，保存

```bash
sudo apt update
apt-get source ffmpeg
cd ffmpeg-*
```

## 2. 卸载官方源的 ffmpeg

```
sudo apt autoremove ffmpeg
```

## 3. 编译并安装 ffmpeg

```bash
./configure --enable-nonfree --enable-gpl --enable-libx264 --enable-zlib --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-version3
sudo make install
```
在我自己的 Raspberry Pi 4 Model B 4GB RAM 版本上，编译大概需要35分钟左右。
![image](https://user-images.githubusercontent.com/9006264/147684337-7ddc15e7-79a3-43a2-bc94-414253077682.png)

至此发送语音功能应该可以正常使用了