# 一、什么是响应者对象
iOS通过响应者对象接收和处理事件，任何UIResponder对象，及常见的子类UIView，UIViewController和UIApplication都是响应者对象。
# 二、第一响应者
响应者对象接收事件并处理事件或转发事件给其它响应者对象，其中最合适的响应者称为第一响应者（first responder）
# 三、响应者链
事件在各个响应者直接传递就形成了响应者链（responder chain）
![响应者链](https://docs-assets.developer.apple.com/published/5c87414d0f580b2563835705a3198449/media-3004381%402x.png)
# 四、确定第一响应者
UIKit根据事件的类型不同确定第一响应者
* Event type  -------------   First responder
* Touch Events -------------  The view in which the touch occurred.
* Press events -------------  The object that has focus.
* Shake-motion -------------  events The object that you (or UIKit) designate.
* Remote-control events -------------  The object that you (or UIKit) designate.
* Editing menu messages -------------  The object that you (or UIKit) designate.
# 五、确定包含Touch事件的响应者
UIView的hitTest方法[hitTest(_:with:)](https://developer.apple.com/documentation/uikit/uiview/hittest(_:with:))遍历view的层级，寻找包含Touch的最深层的子view，作为第一响应者。hitTest方法遍历view的层级，每次调用[point(inside:with:)](https://developer.apple.com/documentation/uikit/uiview/point(inside:with:))方法，如果方法返回true，继续查找直到找到最前面包含点击点的子view。


