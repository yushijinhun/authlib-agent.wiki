## 皮肤以及披风的存储
在[Manager API](https://github.com/to2mbn/authlib-agent/wiki/Manager-API)中提到了皮肤(skin)以及披风(cape)还有elytra(1.9预览版), 这些属性其实是指向皮肤, 披风和elytra的url. 对于皮肤和披风的存储有以下约定:
* 使用PNG格式
* 文件名应为皮肤/披风的SHA-256校验和

> 目前无法确定文件名的生成方法。从其用途来看应为文件内容的摘要，但其长度(61字符的HEX字符串)不属于任何已知Hash算法。
> 如果使用SHA-256作为文件名的生成方法，由于长度不同，不会与Mojang的文件名发生冲突，因此是可行的。


例如, 以下url是符合约定的:
```
http://textures.example.com/5d671a97d505ec6f6f34bd0b78a21f9e63b1e734
http://textures.example.com/5d/5d671a97d505ec6f6f34bd0b78a21f9e63b1e734
https://example.com/skin/5d/5d671a97d505ec6f6f34bd0b78a21f9e63b1e734
```

以下url是不符合约定的:
```
http://textures.example.com/5d671a97d505ec6f6f34bd0b78a21f9e63b1e734.png // 文件名应是SHA-1校验和, 但这里最后多了一个.png
https://textures.example.com/skin?player=testuser // 这里文件名就变成了skin, 会导致minecraft的材质缓存错误
```

## 披风的格式
对于披风有以下约定:
* 图像大小应为64x32
* 若原图像大小不足64x32, 则多余部分使用透明像素补全

例如[这个mojang的披风](http://hydra-media.cursecdn.com/minecraft.gamepedia.com/archive/8/8c/20150930182011!Mojang_cape.png)就不满足上述要求, 它是22x17的, 不能作为cape, 需要用透明像素把图像补足64x32.

下面给出一段java代码作为示例, 可以把图像补足到64x32.
```java
void convertCape(File srcFile, File destFile) throws IOException {
	BufferedImage src = ImageIO.read(srcFile);
	BufferedImage dest = new BufferedImage(64, 32, BufferedImage.TYPE_INT_ARGB);
	Graphics2D g = dest.createGraphics();
	g.setColor(new Color(0, 0, 0, 0));
	g.fillRect(0, 0, dest.getWidth(), dest.getHeight());
	g.drawImage(src, 0, 0, null);
	g.dispose();
	ImageIO.write(dest, "PNG", destFile);
}
```

## elytra的格式
16w06a之后的版本才支持elytra, 一些elytra的材质可以在[这里](http://www.minecraftyard.com/elytra-wings-textures)找到.

## authlib的材质白名单机制
较高版本的authlib引入了材质白名单机制, 防止从未经授权的域名下载材质. authlib-agent提供了对此白名单的修改, 可以对[configure.sh](https://github.com/to2mbn/authlib-agent/blob/master/configure.sh)中的`AGENT_SKIN_DOMAINS`进行配置. 填写在`AGENT_SKIN_DOMAINS`中的域名后缀将被添加到authlib的材质白名单. 白名单中默认包含下面的两项mojang的域名后缀:
```
.minecraft.net
.mojang.com
```
假如我提供皮肤和披风的域名是textures.example.com, 那么我需要将`AGENT_SKIN_DOMAINS`填写成`.example.com`或`textures.example.com`.

假如我的皮肤由skin.exmaple.com提供, 披风由cape.example.com提供, 那么我需要将`AGENT_SKIN_DOMAINS`填写成`.example.com`或`skin.example.com|cape.exmaple.com`.