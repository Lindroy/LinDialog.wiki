## 自封装Dialog（BaseDialog）
### 基本用法
对于需要频繁调用的自定义布局对话框，使用CustomDialog则不太方便，对这种情况可以继承`BaseDialog`，并做如下处理（可参考代码中的[EditDialog](https://github.com/Lindroy/LinDialog/blob/master/app/src/main/java/com/lindroid/lindialogdemo/EditDialog.kt "EditDialog")）：

1. 给抽象属性`customViewId`赋值为自定义的布局Id，并实现抽象方法`onHandleView()`，返回值为true：
```kotlin
    override var customViewId = 0 //设置自定义的对话框布局Id

    /**
     * 返回true表示子类自己处理布局，setViewHandler方法无效
     */
    override fun onHandleView(contentView: View): Boolean {
        //这里处理对话框上的View
        return true
    }
```
2. 创建build方法：
```java
    companion object {
        @JvmStatic
        fun build(fm: FragmentManager) =
                YourDialog().apply {
                    this.fm = fm
                }
    }
```
3. 如果自封装Dialog中有监听对象，为防止内存泄露，应在对话框销毁时将其置为null。