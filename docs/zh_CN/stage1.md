# 第一阶段

## 谜题的入口
2024年4月27日，明日方舟发布了[游戏概念宣传PV-4](https://www.bilibili.com/video/BV1VC411H78i/)，由于有在PV中藏解谜的传统，大家立刻开始在视频中寻找蛛丝马迹，一些明显的线索很快就被发现，但谜题的入口仍然未知。

直到第二天，有人在[森空岛版](https://www.skland.com/article?id=1791684)的3:08附近，发现了一些非常暗淡的点状图案。

>没有特殊说明，本文档中使用的PV4画面以最清晰的[微博2K版](https://weibo.com/6279793937/ObHllF4sU)为准。但由于该版疑似有压制问题导致这里的ITA2码看不清，因此这里使用[森空岛版](https://www.skland.com/article?id=1791684)。

![](../img/ITA2-原图-《明日方舟》游戏概念宣传PV-4%20-%20明日方舟%20-%20森空岛.ts_20250417_231409.663.jpg)

截图并提亮后，可以发现这是ITA2码，也叫国际电报码，用于在电传打字机中的打孔纸带上存储信息。两边的大点也就代表着纸带上的孔，而中间的小点则是用于定位和判断纸带的方向。

![](../img/ITA2-处理-《明日方舟》游戏概念宣传PV-4%20-%20明日方舟%20-%20森空岛.ts_20250417_231409.663.jpg)

ITA2 码有一共五位，中间用一个 · 隔开。通常来说最低为 1 在右侧，最高位 5 在左侧。也就是说如果竖着读，三个点放在左侧，两个点在右侧：

>一些特殊情况下也可能会反过来

```
543 21
000·00
```

而横着读的话就是两个点在上面，三个点在下面。

将点视为 1，空白视为 0，将图像转换为数字：
```
001·01
100·00
000·11
011·00
010·01
110·01
101·01
101·00
000·01
010·10
001·01
001·10
010·01
000·01
```

随后按照方向对照查找表即可解码出文字：`standbyherside`

>FS 与 LS 用于在字母与数字符号间切换。在当前我们无法得知使用哪种模式时，可以分别进行尝试。

ITA2 码表：[^ITA2]

[^ITA2]: [Baudot code-wikipedia](https://en.wikipedia.org/wiki/Baudot_code#ITA2)

| LSB on Right | LSB on Left | ITA2 字母 | ITA2 数字符号 |
| --- | --- | --- | --- |
| 000·00 | 00·000 | Null | Null |
| 010·00 | 00·010 | Carriage return	| Carriage return	|
| 000·10 | 01·000 | Line feed | Line feed |
| 001·00 | 00·100 | 空格 | 空格 |
| 101·11 | 11·101 | Q | 1 |
| 100·11 | 11·001 | W | 2 |
| 000·01 | 10·000 | E | 3 |
| 010·10 | 01·010 | R | 4 |
| 100·00 | 00·001 | T | 5 |
| 101·01 | 10·101 | Y | 6 |
| 001·11 | 11·100 | U | 7 |
| 001·10 | 01·100 | I | 8 |
| 110·00 | 00·011 | O | 9 |
| 101·10 | 01·101 | P | 0 |
| 000·11 | 11·000 | A | – |
| 001·01 | 10·100 | S | ' |
| 010·01 | 10·010 | D | WRU? *(Who are you?)*|
| 011·01 | 10·110 | F | ! |
| 110·10 | 01·011 | G | & |
| 101·00 | 00·101 | H | £ |
| 010·11 | 11·010 | J | Bell |
| 011·11 | 11·110 | K | ( |
| 100·10 | 01·001 | L | ) |
| 100·01 | 10·001 | Z | + |
| 111·01 | 10·111 | X | / |
| 011·10 | 01·110 | C | : |
| 111·10 | 01·111 | V | = |
| 110·01 | 10·011 | B | ? |
| 011·00 | 00·110 | N | , |
| 111·00 | 00·111 | M | . |
| 110·11 | 11·011 | FS（切换到数字符号） | *保留* |
| 111·11 | 11·111 | *保留* | LS（切换到字母/删除） |


结合点状信息前面的 http:// 提示以及[之前解谜的经验](https://prts.wiki/w/ORACLE_DATABASE/index/pv3#线索01)，将这段文字加到明日方舟官网链接的后面，即可进入[解谜网站](https://ak.hypergryph.com/standbyherside/)。

而进入网站的第二种方式[^standbyherside-way2]在几周后被解出，将视频2:30左右电视机上逐渐消失的黑色方块记录下来，将其叠加之后可以发现，其实这也是相同的ITA2码，只不过把点换成了方块。

[^standbyherside-way2]: [交叉验证已确认-森空岛-FUTURE攻坚组](https://www.skland.com/article?id=1944750)

>叠加后
>![](../img/ITA2-电视格子叠加3.jpg)

>叠加+打格
>![](../img/ITA2-电视格子叠加4.jpg)

>相同的 ITA2（中间多了空格做分隔）
>![](../img/ITA2-电视格子叠加5.jpg)

进入[网站](https://ak.hypergryph.com/standbyherside/)后，我们可以看到一个填字谜题，七条提示，以及一个可以用于输入用户名和密码的登陆窗口。

一开始的字谜如下所示：

![](https://img.nga.cn/attachments/mon_202404/28/-klbw3Q19e-aq3tK1fT1kSgw-sg.png)

原始页面存档[见此](https://web.archive.org/web/20240428044227/https://ak.hypergryph.com/standbyherside/)

但我们现在知道，实际上这时字谜是有误的，因此在当时解出用户名的过程有很多猜测的成分。关于这一点会在后面详细说明，现在我们先来看看这七条线索。


## 线索

### 线索一
![](../img//hint/hint-1.b8e281.png)

[原始图片链接](https://web.hycdn.cn/arknights/puzzle/standbyherside/assets/images/hint-1.b8e281.png)

线索1是一张图片，图片的左下角有一段代码，而中心似乎是一个代表恒星的图案。将这段代码抄下来然后进行搜索，就能发现这是[ALGOL语言打印Hello World的方式](https://en.wikipedia.org/wiki/ALGOL#ALGOL_68_2)，而这里的World被替换成了[DWDB-221E](https://prts.wiki/w/阿米娅#模组)，“文明的存续”的项目编号。而且单词的长度正好与格子的长度一致，因此，我们可以将Algol填入其中。

经过进一步的搜索，我们可以发现Algol不仅是一种计算机语言的名称，还是[大陵五](https://zh.wikipedia.org/wiki/大陵五)的英文名。另外，在24年7月，这张图片还出现在了萨卡兹肉鸽的网页背景图中，而且与最终的图片有些区别。

>将线索与背景图叠加后：
![](../img/bg-bottom.376679（叠加）.jpg)

按照[画师在微博上的说法](https://weibo.com/2103451920/On4PFhObE)，可能使用的是这张图的早期版本。


### 线索二
![](../img/hint/hint-2.png)

“the spine”，意思是脊髓、脊柱。而下面显然指的是视频中的一个时间点，因此我们回到视频中寻找。需要注意的是，这个时间点是B站版的时间，由于多了个片头，所以实际上是在微博版视频的1:53左右。

![](../img/@明日方舟Arknights%20的个人主页%20-%20微博.mp4_20250930_230334.948.jpg)

在视频的左下角可以很明显的看到一处坐标：
```
09h 27m 35.2433s
-08° 39′ 30.969
```
从格式可以看出这是天球坐标。


??? abstract "这里有一个关于天球与赤道坐标系的简单介绍："

    ![](../img/赤道坐标系-示意图.png)
    [^Equatorial-coordinate-system]

    [^Equatorial-coordinate-system]: [Equatorial coordinate system-wikipedia](https://en.wikipedia.org/wiki/Equatorial_coordinate_system)

    与经纬度类似，在赤道坐标系中，使用赤经和赤纬来确定天体在天空中的位置。我们可以想象，将地面上的经纬度网格放大到天空中，形成包裹在地球外的一层球体，并将全部的星星都投影在这层球体上，我们叫它天球，之后将地球上的赤道、南北极点也投影到天球上，分别称为天赤道，北天极和南天极。

    我们知道，在赤道处的纬度为0°，向北或向南纬度逐渐变大，在两极点处到达90°。与之类似，赤纬指的就是天体与天赤道的夹角，向北为正，向南为负。而赤经相对复杂一些，我们画出地球的公转轨道面，其与天球相交形成的圆称为黄道（也就是太阳在天空中穿行的视路径）。可以发现，黄道与天赤道形成了两个交点，太阳经过天赤道继续向北上升的点称为春分点，而另一侧就是秋分点。春分点就是赤经的零点，赤经使用时、分、秒作为单位，向东不断变大，一圈为24h。



将坐标输入到 [Stellarium](https://stellarium.org/zh_CN/) 星图软件中或进行搜索就可以定位到这颗恒星了。即星宿一，Alphard。


### 线索三
![](../img/hint/hint-3.640b28.png)

[原始图片链接](https://web.hycdn.cn/arknights/puzzle/standbyherside/assets/images/hint-3.640b28.png)

提亮后可以看到一些用分号隔开的数字。

![](../img/hint-3.640b28-light.jpg)

这种方式很容易让人联想到 [ASCII]()，解码结果如下：
```
49;48;48;48;48;48;66;67 -> 100000BC
50;48;50;48 -> 2020
110;101;119;32;98;114;97;110;99;104 -> new branch
```

将图片和文字一起搜索就可以找到这篇叫[“Why are there Seven Sisters?"](https://www.researchgate.net/publication/348739456_Why_are_there_Seven_Sisters)的文章，在文章中的图4可以找到线索三的原图。

![](../img/2101.09170-图片-5.jpg)

通过阅读注释我们可以知道这张图片是作者模拟的昴宿七和昴宿增十二在公元前10万年和2020年在人眼中的视觉外观。这两颗恒星位于一个非常著名的星团内，即昴宿星团，也叫七姐妹星团。大部分视力正常的人仅可以裸眼看到昴星团中的六颗亮星：

>昴宿一、昴宿二、昴宿四、昴宿五、昴宿六、昴宿七  
>昴宿增十二肉眼通常不可见

![](../img/昴星园-7.jpg)

然而，在世界上的许多文化中都有着一个关于昴星团“七姐妹”的传说，这篇文章的作者提出了一种可能的解释。星团中的恒星并不是静止的，而是在缓慢运动的。在公元前10万年昴宿七和昴宿增十二的视距离有8.4角分，可以被裸眼分辨。回到线索中，很明显，图片下面的`After 100000 yrs,they would not be able to tell you from me.`就是指的这件事。

到现在，我们已经知道了这两颗恒星的名字，由于题目上有7个空格，因此这里应该填入`pleione`。

然而线索中还有一个`new branch`没用到。经过寻找，在[《明日方舟》五周年庆典活动宣传PV](https://www.bilibili.com/video/BV1J1421R76R/?t=149)中缪尔赛思皮肤新枝的右上角可以找到一些[萨卡兹文字](https://prts.wiki/w/泰拉文字#萨卡兹古文字)（升变文字）：


![](../img/new%20branch.png)

与明日方舟中出现的其他文字类似，萨卡兹文是对拉丁字母和阿拉伯数字的单表替换。换句话说，这些文字实际上都是一种字体，且不区分大小写。因此我们只需要按照对照表就可以将其写成原本语言的形式，唯一需要注意的是这些文字有时会被倒置或者翻转过来书写。于是，我们就可以将上面这段文字写成`ib ahbyp`。

>萨卡兹文字对照表[^terra-language]

[^terra-language]: [泰拉文字-PRTSwiki](https://prts.wiki/w/泰拉文字)

![](../img/萨卡兹文字表.png)

>在集成战略 水月与深蓝之树、探索者的银凇止境中出现的文字的字体可从集成战略的主题网站中抓包得到。但目前为止鹰角网络没有在网站中使用过萨卡兹文的字体，完整的文字在终末地en测试后被解出，[字体项目](https://github.com/lhclbt/Endfield_Font)也是由玩家自制，并非官方版本。文字具体的考据内容可以在[这里](https://bbs.nga.cn/read.php?tid=39014251&rand=85)找到。

>萨卡兹文字与萨卡兹语是不同的，注意区分。上文中的“原本语言”可能是英语、拉丁语、萨卡兹语或其他可能的语言。

原文的右上角还有一个盲文，表示的是数字7或者字母g。[^Braille]
![](../img/盲文.png)

[^Braille]: [盲文-维基百科](https://zh.wikipedia.org/wiki/盲文)

同样，谜面中的这些符号也是盲文。

![](https://img.nga.cn/attachments/mon_202404/28/-klbw3Q19e-aq3tK1fT1kSgw-sg.png)

>与上文的ITA2码类似，盲文在表示字母或数字时需要一个换档码在字母模式与数字模式间切换。然而这里只有一个盲文，我们无法直接得知表示的是哪个。

所以线索里的盲文到底代表7还是g呢？表示的是字母g的话似乎并没有什么特殊的地方，但如果表示的是数字7的话，这种一段乱码加一个数字的形式可以让我们联想到一种经典的古典密码：[凯撒密码](https://zh.wikipedia.org/wiki/凱撒密碼)。凯撒密码将明文中的所有字母都在字母表上向后（或向前）按照一个固定数目进行偏移后替换形成密文，我们尝试将这些字母在字母表上+7或-7，分别得到两串字符：
```
ib ahbyp
+7 pi hoifw
-7 bu tauri
```
搜索后可知后者是[昴宿增十二](https://en.wikipedia.org/wiki/Pleione_(star))的变星名称。因此我们可以进一步确定线索3的答案。


### 线索四
![](../img/hint/hint-4.fcd1aa.png)

[原始图片链接](https://web.hycdn.cn/arknights/puzzle/standbyherside/assets/images/hint-4.fcd1aa.png)

将盒子侧面的数字`7243 8 29194 2 1`抄下来进行搜索，可以发现这是Blur乐队专辑Parklife的编号，专辑中共有16首歌曲。我们发现，之前几条线索的答案都是恒星，而这张专辑中恰好有一首名叫 [Far out](https://163cn.tv/Mu0LyXy) 的歌中提到了许多星星。根据线索3的答案我们可以知道线索4的第二位应该是n，歌词中的 Antares 心宿二正好符合条件。

但是图片周围还有一些数字没有用到，在F组之后在他们的谜题梳理[^team-future-report#1]中给出了一个解释。找到该专辑的封底，将线索中带有数字16的箭头对准专辑中的第十六首歌，左边的箭头指向的就是第八首Far out：
![](../img/parklife_封底叠加_3.17.1.png)

而将图片左边的71/89视为16进制，将其转换为10进制后为113/137。因为在[YouTube电脑版](https://youtu.be/DTd5j6S337s?si=DLlYCh-kFGzYefnR&t=73)上这首歌总长为1:37，左侧的数字提示我们应该到1:13附近寻找答案。正好是我们上面找到的Antares附近。


### 线索五

线索五是一段[音频](https://web.hycdn.cn/arknights/puzzle/standbyherside/assets/audios/hint-5.8891a7.mp3)。

经过对比，与PV4 2:04附近的音频类似。逐帧查看这段视频，可以发现左下角的电视机上闪过一个红三角：
![](../img/@明日方舟Arknights%20的个人主页%20-%20微博.mp4_20251002_010014.857.jpg)

这个电视机以及红三角的形式可以让我们联想到 YouTube 的标志。

随后有一串字符`UC0jG8cS7Azclc9CyclG3iZg`出现了两帧：
![](../img/@明日方舟Arknights%20的个人主页%20-%20微博.mp4_20251002_010027.574.jpg)

将字符串抄写下来在 YouTube 上进行搜索，可以找到这个名叫 `DM01Luk` 的频道，频道于2024年4月26日注册，只上传过一条[视频](https://youtube.com/shorts/p2Aw_H-tYBU?si=HCRyY-K79n640elt)（搬运视频[见此](https://www.bilibili.com/video/BV1v7421f7HE/)），在视频中的皮划艇上我们可以看到答案：CAPELLA，五车二。

![](../img/Capella.jpg)

另外，网站中不断出现的这个小标志也是我们上文提到过的萨卡兹文字的D和M，右下角写着一个01。即频道名 `DM01Luk` 中的 DM01。

>`deco.e59de0.png`  
![](../img/deco.e59de0.png)  
[原始图片链接](https://web.hycdn.cn/arknights/puzzle/standbyherside/assets/images/deco.e59de0.png)


### 线索六

根据线索6的格式可以看出这是HTML码，实际上这部分的HTML码与ASCII相同，按照前文的方法可以解出[GG01](https://prts.wiki/w/CHAR#?_s=GG01)，推进之王的干员编号。回到PV中，在 1:57 附近推进之王的背影这里，闪过了一帧画面，画面最底部有一条横线，右下角写着 Ecliptic，即我们前面提到过的黄道。
![](../img/@明日方舟Arknights%20的个人主页%20-%20微博.mp4_20251002_135251.708.jpg)

画面中心有8个点，其中一个位于黄道上的点被标了出来：
>连线后
![](../img/狮子座.jpg)

顺着黄道寻找，我们可以找到这颗位于狮子座的恒星，即轩辕十四，Regulus


### 线索七
![](../img/hint/hint-7.154c9a.png)

[原始图片链接](https://web.hycdn.cn/arknights/puzzle/standbyherside/assets/images/hint-7.154c9a.png)

左上角可见索书号`SCI QB 6 .B7215 1993 v.2`在谷歌图书上搜索即可找到[这本书](https://www.google.com.hk/books/edition/Bonner_Durchmusterung/13TvAAAAMAAJ?hl=zh-CN&gbpv=1&dq=SCI+QB+6+.B7215+1993+v.2&pg=PP1&printsec=frontcover)。

根据介绍我们可以发现这是由NASA修正后的波恩星表。线索中被高亮的这颗恒星位于第185页，左上角的+16代表这页星表为赤纬+16°到+17°之间的恒星，被高亮恒星前的1223为序号，即这颗恒星是位于赤纬+16°到+17°之间按照赤经从小到大排序的第1223颗恒星。

![](../img/BD%20p185.jpg)

其波恩星表格式为`BD+16 1223` 这里的BD就代表波恩星表。

随后我们可以直接搜索，也可以使用 [SIMBAD](http://simbad.cds.unistra.fr/simbad/sim-basic?Ident=BD%2B16+1223&submit=SIMBAD+search) 数据库查询。可得到答案为：gam(γ) Gem(Gemini) 即双子座γ星/井宿三，Alhena


## 用户名与密码

到现在，我们已经解出了全部的七条线索，可以将答案填写到表格中了：
```
1: Algol
2: Alphard
3: Pleione
4: Antares
5: Capella
6: Regulus
7: Alhena
```
![](../img/修改前字谜.jpg)

但如果你还记得，此时的题目还是错误的，按照当前的题目解出的`NUCARO`不是正确的答案。

但好在很快有人猜到了用户名是`elcaro`，`oracle`的倒写。
!!! tip
    这个输用户名的地方如果单独填用户名，密码留空的话会都提示错误，必须两个都填上（随便填一个密码）才能正确显示用户名正确与否。  
    （密码也是一样）

通过对比[国际服](https://github.com/Kengxxiao/ArknightsGameData_YoStar)与[国服](https://github.com/Kengxxiao/ArknightsGameData)的剧情文本，可以确认`Oracle`为`预言家`的英文翻译。
>通过对比[《明日方舟：终末地》技术测试PV](https://www.bilibili.com/video/BV1ph4y1i7Ua/)中英文版本02:50的字幕可得到同样的结果    
>“管理员？预言家？还是干脆叫你博士？”  
>“Endministrator? Oracle? Perhaps i can just call you ...the Doctor?”

有了用户名，那密码怎么办呢？就在大家为了密码绞尽脑汁的时候，NGA上的一个用户突然发出了密码。  
![](../img/屏幕截图%202025-10-20%20225649.png)[^stage1password]
>光速销号

[^stage1password]: NGA 解谜主贴[#363](https://ngabbs.com/read.php?tid=40003975&page=19#363)

>至今我们也不知道发密码的人是谁。另外，在F组的一条[森空岛动态](https://www.skland.com/article?id=1917285)下，有人回复“密码不是我们（FUTURE攻坚组）发的”。[^future-skd-msg]  

大家在惊讶和不解之余发现这个密码竟然真的可以登陆进网站，登录后会提示WELCOME BACK，前几位进入网站的用户可以登陆游戏账号并填写收货地址，填写成功后会显示“你的订单已被接收，正在处理中”此外，网站上的磁带图片的右上角经过处理可以勉强辨认出一些文字：

[^be_aware_of_lynchpin]
![](../img/磁带图片处理.jpg)

[^be_aware_of_lynchpin]: 图片来自 NGA 解谜主贴[#612](https://ngabbs.com/read.php?tid=40003975&page=31#612)

不久之后网站进行了更新，首先对字谜进行了修改：
>修改前字谜
![](../img/修改前字谜.jpg)

>修改后字谜
![](../img/修改后字谜.jpg)

可以发现对密码中的第1、2位答案的位置进行了修改。修改后的字谜可以解出正确的用户名`ELCARO`

此外，登陆界面多出来了一行“忘记密码”选项，点击后会提示“如何判断一颗星星是在靠近还是远离我”：

![](../img/一阶段网站忘记密码提示.png)

> 网站刚更新时这个弹窗的样式有些问题，导致文字会被挤到左边。[^forget-password]  
> ![](https://img.nga.cn/attachments/mon_202404/28/-klbw3Q19e-ifsuK1bT3cSki-gx.jpg)

[^forget-password]: 图片来自 NGA 解谜主贴[#767](https://ngabbs.com/read.php?tid=40003975&page=39#767)

大家很快就想到了红移与蓝移，即多普勒效应，但一直没有搞清楚密码是如何得出的。不久之后，F组发布谜题梳理，给出了他们解出密码的过程。[^team-future-report#1]

[^team-future-report#1]: [明日方舟五周年PV-4谜题梳理-森空岛-FUTURE攻坚组](https://www.skland.com/article?id=1826960)

将PV4 1:43处的光点视为摩尔斯电码，蓝色光点为分割符，将红光与白光分别视作点和划，可以解码出`66253657`或`11708102`：

![](../img/@明日方舟Arknights%20的个人主页%20-%20微博.mp4_20251002_163726.041.jpg)

>按照莫尔斯电码解码
![](../img/密码2.jpg)

经过尝试，后者是正确的密码，即明日方舟[回声测试微博](https://weibo.com/6279793937/Gpsm9oeUZ)发布时间20180711的倒写。值得一提的是，在回声测试之中同样也有一场非常有意思的解谜活动，预告了可露希尔的登场[^echo-puzzle]。

[^echo-puzzle]: [给博士——一封来自″CLOSURE″的隐秘信件-微博-_GORIE](https://weibo.com/ttarticle/p/show?id=2309404301562762634017)

此时再使用正确的用户名与密码登陆只会显示一条消息：

![](../img/一阶段网站登陆提示.png)

意为：
```
正确，
但你并没有将它们全部找出来，你是猜的
伤心 :-(
```


[^future-skd-msg]: [邮件-森空岛-FUTURE攻坚组](https://www.skland.com/article?id=1917285)
