# 风过孝中 · 孝义中学校园建模参考

用 **Blender 5.2 LTS** 打开。只想看校园建模，先下载 [garden.blend](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/download/v34/garden.blend)（约 409 MB）。文件里保留了可编辑的网格、材质节点、灯光和相机。

[下载四个模型的完整 ZIP](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/download/v34/Xiaoyi-Campus-Blender-v34.zip) · [逐个下载](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/tag/v34)

四份文件是同一校园的不同取景和环境版本，任选一个即可打开，无需合并场景。GitHub 的「Code → Download ZIP」只包含仓库说明和校验信息，请从上面的发布附件下载模型。

| 文件 | 适合查看 | 打开时的帧 |
| --- | --- | ---: |
| [garden.blend](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/download/v34/garden.blend) | 校园整体布局、崇贤楼、教学区、状元廊、讲堂、运动场以及庭院的五个独立视角 | 4763 |
| [ring.blend](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/download/v34/ring.blend) | 拓荒牛、石座、假山和近景藤叶的建模，以及环绕镜头 | 4910 |
| [wall.blend](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/download/v34/wall.blend) | 崇贤楼北墙浮雕的几何层次、砖墙材质与侧光 | 5689 |
| [snow.blend](https://github.com/xiaoyaotot/xiaoyi-campus-blender/releases/download/v34/snow.blend) | 雪中连廊、沿路树木、窗灯与室外灯光 | 3851 |

## 怎么看模型

1. 在 Blender 里打开下载好的文件。若从相机画面开始，按小键盘 **0** 退出相机视图，或用「视图 → 摄像机 → 活动摄像机」切换。
2. 在右上方的大纲视图中搜索 **教学区**、**崇贤楼**、**西看台**、**昂首牛** 或 **垂藤**。选中网格物体，回到三维视图，按小键盘 **.** 聚焦，按 **Tab** 查看网格。没有小键盘时用「视图」菜单中的 Frame Selected 命令。
3. 花草和雕塑面数较高。浏览时先用实体显示，需要查看材质时再切换到材质预览。部分重复对象共用网格，独立修改前建议另存副本并检查数据用户数。

## 文件说明

- 每个场景自带 20 个打包图像资源，可脱离原电脑的素材目录查看。打开模型无需运行内嵌 Python 脚本。
- 这是为影片镜头制作的个人还原。照片中不可见的部分有推测性建模，尺寸和位置不能作为测绘数据使用。
- 本包只提供四个场景。视频、剪辑时间线、音乐、原始实拍资料和逐帧缓存不在其中。直接渲染单个场景看到的是对应的三维画面，成片另有调色和跨季节合成。
- 制作与复核使用 Blender 5.2.6 LTS。可用 [`SHA256SUMS.txt`](SHA256SUMS.txt) 核对下载的文件。
