## How to assign value to java instance property in lua script



`printf()`
`local layoutParamsClazz = luajava.bindClass("android.widget.LinearLayout$LayoutParams")
local layoutParams = luajava.newInstance("android.widget.LinearLayout$LayoutParams",
layoutParamsClazz.MATCH_PARENT,100);
layoutParams.weight = 0.5`