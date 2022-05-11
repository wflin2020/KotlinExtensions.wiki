* textColor(@ColorRes id: Int)
```
binding.tv.textColor(R.color.white)
``` 

* underLine()<br>
bold()<br>
deleteLine()
```
binding.tv.underLine()
binding.tv.bold()
binding.tv.deleteLine()
```

* font(@FontRes resId: Int)
```
binding.tv.font(R.font.noto_serif)
```

* setColorSpan(str: String, @ColorRes id: Int)
```
binding.tv.text = "https://github.com/wflin2020/KotlinExtensions"
binding.tv.setColorSpan("KotlinExtensions", android.R.color.holo_red_light)
```

* setClickSpan(str: String,@ColorInt color: Int,block: () -> Unit,isUnderlineText: Boolean = false)
```
binding.tv.text = "https://github.com/wflin2020/KotlinExtensions"
binding.tv.setClickSpan("KotlinExtensions", Color.parseColor("#ffff4444"), {
        // do something here
}, true)
```


* setDrawableLeft(drawable: Int, padding: Int = 0)<br> setDrawableRight(drawable: Int, padding: Int = 0)<br>
setDrawableTop(drawable: Int, padding: Int = 0)<br>
setDrawableBottom(drawable: Int, padding: Int = 0)
```
binding.tv.setDrawableLeft(R.drawable.ic_launcher_foreground, 10)
```