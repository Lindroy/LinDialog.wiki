MaterialDialog是一个简单的Material Design风格的提示对话框，外观和用法都类似于原生的AlertDialog。
## 基本用法：
```kotlin
        MaterialDialog.build(supportFragmentManager)
                .setThemeStyle(R.style.MaterialDialogStyle)
                .setTitle(R.string.app_name)
                .setMessage("这是一个提示对话框")
                .setShowNeuButton(true)
                .setNeutralText("不确定")
                .setCancelOutSide(true)
                .setCanDismiss(false)
                .setPosClickListener {
                    shortToast("确定")
                    it.dismiss()
                }
                .setNegClickListener {
                    shortToast("取消")
                    it.dismiss()
                }
                .setNeuClickListener {
                    shortToast("不确定")
                    it.dismiss()
                }
                .show()
```
按钮的文字和颜色可以在资源文件中覆盖：

文字：
```xml
    <string name="material_dialog_positive_text">确定</string>
    <string name="material_dialog_negative_text">取消</string>
    <string name="material_dialog_neutral_text">""</string>
```
颜色：
```xml
    <color name="material_dialog_positive_text_color">@android:color/holo_blue_dark</color>
    <color name="material_dialog_negative_text_color">@android:color/holo_red_light</color>
    <color name="material_dialog_neutral_text_color">@android:color/darker_gray</color>
```

## 方法列表
提供的方法参见下表：

| 方法名称 | 说明  |
| :----------- | :------------ |
|   setTitle  | 设置标题 |
|   setMessage  |  设置信息文字 |
| setPositiveText  | 设置Positive按钮（即右侧的“确认”）文字  |
|  setNegativeText | 设置Negative按钮（即中间的“取消”）文字  |
| setNeutralText  | 设置Neutral按钮（即最左侧的按钮）文字  |
| setPosTextColor  | 设置Positive按钮的文字颜色  |
| setPosTextColorId  |  设置Positive按钮的文字颜色 |
| setNegTextColor  | 设置Negative按钮的文字颜色  |
|  setNegTextColorId |  设置Negative按钮的文字颜色 |
|  setNeuTextColor |  设置Neutral按钮的文字颜色 |
|  setNeuTextColorId |  设置Neutral按钮的文字颜色 |
| setShowNegButton | 是否显示Negative按钮，默认为true，显示	|
| setShowNeuButton | 是否显示Neutral按钮，默认为false，不显示	|
| setTag | 设置Dialog的Tag，默认为MaterialDialog	|
| setCanDismiss | 点击对话框上的按钮是否可以关闭对话框，默认为true	|
| setThemeStyle | 设置对话框的主题样式 |
| setAnimStyle | 设置对话框的动画样式 |
| setCancelOutSide | 点击对话框外部关闭对话框 |
| setPosClickListener | Positive按钮的点击监听 |
| setNegClickListener | Negative按钮的点击监听 |
| setNeuClickListener | Neutral按钮的点击监听 |
| setDismissListener | 对话框关闭的监听 |
