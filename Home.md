[Welcome to the LiDAR-MOS wiki!
](https://mp.weixin.qq.com/s?__biz=MzU1MjY4MTA1MQ==&mid=2247619957&idx=1&sn=d79989461fe7d6a4f9e7ba2065d41466&chksm=fbfd3e41cc8ab7579bada0c07d0230d3d6819edc0dc42a597aec4086d3c37f329935575013e0&mpshare=1&scene=1&srcid=0829Zavd0QzGudd0d3Npsatn&sharer_sharetime=1661740977487&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.12.6015&platform=win#rd)

Motivation
检测和分割场景中移动对象的能力对于自动驾驶至关重要。一个能够不仅仅区分语义，并且能够区分移动(移动的车)和静态对象(静态的车/建筑物等)的方法是非常值得研究的，如下图，红色是实际移动物体，黑色区域是静态物体或者区域。

Contribution
提出了一种基于 CNN 的新方法，该方法使用 3D LiDAR点云生成的range图像以及过去扫描生成的残差图像作为输入，输出中的标签主要区分是否属于动态物体。通过结合range图像和残差图像，网络可以利用时间信息从而区分移动和静态对象。
所提出的方法能够仅使用 3D LiDAR 扫描来实现移动对象分割，并且运行速度比传感器帧速率(10HZ)更快。
残差图像的结合提升了运动对象的分割性能，并且实验结果表明优于最先进的网络性能。