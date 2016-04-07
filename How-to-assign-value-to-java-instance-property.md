## How to assign value to java instance property in lua script


Q: The last line in the following code snippet will cause crash in Android Application. 

<pre>local layoutParamsClazz = luajava.bindClass("android.widget.LinearLayout$LayoutParams")
local layoutParams = luajava.newInstance("android.widget.LinearLayout$LayoutParams",
layoutParamsClazz.MATCH_PARENT,100);
layoutParams.weight = 0.5</pre>

A: The luajava does not support __newindex metamethod for java instance object. 