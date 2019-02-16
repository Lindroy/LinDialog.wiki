`BottomListDialog`是一个简单底部列表对话框，可以设置每一项的高度、文字大小、颜色，以及分割线等。
### 基本用法
```kotlin
        BottomListDialog.build(supportFragmentManager)
                .setBackgroundResource(R.drawable.shape_bottom_dialog)
                .setDivider(R.drawable.shape_divider)
                .setDividerPadding(dp2px(20))
                .setItemHeight(dp2px(50))
                .setItemTextColorId(R.color.text_gray)
                .setItemTextSize(16F)
                .addItems(resources.getStringArray(R.array.Cities))
                .setItemTextCenter()
                .setOnItemClickListener { position, name, itemView, dialog ->
                    shortToast("你点击了第${position}个：$name")
                    dialog.dismiss()
                }
                .show()
```

### 方法列表
| 方法名称  | 说明  |
| :------------ | :------------ |
| addItem | 在对话框中添加Item |
| addItems | 在对话框中添加一组Item |
| setBackground  | 设置对话框背景 |
|  setBackgroundResource | 设置对话框背景资源Id  |
| setBackgroundColorId  | 设置对话框背景颜色  |
| setItemHeight  | 设置Item的高度，单位为px  |
| setItemTextSize  | 设置item的字体大小，单位为sp  |
| setItemTextColor  | 设置item的字体颜色 |
| setItemTextColorId  | 设置item的字体颜色Id |
| setItemTextGravity  | 设置item文字的位置 |
| setItemTextCenter  | 设置item文字居中 |
| setItemPadding  | 设置item的padding值 |
| setDivider  | 设置分割线 |
| setDividerPadding  | 设置分割线左右的padding |
| setOnItemClickListener  | item的点击监听事件 |