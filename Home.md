* 关于根据遍历的list的值做动态删除和动态编辑(根据当前的id做编辑或者删除)
 * 首先可以获取当前元素

***
<a href="javascript:;" class="ud_in_pick ml10"  onclick="deleteConfig(this)">删除</a>

***

* 然后在jquery方法中获取当前点击的元素的值
 * 下面的id包含在list所要遍历的list中
siblings 方法获取当前的元素的同级元素
var id = $(obj).siblings(".deleteConfigValue").val();
