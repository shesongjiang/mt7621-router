# 基于 MT7621 无线路由器

> **作者声明**
>
> 本仓库是该开源硬件项目的 GitHub 文档仓库,完整 EDA 工程文件托管在[嘉立创开源硬件平台](https://oshwhub.com/ssj1322320585/ji-yu-MT7621you-xian-wang-guan)。
> 项目本着分享精神开源,仅供学习交流与硬件参考;若你参考本设计、修改或进行二次开发,请在你的项目说明中附上以下原始链接,尊重原作者劳动成果:
>
> - 原始 GitHub 仓库:<https://github.com/shesongjiang/mt7621-router>
> - 立创开源项目:<https://oshwhub.com/ssj1322320585/ji-yu-MT7621you-xian-wang-guan>
>
> 本项目采用 GPL 3.0 协议开源,二次开发必须遵循对应开源协议,保持开源和免费。
> 如有疑问、交流或合作意向,请联系作者邮箱:1322320585@qq.com

> **立创开源平台项目地址(含完整 EDA 工程、附件资料):**
> <https://oshwhub.com/ssj1322320585/ji-yu-MT7621you-xian-wang-guan>

基于 MT7621 芯片的路由器硬件,配备 3 个千兆 LAN 口、1 个千兆 WAN 口、1 个 USB 接口和 1 个 SFP 接口,可作为高性能、多功能的家庭或小型办公室路由器使用。

## 硬件配置

- CPU:MT7621 芯片
- 3 × 千兆 LAN 口
- 1 × 千兆 WAN 口
- 1 × USB 口
- 1 × SFP 口

## 软件配置

- OpenWrt 开源系统

## 开源协议

**GPL 3.0** — 只要在工程项目中使用了 GPL 协议下的产品,那么这个工程项目必须采用 GPL 协议,必须开源和免费。

## 项目属性与进度

- 本项目为首次公开,为本人原创项目,未曾在别的比赛中获奖
- 2023-10-12:硬件已完成,软件已成功启动
- 演示视频:<https://b23.tv/xzkIfzs>

## 设计原理

![](images/xCVdgud7XVeIlHVdcLwNJEjaeKoJGXqwo31vQnr8.png)

## 硬件说明

### 电源部分

电源接口一个 DC 头和一个 Type-C,使用 2 个 DC-DC(12V→5V、5V→3.3V)。由于使用 MT7621 模块,只需 2 路电源。

1. **接口部分**:DC 口直接输入 9V-12V 都可以;Type-C 输入 5V,随便一个 5V 充电器即可,没有加协议 IC,减少一路 DC-DC 损耗

   ![](images/LUeevkBQQLkjrFdL7riS6Gst5Fw0L05HWzfSiYIG.png)

2. **DC-DC 电路**:使用 TPS563201DDCR 实现 BUCK 电路,转 5V 和 3.3V。注意 3.3V 电感按手册选 2.2uH,5V 需 3.3uH

   ![](images/JYz6J2N8lXVnWMXp0HETy6Pw02bsdcywbvvwynse.png)
   ![](images/nQjawpTpQzp6bDLuCaWK4ur0wR5shk7vAr1RBVHB.png)

3. **复位电路**:轻触开关直接接入模块 RST 引脚

   ![](images/2prvhRQpqkse4kAZkdXLWlhXHAHBf6WD59gbvEsX.png)

4. **网口电路**:变压器一体的 RJ45 网口,双 LED 并联

   ![](images/5aPFupQgOiiPr26t3Tt3YZ4mytVYhTfu33qVqo6U.png)

5. **Mini-PCIE 电路**:标准 Mini-PCIE 接口,接入一组 PCIe、USB 口;LED 为无线网卡指示灯,无线网卡正常启动时点亮

   ![](images/t0O9kYGm2kd1ZVnGXqW0v4ySjMil3xmMl3y8Cf04.png)

6. **SFP 接口电路**:使用 RTL8211FSI-VS-CG 实现 SFP 接入网口,速率最高支持 1000M;SFP 的 I2C 接口目前未使用,目的是为以后软件直接实现 PON 功能

   ![](images/3lbaWwrVoo4tI1IEIV3rG6Hb2EPSUg7WQ8GRYmaQ.png)
   ![](images/BJ9QJRheZLcoQaabpZK9L9PXStiASHj421OCNzd4.png)

7. **USB 电路**:标准 USB 3.0 接口,增加磁珠减少干扰

   ![](images/JnUP5RgE4294FmBSqosdKHlTD6lqyn7gguW0t6gy.png)

## 软件说明

> 注意:
> 1. 不要用 root 用户进行编译
> 2. 国内用户编译前最好准备好魔法
> 3. 默认登陆 IP 192.168.1.1,密码 password

### 编译命令

1. 装好 Linux 系统(推荐 Debian 11 或 Ubuntu LTS)

2. 安装编译依赖:

```bash
sudo apt update -y
sudo apt full-upgrade -y
sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential \
  bzip2 ccache cmake cpio curl device-tree-compiler fastjar flex gawk gettext gcc-multilib g++-multilib \
  git gperf haveged help2man intltool libc6-dev-i386 libelf-dev libglib2.0-dev libgmp3-dev libltdl-dev \
  libmpc-dev libmpfr-dev libncurses5-dev libncursesw5-dev libreadline-dev libssl-dev libtool lrzsz \
  mkisofs msmtp nano ninja-build p7zip p7zip-full patch pkgconf python2.7 python3 python3-pyelftools \
  libpython3-dev qemu-utils rsync scons squashfs-tools subversion swig texinfo uglifyjs upx-ucl unzip \
  vim wget xmlto xxd zlib1g-dev python3-setuptools
```

3. 下载源代码,更新 feeds 并选择配置:

```bash
git clone https://github.com/coolsnowwolf/lede
cd lede
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
```

4. 下载 dl 库,编译固件(-j 后是线程数,第一次编译推荐单线程):

```bash
make download -j8
make V=s -j1
```

二次编译:

```bash
cd lede
git pull
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
make download -j8
make V=s -j$(nproc)
```

如需重新配置:

```bash
rm -rf ./tmp && rm -rf .config
make menuconfig
make V=s -j$(nproc)
```

编译完成后输出路径:`bin/targets`

menuconfig 配置参考:

![](images/pQSSm3BIlcAFdLfnXa5J1Vz4Q4kSQr2IOX1vgGde.png)

> 注意:使用 lede 编译需要在 `target/linux/ramips/image/mt7621.mk` 中找到 AP-MT7621 型号,添加 `$(Device/uimage-lzma-loader)`;使用无线需加上 MT7612E 驱动编译。编译无线驱动时需要添加 WPAD 软件,否则系统可识别网卡但不广播 SSID。

## 实物展示

- 演示视频:<https://b23.tv/xzkIfzs>

![](images/p0KKQFFUkftOCQ9Znu01bPKkwYjlApgFIqx12qBX.png)

## 工程文件

完整的嘉立创 EDA 工程(SCH/PCB/BOM 等)请在立创开源平台项目页登录后查看并下载:

<https://oshwhub.com/ssj1322320585/ji-yu-MT7621you-xian-wang-guan>
