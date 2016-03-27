Height:
======
Converting pixels to points depends on the target iOS device. On a 1x device (iPad 1 & 2, iPhone up to 3GS), 1 UIKit point == 1 pixel. On Retina devices (iPad 3 and up, iPhone 4 and up), 1 UIKit point == 2 pixels.

Font:
========
iOS 的 1 pt = 逻辑像素 1 px = 物理像素 1 px（非 Retina）或 2 px（Retina）
如果你新建 Photoshop 文档时将 PPI 设定为 72，则文档中 1 pt = 1 px；如果你把 PPI 设为 144，则 1 pt = 2 px。

所以，你做非 Retina 设计时用 72 PPI，做 Retina 设计时用 144 PPI，这样就能保证你的 pt 数值永远是开发者需要的数值了。

- - -

术语：
pt: point
px: pixel
PPI: pixels per inch
另有一个前提：Photoshop 默认使用 1 inch = 72 pt 的标准。

作者：梁海
链接：https://www.zhihu.com/question/21037221/answer/16966141
来源：知乎
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。