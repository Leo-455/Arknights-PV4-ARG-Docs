# 第三阶段

## bymyside

2025年2月14日，游戏[热更新](https://www.bilibili.com/opus/1033650228486471687)之后，主线任务完成后的图片被替换了。

>图片路径 `Android\spritepack\ui_main_mission_bg_0`  
![](../img/all_clear_2025.png)

!!! note
    解包出的图片与游戏中的图片比例不同

如果你还有印象，之前的图片是回声测试解谜[^echo-puzzle]中用过的一条线索：

![](../img/all_clear.png)

显然，这张新图片中也隐藏着一些信息。

仔细观察这张图片，图中似乎是PV4中的一段。而Thank you for your support这段文字下面隐约能看到一些符号，处理后可以看出，是我们前面提到过的盲文。
![](../img/all_clear_2025_提亮.png)

中间的第三四个符号难以看清，但可根据前后文猜测：
![](../img/all_clear_2025_提亮+打格.png)

<!--与一阶段中的”standbyherside”相呼应。这样的处理在PV3也同样出现过-->

```
⠃⠽⠍⠽⠎⠊⠙⠑
bymyside
```

继续观察这张图片，图片的左右两边还分布着被切成了两半的 Code49 的条码。首先将其拼接并读取出数据：
!!! note
    Code49 具体的解码过程在[上文](stage2.md#code49)中已经详细描述过，这里不再赘述。

>拼接
![](../img/stage3_c49.png)

>拼接+打格
![](../img/stage3_c49_打格.png)

$$
\begin{bmatrix}
    & & W_{1} & W_{2} & W_{3} & W_{4} & & \\
    R_{1}  &  11 & 13412122 & 31212214 & 12111433 & 42112321 & 4 \\
    R_{2}  &  11 & 21225211 & 12312331 & 12152122 & 31131421 & 4 \\
    R_{3}  &  11 & 11241142 & 11151232 & 11311315 & 41131141 & 4
\end{bmatrix}
$$

手动或使用程序解码后可得到相同的答案 `bymyside`

同样，将这段文字加到官网后面即可得到[第三个网站](https://ak.hypergryph.com/bymyside)，里面有一个与一阶段类似的登录入口，但没有其他信息。  
经过尝试，用户名为`VFTS352`，密码为`48399110`
!!! note
    用户名大小写不敏感

> 用户名在刚解出[过接双星](stage2.md#手动解码)的时候大家就注意到它了，因为这颗星还是挺有名的，如果搜过接双星或者overcontact binary基本上前几个结果就是它。  
> 密码在还不知道lynchpin页面的百分数是循环的时候，很多人就猜到信息会不会是这些数字的差，因此百分数循环完一次的时候这串数字也就解出来了。  
> 所以实际上这两串文本都是早早就有了，只是当时大家并不知道这就是网站的用户名和密码。因此很快就被试出来了。

VFTS352是一颗巨大的过接双星，于2015年被发现，在当时，它是被发现的最大最热的过接双星。  
双星指的是互绕公共质量中心作周期性轨道运动的两个恒星级天体系统（广义上的双星还包括视双星）即两颗恒星互相围绕着对方运动。而在过接双星中，这两颗恒星的距离很近，以至于它们的大气连接在了一起，形成一个让人印象深刻的形如漏斗的形状：[^vfts352_paper] [^vfts352_news]
![](../img/eso1540a.jpg)

[^vfts352_news]: [DISCOVERY OF THE MASSIVE OVERCONTACT BINARY VFTS 352-ESO](https://www.eso.org/public/news/eso1540/)

[^vfts352_paper]: [DOI 10.1088/0004-637X/812/2/102](https://iopscience.iop.org/article/10.1088/0004-637X/812/2/102)

而密码则是 lynchpin 网站不断循环的百分数的增量。

登录成功后会跳转回lynchpin网站，这时我们可以发现网站的页面变了。在背景上有两个圆环在运动，似乎是双星系统的一种表示。除此之外，在四周还有四个闪烁的圆，在上面使用的图片中同样可以看到。而最特别的一点则是这个网站需要登录你的游戏账号。登陆后是一个心理测试。

!!! note
    跳转后会附带一个名为`puzzle`的 Cookie 。清除 Cookie 后即可回到原来的 lynchpin 页面。


## 网页测试

网页测试的全部内容如下：

> 原始内容可以通过抓包得到。  
> `https://ak.hypergryph.com/lynchpin/api/detail`
> 存档在[这里](https://github.com/Leo-455/Arknights-PV4-ARG-Docs/blob/master/docs/lynchpin_test_api_zh.json)


| 序号 key | 标题 content | 选项 options T | 选项 options F |
| --- | --- | --- | --- |
| Q1 |最近发生的许多事情都令你感到疑惑，并且难以接受。 | 同意 | 不同意 |
| Q2 | 你认为自己被他人赋予了难以看到希望的使命。 | 同意 | 不同意 |
| Q3 | 你怀疑自己很长一段时间以来的判断和选择出现了错误，并且认为自己是时候放弃一些事情了。 | 同意 | 不同意 |

| 序号 key | 标题 content | 选项 options |
| --- | --- | --- |
| G1 | 感谢您的配合，\n接下来，我将询问你对一些具体观念的看法，以此来检验你的判断与逻辑能力。\n准备好了吗？ | 我会坦诚相告。|

<font color="#f44739">

| 序号 key | 标题 content | 选项 options T | 选项 options F |
| --- | --- | --- | --- |
| Q4 |个体生命的价值会因其认知与行为能力而有所区别。 | 同意 | 不同意 |
| Q5 | 存续是文明的第一目的。| 同意|不同意 |
| Q6 | 在上一条问题的前提下，文明的价值同样可以被衡量比较。| 同意|不同意 |
| Q7 | 文明的目的间接构成了其中每一个个体生命的行为准则。| 同意|不同意 |
| Q8 | 在上一条问题的前提下，文明的准则，是个体生命对抗注定的毁灭与虚无的唯一答案。| 同意|不同意 |
| Q9 |生物生命不是唯一的生命形态。| 同意|不同意 |
| Q10 | 没有实现概率的希望是一种谎言。|同意|不同意 |

</font>

| 序号 key | 标题 content | 选项 options 0 | 1 | 0 |
| --- | --- | --- | --- | --- |
| G2 Q10T | 那你现在又在坚持什么呢？| |
| G2 Q10F |这就是你现在坚持这些荒唐举动的理由吗？| |
| G3 0 | 你开始产生戒备了？|
| G3 1 | 请不要怀有无必要的戒备，我更希望你将这当作一场正常的谈心。\n现在，请仔细回想自己过往的一切，然后回答对以下问题的看法。\n请敞开心扉，好吗？| 同意 | 不同意 | 好的 |

| 序号 key | 标题 content | 选项 options T | 选项 options F |
| --- | --- | --- | --- |
| Q11 | 有理由的背叛应当被原谅。| 同意 | 不同意 |
| Q12 | 并非出于自私的隐瞒不该被当作一种欺骗。| 同意 | 不同意 |
| Q13 | 你会理解我的。| 同意 | 我会有自己的选择 *（隐藏一段时间后出现）* |

| 序号 key | 标题 content | 选项 options |
| --- | --- | --- |
| G4 | 测试结束，感谢你的配合。\n请相信，你所做的一切选择都是有意义的。|

---

通过`"due": "q10",`可猜到 G2 显示的结果取决于 Q10 的 T/F 。经过试验可验证猜测正确：
```json
"g2": {
        "type": 2,
        "due": "q10",
        "contents": {
          "t": "那你现在又在坚持什么呢？",
          "f": "这就是你现在坚持这些荒唐举动的理由吗？"
        },
        "options": []
      },
```

从响应中的`"affect": true,`字段可猜到，结果页面的七个 T/F 为 Q4-Q10 的答题结果。经过试验可验证猜测正确：
```json
{
  "key": "q4",
  "content": "个体生命的价值会因其认知与行为能力而有所区别。 ",
  "affect": true,
  "options": [
    {
      "key": "t",
      "content": "同意"
    },
    {
      "key": "f",
      "content": "不同意"
    }
  ]
},
```

如果你的T多，界面背景为白色，F多则为蓝色。下方的黑白条同样代表着T与F的比例。

>网页最早有bug导致T多显示为蓝色，如果你有这种情况，现在刷新一下就能显示正确的颜色。

从这个 API 可查询到答题结果：
```json
// https://ak.hypergryph.com/lynchpin/api/status
{
    "code": 0,
    "data": {
        "selection": {
            "q1": "f",
            "q2": "f",
            "q3": "f",
            "q4": "t",
            "q5": "f",
            "q6": "t",
            "q7": "t",
            "q8": "f",
            "q9": "t",
            "q10": "t",
            "q11": "f",
            "q12": "t",
            "q13": "t"
        },
        "myResult": {
            "value": true,
            "rank": 35924
        }
    },
    "msg": ""
}
```
其中结果为白的 value 为 true ，蓝的为 false 。

`"rank": 35924`为页面下面的序号，基本可以确认为答题顺序。

页面中间的单词`synchronized`意为“已同步”。


### 日服 {#日服}

2025年8月7日，日服X（推特）官号发布了一条[推文](https://x.com/ArknightsStaff/status/1953361577669013973?s=20)：

![](../img/日服推文.png)

同时附带了一张图片：

![](../img/Gxu8ADmawAA9S73.jpg)

图片下部的莫尔斯电码为：
```
.-/.-./-.-/-./../--./..../-/.../.-.-.-/.---/.--./-..-./
.-../-.--/-./-.-./..../.--./../-.
```

解码后的内容为：`ARKNIGHTS.JP/LYNCHPIN`  
指向日服的问卷网站 https://arknights.global/lynchpin

题目内容[见此](https://www.bilibili.com/video/BV1EuKKeXE9Z?p=2)

### 国际服

2025年8月8日 (UTC +8)，国际服的X（推特）官号发布了一条类似的的[推文](https://x.com/ArknightsEN/status/1953667488258142458?s=20)：

![](../img/国际服推文.png)

附带的图片基本相同：

![](../img/GxzGKtnbsAAwRyX.png)

图片下部的莫尔斯电码为：
```
.-/.-./-.-/-./../--./..../-/.../.-.-.-/--./.-../---/-.../.-/.-..
-..-./.-../-.--/-./-.-./..../.--./../-.
```

解码后内容为：`ARKNIGHTS.GLOBAL/LYNCHPIN`  
指向国际服的问卷网站 https://arknights.global/lynchpin

题目内容[见此](https://www.bilibili.com/video/BV1EuKKeXE9Z?p=3)

### 韩服

韩服的[推文](https://x.com/ArknightsKorea/status/1953367403024531609?s=20)也与2025年8月7日发布：

![](../img/韩服推文.png)

附带的图片也基本相同：

![](../img/GxuoQStawAAq2k4.jpg)

图片下部的莫尔斯电码为：
```
.-/.-./-.-/-./../--./..../-/.../.-.-.-/-.-/.-./
-..-./.-../-.--/-./-.-./..../.--./../-.
```

解码后内容为：`ARKNIGHTS.KR/LYNCHPIN`


甚至官方直接下场发了答案  
![](../img/禁止自导自演.png)


## 分支剧情

??? info "该剧情分支的选择逻辑"
    在[这里](https://prts.wiki/w/15-17_“她”/END/SP1)可以找到部分源码：

    ```
    #FUNCTION story_lynchpin:
      INIT date_flag = #If_Greater_Than(#Get_Current_Date(), "2025-4-21 4:00")
      IF date_flag == TRUE:
        SUSPEND
      INIT test_result = #_Lynchpin_Get_Test_Result()
      IF test_result == VOID:
        SUSPEND
      
      
      IF test_result == "ACCEPT":
        INIT lynchpin_accept
        lynchpin_accept = CHUNK_IMPORT("I_BELIEVE.PRIESTESS")
        #Set_Current_Story(lynchpin_accept)
      ELSE IF test_result == "REJECT":
        INIT lynchpin_reject
        lynchpin_reject = CHUNK_IMPORT("I_REFUSE.PRIESTESS")
        #Set_Current_Story(lynchpin_reject)
    EXPORT_CHUNK story_lynchpin TO _story -> story_content 
    ```

    其中
    ```
      INIT date_flag = #If_Greater_Than(#Get_Current_Date(), "2025-4-21 4:00")
      IF date_flag == TRUE:
        SUSPEND
    ```
    似乎表明这一分支剧情仅在`2025-4-21 4:00`前展示，但不知为何，此时我们打开明日方舟仍能看到分支剧情。

    在下面这段中：
    ```
      IF test_result == "ACCEPT":
        INIT lynchpin_accept
        lynchpin_accept = CHUNK_IMPORT("I_BELIEVE.PRIESTESS")
        #Set_Current_Story(lynchpin_accept)
      ELSE IF test_result == "REJECT":
        INIT lynchpin_reject
        lynchpin_reject = CHUNK_IMPORT("I_REFUSE.PRIESTESS")
        #Set_Current_Story(lynchpin_reject)
    ```
    结果为[白](#结果为白的剧情)的是`lynchpin_accept`和`I_BELIEVE.PRIESTESS`

    结果为[蓝](#结果为蓝的剧情)的是`lynchpin_reject`和`I_REFUSE.PRIESTESS`

    这样看来白/蓝的结果代表的是玩家是否相信普瑞赛斯（当然，也有可能只是程序员随便起的名字）。


下面我们就分别看看这三种剧情：

!!! note
    仅包括差分部分的部分文字内容。

首先是没有做过测试的剧情，将会直接进入到甲板上与普瑞塞斯交战。（原始文件可以在[这里](https://github.com/Kengxxiao/ArknightsGameData/blob/master/zh_CN/gamedata/story/obt/main/level_main_15-15_end.txt)找到）

#### 结果为白（分支01）的剧情 {#结果为白的剧情}

>原始文件可以在[这里](https://github.com/Kengxxiao/ArknightsGameData/blob/master/zh_CN/gamedata/story/obt/main/level_main_15-15_end_variation01.txt)找到
```
[name="普瑞赛斯"]你看上去有些低落，{@nickname}。
[name="普瑞赛斯"]是什么原因呢？愿意与我分享吗？
[name="预言家"]QHU9112，又一个褪色的星系。
[name="预言家"]这是新一轮的涨潮，波及我们周围的仅仅是第一波前浪，祂的到来比我们预算的还要快一些。
[name="预言家"]我们的时间不多了......
[name="普瑞赛斯"]不过我们已经做好准备了，对吗？
[name="普瑞赛斯"]我们已经种下了希望的种子，接下来，只需要静待它长出答案即可。
[name="普瑞赛斯"]不要担心，就当作是一次寻常的休眠吧。除了时间要稍微漫长一点，和以往的时间旅行并无本质不同。
[name="普瑞赛斯"]何况这一次，我会在你身边的。
[name="普瑞赛斯"]我希望在跨越了寂静的永夜后，再次睁开眼时，还能第一时间看到你。
[name="预言家"]可我们的辩论依然没有得出一个答案......
[name="预言家"]源石是我们最后的希望，我们几乎别无他法。我们必须要明确谨慎地选择道路。
[name="普瑞赛斯"]......
普瑞赛斯轻轻拉起了身边人的手。
她没有说出口的思绪，在这间思维共振室中化为有形的画面，那是一个个象征着欣喜与希望的图形。
她的目光诚挚，没有丝毫阴霾。
[name="普瑞赛斯"]{@nickname}，我从来没有忘记我们的辩题。我们之间也不应存在任何保留。
[name="普瑞赛斯"]看，当我们谈及属于我们的未来时，这就是我心中所想。我们应该是怀着同样的期待的。
[name="普瑞赛斯"]嵌于我们思维中的同样的灰质销钉，也是将我们连接在一起的纽带。
[name="普瑞赛斯"]你我的思维因此得以紧密相连，直到我们的意识随整个宇宙共同寂灭。
[name="普瑞赛斯"]我们的思想交互碰撞，争论不休，却正因如此，我们才最能理解彼此的本性。
[name="普瑞赛斯"]我很确信，对未来怀有期冀是我们的秉性，我们是彼此在这片虚无的星海中的锚点。
[name="预言家"]哪怕我们对于源石的分歧终究无法统一？我们所选择的道路终究无法共存......
[name="预言家"]普瑞赛斯，我不确定......
[name="普瑞赛斯"]既然如此，我们就继续等待吧。
[name="普瑞赛斯"]你现在还不愿意进入休眠，没有关系，我们还有一些时间。
[name="普瑞赛斯"]我们可以一起阅览DWDB中保存的典籍，宇宙间也还有不少可供我们解读的死去的行星留下的诗句。
[multiline(name="普瑞赛斯")]在你自己下定决心之前，我都不会强求你——
[multiline(name="普瑞赛斯",end=true)]我永远不会将自己的意志强加于你。
[name="普瑞赛斯"]{@nickname}，我会等待，等到你自己做出与我站在一起的选择。
[name="预言家"]普瑞赛斯......
[name="普瑞赛斯"]放轻松一点，{@nickname}，最近的观测工作让你过于疲惫了。
[name="普瑞赛斯"]闭上眼休息一会吧，我来帮你播放一段遥远的恒星用引力弹奏的和弦，你会有一个好梦的。
[Sticker(id="st1", multi = true, text="<color=#000000>晚安，{@nickname}。</color>", x=250,y=300, alignment="center", duration=1, size=24, delay=0.04, width=800)]
[Sticker(id="st2", multi = true, text="<color=#000000>直到时间的尽头，我们跨过了归于静寂的宇宙。</color>", x=250,y=300, alignment="center", duration=1, size=24, delay=0.04, width=800)]
[Sticker(id="st2", multi = true, text="<color=#000000>\n\n我会在那个世界等你。</color>", block = true)]
```


#### 结果为蓝（分支02）的剧情 {#结果为蓝的剧情}

>原始文件可以在[这里](https://github.com/Kengxxiao/ArknightsGameData/blob/master/zh_CN/gamedata/story/obt/main/level_main_15-15_end_variation02.txt)找到
```
[name="预言家"]我们已经走出去很远了，恐怕再继续探索，也没有太大的意义了。
[name="预言家"]离我进入休眠已经过去了一万个自然日，泰拉的变化依然有限。
[name="预言家"]来自塔卫二的生命的火种还没有壮大。我往日的同伴，他们埋下的那几颗希望的种子，也迟迟没有发芽的迹象。
[name="AMa-10"]（表示沮丧的动作） 
[name="预言家"]失望吗？不......对这个结果，我也早有预期就是了。
[name="预言家"]我错估了一切发展的进度，这是一个错误的时间，我所能做的事也十分有限。
[name="预言家"]时间......我需要更多的时间。
[name="预言家"]我不能继续浪费这具身体的寿命了，我必须要回那座石棺继续沉睡，等待更成熟的时机。
[name="预言家"]......我不得不承认，我违背了诺言，这的确是一种背叛。
[name="预言家"]只是因为我依然热爱着生命，我没有办法做出希望以外的选择。
[name="预言家"]但是恐怕，她已经预料到了我提前苏醒的举动。
[name="预言家"]我在我休眠的石棺中，发现了修改灰质销钉的程序。
[name="AMa-10"]（表示疑问的动作）
[name="预言家"]那是诞生在失落时代的技术，用以坚定我们的思维还有信念，若非如此，许多人的意志恐怕不足以支撑过那段没有尽头的绝望。
[name="预言家"]我和她共同度过了那段时间......
[name="预言家"]毫无疑问，她是最了解我的人，也是最理解我的人。也正因如此，与她的分歧，是我最深的遗憾。
[name="预言家"]她预料到了我的举动，隐藏在石棺中的程序随着我的苏醒而启动。它会修改我的认知，还有“辩论”的目的......
[name="预言家"]而我必须回到那座唯一的石棺来延续我的生命，尽管那意味着......
[name="预言家"]......我的时间不多了。
[name="预言家"]AMa-10......
[name="预言家"]不，我不应该再这样称呼你了。
[name="预言家"]这是一个代号，一种机械造物的代号。我应该给你起一个真正的名字。
[name="预言家"]方解石......光线在晶体中折射出两种不同的偏振光，那是很美丽的现象，和你很像。
[name="预言家"]Calcite......Kal'tsit......就叫你凯尔希吧。你喜欢这个名字吗？
[name="AMa-10"]（表示喜悦的动作） 
[name="预言家"]还有一些我来不及做到的事，我希望，能由你代我去完成。
[name="预言家"]......
[name="预言家"]凯尔希，我希望你能去保护这片大地上的生命。
[name="预言家"]新生的文明总是脆弱，艰难的环境却绝不会因此多半分仁慈。
[name="预言家"]插手文明的发展是一种傲慢，但我们的机会已经不多了，我也不知道这是否是我们仅有的机会。
[name="预言家"]文明循环往复，总是不可避免地重复歧路。他们会陷入暴力的争斗，无法自证的思维陷阱，自我怀疑的绝路......
[name="预言家"]这些事情都没有办法避免，但只是一点微小的偏差就足以让一个文明万劫不复。文明存在本身就是一种奇迹......
[name="预言家"]所以凯尔希，我希望你可以去指引他们。
[name="预言家"]双生循环的结构可以让你拥有近乎无限的生命，你可以陪伴拙稚的文明发展，你可以运用你的知识，去引导他们走上可以前行的道路。
[name="预言家"]这是一项艰难的使命，但是你或许可以做到，你应该——
一阵沉默。
富于激情的演说戛然而止，预言家沉默地看了看眼前纤细精巧的机械生命，又看了看远处半隐藏在风沙中的群山。
[name="预言家"]......
[name="预言家"]不......
[name="预言家"]......忘了我刚才说的吧，凯尔希，忘了它们。
[name="预言家"]走吧。凯尔希。先去周围看看，再去远一些的山那头看看。去寻找生命的痕迹，去寻找存在的形式。
[name="预言家"]......我得回去了。等到你需要的时候，就唤醒我吧。
[name="预言家"]凯尔希，我希望你去做的事，或者说，我赋予你的使命，只有一个。
[name="预言家"]去找到你自己吧。
[name="预言家"]去寻找生命的痕迹，去寻找希望与未来。
[name="预言家"]凯尔希......自己去得出答案吧。
[Subtitle(text="......凯尔希。", x=300, y=350, alignment="center", size=24, delay=0.04, width=700)]
[Subtitle(text="你已经寻找到自己生命的意义了吗？", x=300, y=350, alignment="center", size=24, delay=0.04, width=700)]
```


### 其它服务器分支剧情

> 原始文本链接：

- 国际服：[原始](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/en_US/gamedata/story/obt/main/level_main_15-15_end.txt) / [蓝色](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/en_US/gamedata/story/obt/main/level_main_15-15_end_variation01.txt) / [白色](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/en_US/gamedata/story/obt/main/level_main_15-15_end_variation02.txt)  
- 日服：[原始](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/ja_JP/gamedata/story/obt/main/level_main_15-15_end.txt) / [蓝色](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/ja_JP/gamedata/story/obt/main/level_main_15-15_end_variation01.txt) / [白色](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/ja_JP/gamedata/story/obt/main/level_main_15-15_end_variation02.txt)  
- 韩服：[原始](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/ko_KR/gamedata/story/obt/main/level_main_15-15_end.txt) / [蓝色](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/ko_KR/gamedata/story/obt/main/level_main_15-15_end_variation01.txt) / [白色](https://github.com/Kengxxiao/ArknightsGameData_YoStar/blob/main/ko_KR/gamedata/story/obt/main/level_main_15-15_end_variation02.txt)  


## 结尾

到这里，PV4解谜的大部分内容都有了答案，这场耗时将近一年的解谜活动落下了帷幕。这次解谜算是迄今为止明日方舟规模最大的一次解谜活动，乐趣与难度并存，可以说是十分成功的。这也是第一次解谜的内容对游戏中出现的剧情产生影响。除此之外，解谜中仍然存在一些无法解释的内容，比如[上文](stage2.md#lynchpin-网站)提到过lynchpin网页背景噪声中疑似隐藏的信息等等。至于PV4本身也有很多很有意思的内容，比如开头电视机上的文字等等。

## 推荐阅读

> 推荐不分先后顺序

- [NGA 解谜主贴](https://ngabbs.com/read.php?tid=40003975) 基本完整记录了解谜的全过程，不过由于楼层数太高，全看完恐怕有些困难。可以根据[时间](#时间线)进行检索。  
- [PRTS wiki](https://prts.wiki/w/ORACLE_DATABASE/index) PRTS 上关于这次与之前解谜的介绍。
- [明日方舟五周年PV-4谜题梳理](https://www.skland.com/article?id=1826960) / [PV4第二阶段解谜中期报告#1](https://www.skland.com/article?id=1943793) FUTURE 攻坚组的解谜报告。
- [明日方舟NGA社区解密群 经验总结](https://docs.qq.com/doc/DQ0tuTU53VExGemNp) 有关于 ITA2、Code49和一些常见编解码与加密技术的介绍。
- [[ITA2氵] 教你肉眼阅读国际电报码——大解码表计划 (ITA2篇)](https://ngabbs.com/read.php?tid=25809449) 关于 ITA2 的介绍。
- [[盲文氵] 教你看懂盲文——大解码表计划 (布莱叶盲文篇)](https://ngabbs.com/read.php?tid=25594553) 关于盲文的介绍。
- [[条形码氵] 教你肉眼扫描条形码——大解码表计划 (Code39篇)](https://ngabbs.com/read.php?tid=25356636) 关于 Code39 条码的介绍，尽管这次解谜中没出现，但在之前的一些彩蛋中出现过。
- [PV4解密假说收集](https://docs.qq.com/sheet/DZmFvZkpPUGtVR1Fl) / [PV4解密包裹图片+录音汇总.](https://docs.qq.com/sheet/DUkVRbllrTmxqSkdw) 社区共享文档

## 时间线 {#时间线}

本章会简要介绍上文 PV4 解谜中主要节点的**大致**时间点

- `2024-04-27 21:20` PV4 视频发布
- `2024-04-27 晚上` 明显线索被发现
- `2024-04-28 12:22` 解谜网站被发现（NGA 主贴发布）
- `2024-04-28 13:40` NGA 解出用户名，进入网站
- `2024-04-28 14:38` 网站更新
- `2024-04-28 17:00` FUTURE 攻坚组发布《明日方舟五周年PV-4谜题梳理》[^team-future-report#1]
- `2024-05-10` 收到快递确认短信
- `2024-05-16 09:00` 开始收到包裹
- `2024-05-16 23:00` 解出 `overcontact binary`
- `2024-05-17 10:00` 卡片基本到齐
- `2024-05-18` 进入`standbyherside`网站的第二种方式被发现[^standbyherside-way2]
- `2024-05-19` FUTURE 攻坚组发布《PV4第二阶段解谜中期报告#1》[^team-future-report#2]
- `2025-02-14 16:10` 主线任务完成图片被替换
- `2025-02-14 17:00` 解出问卷网站
- `2025-02-14 17:45` 进入问卷网站
- `2025-08-07` 外服[推文](#日服)发布


## 其它

这部分收录了一些附加信息和无法被证实的内容与猜想。


### 一阶段中的恒星

一阶段线索中的恒星全部是双星系统，在整场解密中“双星”这一意象出现了很多次。当然，这也有可能仅仅是巧合，毕竟双星系统是宇宙中最常见的恒星系统。


### Lynchpin 网页的循环

现在我们知道了网页上显示的数字是循环的，随之而来的问题是，循环究竟是从哪里开始的？  
我个人认为就是从 0% 开始的，因为

1. 在后面解三阶段的密码时，是从 0%开始算的。  
2. 三阶段网站更新后的第二天，循环被重置回了 0%  


[^team-future-report#2]: [PV4第二阶段解谜中期报告#1-森空岛-FUTURE攻坚组](https://www.skland.com/article?id=1943793)
[^standbyherside-way2]: [交叉验证已确认-森空岛-FUTURE攻坚组](https://www.skland.com/article?id=1944750)
[^team-future-report#1]: [明日方舟五周年PV-4谜题梳理-森空岛-FUTURE攻坚组](https://www.skland.com/article?id=1826960)
