#### getColorCompat(@ColorRes id: Int)
```
binding.tv.setBackgroundColor(getColorCompat(R.color.white))
```

#### getDrawableCompat(@DrawableRes id: Int)
```
binding.tv.background = getDrawableCompat(R.drawable.ic_launcher_foreground)
```

#### intent()
```
startActivity(intent<MainActivity>())
```

#### intent(body: Intent.() -> Unit)
```
val intent = intent<MainActivity> {
    putExtra("json", assetsToString("devices.json"))
}
startActivity(intent)
```

#### launch()
```
launch<MainActivity>()
```

#### launch(body: Intent.() -> Unit)
```
launch<MainActivity> {
    putExtra("json", assetsToString("devices.json"))
}
```

#### startService()
```
startService<RecordService>()
```

#### versionCode, versionName
```
val text = """
    versionName:$versionName,
    versionCode:$versionCode
""".trimIndent()
```

#### assetsToString(fileName: String)
```
assetsToString("devices.json"))
```

#### copyToClipboard(content: String)
```
copyToClipboard("This is a test message!")
```


#### hasPermission(vararg permissions: String)
```
val hasPermission = hasPermission(
    Manifest.permission.RECORD_AUDIO,
    Manifest.permission.ACCESS_FINE_LOCATION
)
```

#### getBoolean(@BoolRes id: Int)
```
getBoolean(R.bool.goNext)
```

#### getInteger(@IntegerRes id: Int) 
```
getInteger(R.integer.material_motion_duration_long_1)
```