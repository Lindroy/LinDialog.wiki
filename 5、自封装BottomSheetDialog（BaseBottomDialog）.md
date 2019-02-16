对于频繁使用的底部对话框，使用`BottomDialog`可能需要写很多重复的代码，这时可以通过继承`BaseBottomDialog`来扩展和封装（详见代码中的支付对话框[PayDialog](https://github.com/Lindroy/LinDialog/blob/master/app/src/main/java/com/lindroid/lindialogdemo/PayDialog.kt "PayDialog")）。

### 基本用法
1. 创建你自己的Dialog类然后继承`BaseBottomDialog`，给抽象属性`customViewId`赋值为自定义的布局Id，并实现抽象方法`onHandleView()`，返回值为true：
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

### 方法列表

| 方法名称 | 说明  |
| :------------ | :------------ |
| setContentView  | 设置自定义的布局（View或Id）  |
| setTag  | 设置DialogFragment的Tag，默认为“BaseDialog” |
| setCancelOutSide  | 点击对话框外部关闭对话框  |
| setWidthScale  | 设置宽度与屏幕宽度比例(0~1.0)  |
| setCancelOutSide  | 点击对话框外部关闭对话框 |
| setAnimStyle  | 点击对话框外部关闭对话框 |
| setViewHandler | 处理对话框中的View |