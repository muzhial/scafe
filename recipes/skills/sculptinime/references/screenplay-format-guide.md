# 标准电影剧本格式参考

本文说明电影行业 screenplay 格式中常见的版式、元素、符号和缩写。示例排版见同目录下的 `screenplay-format-example.html`。

此文档以英文 spec screenplay 的行业习惯为基准，适用于电影长片、短片和偏电影化的剧集样稿。中文剧本可以使用中文对白和动作描述，但场景标题、转场、声音来源、页码标记等格式符号建议保留行业通用英文写法，便于制片、分镜、排版和跨语种协作。

## 页面与排版

- 页面通常使用美国信纸尺寸，约 `8.5 x 11 in`。
- 字体通常使用 `12pt Courier` 或等宽字体。等宽字体让一页约等于一分钟银幕时间的估算更稳定。
- 左边距通常比右边距更宽，方便装订。常见约为左 `1.5 in`，右 `1 in`，上下约 `1 in`。
- 动作描述和场景标题靠左排。
- 角色名位于对白上方，通常居中或靠近页面中线。
- 对白栏比动作栏窄，括号提示栏比对白栏更窄。
- 不要为了塞内容随意压缩字号、行距或边距。格式本身是阅读、估时和制片沟通的一部分。

## 封面页

封面页通常包括片名、作者、改编信息、联系方式和日期。封面页不是故事第一页，通常不显示页码。

```text
THE EXAMPLE

Written by

AUTHOR NAME



Based on the novel by ORIGINAL AUTHOR



Contact:
name@example.com
```

- 片名通常居中，可全大写。
- `Written by`、`Screenplay by`、`Story by`、`Based on` 等署名应区分清楚。
- 投稿版可写联系方式。正式制作版可能改为版权、制片公司、稿次和日期。

## 基础元素

### Scene Heading / Slugline

场景标题，标明内外景、地点、时间。每次地点或时间发生明确变化，通常需要新的场景标题。

```text
INT. CAMPUS BAR - NIGHT
EXT. CITY STREET - DAY
INT./EXT. MOVING CAR - NIGHT
```

- `INT.`：Interior，内景。
- `EXT.`：Exterior，外景。
- `INT./EXT.`：同时涉及内外空间，常见于车内/车外、门口内外。
- 地点从大到小写清楚，例如建筑、房间、具体区域。
- 最后一段通常是时间：`DAY`、`NIGHT`、`DAWN`、`DUSK`、`CONTINUOUS`、`LATER`、`MOMENTS LATER` 等。
- 同一大场景内部的小空间变化，可用 secondary slugline 简化。

```text
INT. POLICE STATION - NIGHT

Detectives move through the crowded bullpen.

INTERROGATION ROOM

Chen sits alone under the fluorescent light.
```

### Action / Description

动作描述。只写银幕上能看见、能听见的内容：人物动作、环境、声音、物件、屏幕文字。

```text
MARK ZUCKERBERG is a sweet looking 19 year old...
```

- 段落要短。动作段通常一到四行最容易阅读。
- 不要写纯心理解释。把心理转成动作、表情、停顿、声音或可见画面。
- 重要声音、关键物件、首次出现的重要角色可适度大写，但不要整段滥用大写。
- 动作描述使用现在时，像正在发生的画面。

### Character Introduction

重要角色第一次出现时，角色名通常全大写，并给出对镜头有用的简短识别信息。

```text
CHEN ZHOU, 32, sleep-starved and precise, waits by the pay phone.
```

- 年龄、气质、职业、状态只写对表演、造型或叙事有用的信息。
- 不要堆人物小传。背景履历应通过行动、对白和情节呈现。

### Character Cue

角色名，位于对白上方，通常全大写。

```text
MARK
ERICA
```

角色名后可以加声音来源或说话状态标记：

```text
MARK (V.O.)
ERICA (O.S.)
CHEN (INTO PHONE)
```

- 同一角色名称要保持一致，避免 `CHEN`、`CHEN ZHOU`、`MR. CHEN` 混用。
- 群体角色可以写成 `CROWD`、`STUDENTS`、`REPORTERS`。
- 未露面的声音可以先写身份，例如 `WOMAN'S VOICE`，身份揭示后再切换为角色名。

### Dialogue

对白。位于角色名下方，使用比动作描述更窄的文本栏。

```text
MARK
Did you know there are more people with genius IQ's living in China...
```

- 对白要服务冲突、行动和信息推进。
- 不要让角色解释观众已经能看见的画面。
- 口语可以有停顿、打断和未完成句，但不要用排版技巧代替戏剧动作。

### Parenthetical

括号提示，用于简短说明语气、动作或说话对象。只在必要时使用。

```text
MARK
(quietly)
I wasn't talking about China anymore.
```

常见提示：

- `(beat)`：停顿一下。
- `(to himself)`：自言自语。
- `(into phone)`：对电话说。
- `(whispering)`：低声。
- `(CONT'D)`：continued，同一角色对白继续。

使用原则：

- 括号提示要短，通常不写完整动作句。
- 不要用括号提示指挥演员如何表演每一句。
- 如果动作重要，放到 action 段落，而不是塞进括号。

### Dual Dialogue

双对白用于两名角色同时说话。传统剧本软件会把两栏对白并排排版。

```text
MARK                         ERICA
I can explain.               No, you can listen.
```

- 只在真正同时发生时使用。
- 普通抢话、打断或快节奏对话，通常用对白节奏和破折号即可表达。

## 声音来源缩写

### V.O.

`Voice Over`，画外音。声音不来自当前画面中的可见现场空间。

常用于：

- 旁白。
- 内心独白。
- 回忆中的声音。
- 黑场中先听到的对白。
- 电话、录音、广播等经过媒介传来的声音，具体项目中也可能用 `FILTERED` 或括号提示标注。

```text
MARK (V.O.)
Did you know there are more people...
```

### O.S.

`Off Screen`，画外但在当前场景空间中。角色在现场，只是没有出现在画面里。

```text
ERICA (O.S.)
Are you listening?
```

### O.C.

`Off Camera`，镜头外。和 `O.S.` 接近，更强调摄像机没有拍到。电影剧本里常用 `O.S.`，电视制作稿中也常见 `O.C.`。

### PRE-LAP

下一场的声音提前进入当前画面，常用于声音桥。

```text
ERICA (PRE-LAP)
You never listen.

INT. CLASSROOM - DAY
Erica stands at the front of the room.
```

## 转场

转场通常靠右排。现代 spec screenplay 中不必每场都写 `CUT TO:`，因为场景切换默认就是剪切。只有转场本身有叙事或节奏价值时才写。

### FADE IN:

淡入。常用于剧本开头，从黑场进入画面。

```text
FADE IN:
```

### FADE OUT.

淡出。常用于片段或剧本结尾。

```text
FADE OUT.
```

### CUT TO:

切至。只有需要强调剪辑节奏、视觉对比或叙事跳转时使用。

```text
CUT TO:
```

### SMASH CUT TO:

猛切。用于强烈、突然、带冲击的剪辑。

### DISSOLVE TO:

叠化。常用于时间流逝、回忆、梦境或柔和转场。

### MATCH CUT TO:

匹配剪辑。用相似构图、动作、声音或物件连接两个镜头。

## 黑场与开场

### BLACK

黑场。

```text
BLACK.
```

### FROM BLACK WE HEAR--

黑场中先听到声音，随后进入画面。

```text
FROM THE BLACK WE HEAR--

MARK (V.O.)
Did you know...

FADE IN:
```

### OVER BLACK

声音或文字出现在黑场上。

```text
OVER BLACK:
We hear rain.
```

## 镜头提示

电影剧本通常少写镜头指令，除非镜头本身对叙事必要。剧本写的是故事和可拍画面，不是导演分镜表。

### CLOSE ON

特写某个对象。

```text
CLOSE ON - A PHONE SCREEN
```

### INSERT

插入镜头，通常用于纸条、手机屏幕、照片、新闻标题等关键文字或物件。

```text
INSERT - PHONE SCREEN
Text message: DON'T GO TO THE PIER.
```

### POV

主观视角。

```text
MARK'S POV - Erica walks away.
```

### ANGLE ON

镜头对准某人或某物。

```text
ANGLE ON ERICA
```

### WIDE SHOT

远景/大全景，用于交代环境或人物关系。

## 时间与结构

### CONTINUOUS

连续时间。常用于角色从一个空间直接进入另一个空间。

```text
INT. HALLWAY - CONTINUOUS
```

### LATER

稍后。

```text
INT. CAMPUS BAR - LATER
```

### MOMENTS LATER

片刻后。

### SAME TIME

与此同时。

### FLASHBACK

闪回。可以通过场景标题、动作描述或结构标记表达，但必须让读者清楚何时进入、何时离开。

```text
FLASHBACK - EXT. RIVERBANK - DAY
```

结束时可写：

```text
END FLASHBACK.
BACK TO PRESENT.
```

### DREAM / FANTASY

梦境或幻想段落。格式没有唯一写法，关键是边界清楚，不让读者误判现实层级。

```text
DREAM SEQUENCE - INT. CHILDHOOD HOME - NIGHT
```

## 蒙太奇与交叉剪辑

### MONTAGE

蒙太奇，用一组短画面压缩时间或展示过程。

```text
MONTAGE - MARK BUILDS THE SITE

-- Mark types code.
-- A progress bar fills.
-- Students refresh their laptops.

END MONTAGE.
```

### SERIES OF SHOTS

一组镜头，和 `MONTAGE` 接近，但通常更偏事实罗列，不一定强调时间压缩。

```text
SERIES OF SHOTS:

A) The envelope slides under the door.
B) A kettle screams.
C) Chen opens the file.
```

### INTERCUT

交叉剪辑，常用于电话两端或两地同时发生的戏。

```text
INTERCUT MARK'S ROOM / ERICA'S DORM
```

- 电话戏可以先建立两个地点，再写 `INTERCUT`。
- 如果交叉剪辑很短，也可以用动作描述自然切换，避免格式喧宾夺主。

## 屏幕文字与可读信息

### SUPER:

画面叠加文字。

```text
SUPER: HARVARD UNIVERSITY - 2003
```

### TITLE CARD:

标题卡。

```text
TITLE CARD: CHAPTER ONE
```

### CHYRON

新闻、纪录片或电视画面中的字幕条。

```text
CHYRON: LIVE - CITY HALL
```

### TEXT / INSERT

手机短信、电脑界面、纸条、新闻标题、门牌、录音文件名等对剧情有用的信息必须逐字写清楚。

```text
ON SCREEN:
Transfer complete.

INSERT - NOTE
Don't trust the man in the blue coat.
```

- 如果观众需要读到内容，剧本必须写出具体文字。
- 如果只是画面质感，不要把屏幕内容写得过细。

## 分页标记

### Page Number

第一页正文通常不显示页码，从第二页开始在右上角显示页码。封面页不计入正文页码。

### (MORE)

对白跨页时，页面底部提示该角色还有对白。

### (CONT'D)

`continued`，同一角色对白在下一页或被动作打断后继续。

```text
MARK (CONT'D)
Here's my question:
```

### (CONTINUED)

页面底部或下一页顶部的连续提示，表示同一场景继续。现代投稿稿中常可省略，制作稿中更常见。

## 制作稿常见标记

这些标记更常见于 locked script 或 production draft，普通投稿稿不要提前加入。

### Scene Numbers

制作稿会给场景编号，方便拍摄计划、通告单和场记沟通。

```text
12  INT. CAMPUS BAR - NIGHT  12
```

### Revision Marks

修订稿可能使用彩页、星号或修订线标出改动。不同剧组有自己的规则。

### OMITTED

删除场景后，为保持编号稳定，制作稿中可能保留 `OMITTED`。

```text
24 OMITTED 24
```

## 写作原则

- 场景变化通常从新的 `INT.` / `EXT.` 开始。
- 动作描述只写可拍内容。
- 一页大约一分钟只是粗略估算，动作片、沉默段落和密集对白都会改变实际时长。
- 角色首次出现、关键道具、屏幕文字和声音线索要写清楚，因为它们会影响选角、美术、道具、声音、分镜和画面生成。
- 对白不要解释观众已经能看见的画面。
- `V.O.` 和 `O.S.` 不要混用：前者不是现场可见空间里的声音，后者是现场但画面外的声音。
- 镜头提示要克制，只在叙事必须时使用。
- 投稿稿保持干净可读，不要加入场景编号、镜头编号、剪辑号、彩页修订等制作稿标记。
- 屏幕文字、手机短信、纸条、系统面板等必须逐字写清楚，否则后续分镜和画面生成容易丢信息。
