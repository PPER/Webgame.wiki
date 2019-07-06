
# 测试本地游戏
服务器音频文件可能出现bug,本地直接用django开发模式跑可加快速度，步骤如下
+ 安装 python3 和 Django
```python
pip3 install django
```
+ 下载这个文件。。。
+ cd 进 第一级文件（有manage.py文件的那一级），运行
```python
python3 manage.py runserver
```
+ 出现
Starting development server at http://127.0.0.1:8000/
既运行成功
+ 使用chrome浏览器，访问http://127.0.0.1:8000/moment

# 在线游戏
部署
+ uwsgi 7.4.0
+ nginx 1.14.0 (Ubuntu)

# 编辑故事线
## 文件结构介绍
编辑故事请至story文件夹
+ 1为chapter 1 file
+ preload 可以把需要preload(一般指chapter 1 和元素图片)的图片url放在内部，会自动识别/static/*/png or jpg 
##基础设置
+ 邀请码： 默认为wsfw, 更改可在view.py中，善用搜索
## tag语句介绍
### 基础模式
#### 图片
+ 改变背景图片：`b[background_url]`
e.g. `b/static/moment/image/pic/back.jpg`
+ 改变左边立绘：`fl[left_figure_url]`
+ 改变右边立绘：`fl[right_figure_url]`
+ 改变中间立绘：`fl[right_figure_url]`
+ 取消立绘：`f[立绘位置]n`
e.g 取消中间立绘 `fcn`
#### 文字
+ 文字语句：`v[让角色说的话]`
+ 说话人的tag: `t[角色名字]`
+ 提示语句
属性改变 `!p[属性改变详细内容]`
受到新消息 `!m[收到信息的附赠信息]`
#### 音频
+ 背景音乐：`s[背景音乐文件路径]`
+ 其他音效：`S[背景音乐文件路径]`
#### 跳转
+ 选择支：
```
a[选择支数目]
j[按钮1跳转到的行数or文件路径]
[按钮1名称]
j[按钮2跳转到的行数or文件路径]
[按钮2名称]
...
```
+ 跳转行数 `js[跳转行数]`
+ 跳转文件 
```
jf[跳转到文件的第几行]
[文件路径]
```
+ 多行语句连续播放 cC tag，将需要执行的语句以c为开始，C为结尾，这样可以使立绘语句，背景图片同时改变
e.g
```
c
f/static/moment/image/pic/human.jpg`
b/static/moment/image/pic/back.jpg`
t小魔仙
v我是小魔仙我在说话哦
C
```
### 对话框功能
+ 加一条对方消息
```
m[human name]
[消息内容]
```
+ 加一条己方消息
```
m[human name]
u[消息内容]
```
### 人物属性改变
```
r[下面一共的行数]
*[human name 1]
[l or h or m][+ or -][值]
*e
*[human name 2]
[l or h or m][+ or -][值]
*e
...
```
e.g.
```
r7
*XRQ
l+30
*e
*PP
l-30
m+50
*e
```
### 创建游戏元素
+ 创建人物 `@[human name（系统refer）]#[人物全名]#[简单的介绍]#[health]#[love]#[money]#[大图片]#[详细介绍]#[头像]#[背景图]`
e.g `@XRQ#室友2#许如清#永远是笑着的妹子#100#100#100#/static/moment/image/figure/XRQ/2.png#大概因为眼睛神奇构造，看到的她时候永远是笑着的。非常刻苦的学习。进击物理事业的GPA高维玩家。对于未来有高远的理想，因而跨越一切路上阻碍努力向前奔跑着。#/static/moment/image/figure/XRQ/avatar.png#/static/moment/image/pic/places/IMG_2685.JPG`
+ 创造旅行与礼物 `$[图片]#[次标题]#[标题]#[介绍]#[human name]#[tag1]#[tag2]#[tag3]`
e.g.`$/static/moment/image/pic/places/nonsjtu/IMG_3040.JPG#篮球场之局#打篮球#今天打了篮球！好累好开心。#XRQ#哈哈#快乐#守望`

### film 模式
注意：进入film模式以`cf`tag为始，`Cf`tag标记结束，那可含以下语句
+ 改变背景图片：`ff[background_url]`
  e.g. `b/static/moment/image/pic/back.jpg`
+ 文字语句：`v)[让角色说的话]`
## 提醒
+ 每个文件可以看成一个段落，最后一行不要打换行符（即最后一行非空）

## 后台管理
访问http://[ip]/admin
+ 初始默认管理员 账号：admin 密码：123456
+ 创建管理员
    `python manage.py createsuperuser`
+ 删除默认管理员admin
+ 删除游戏账户
    AUTHENTICATION AND AUTHORIZATION -> Users
    注意：不要删除Status为Staff的账户
+ 更改游戏记录 
    + MOMENT -> Story_ file_ statuss
    显示格式为 @[游戏用户名] [存档号] archive 点击更改相应记录
    + 每日抽卡次数更改
    MOMENT -> Daily_ story_ file_ statuss
    显示格式为 @[Daily_Story_File_Status] @[用户名] title: lucky_draw
    点击进入相应，Value值即为抽卡次数
+ 其他Model不要随意修改