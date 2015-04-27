requestWindowFeature(Window.FEATURE_NO_TITLE)
menu: 在界面上显示，又不占用界面空间，

menu1.xml

<menu xmlns:android="http://schemas.android.com/apk/res/android" >
<item
android:id="@+id/add_item"
android:title="Add"/>
<item
android:id="@+id/remove_item"
android:title="Remove"/>
</menu>

在Activity中调用 onCreateOptionsMenu（）方法进行数据加载
  getMenuInflater().inflate(R.menu.menu1,menu);
  return true; //允许菜单显示出来
菜单响应事件：
public boolean onOptionsItemSelected(MenuItem item) {
switch (item.getItemId()) {
case R.id.add_item:
Toast.makeText(this, "You clicked Add", Toast.LENGTH_SHORT).show();
break;
case R.id.remove_item:
Toast.makeText(this, "You clicked Remove", Toast.LENGTH_SHORT).show();
break;
default:
}

Intent 是Android 程序中各组件之间进行交互的一种重要方式，它不仅可以指明当前组
件想要执行的动作，还可以在不同组件之间传递数据

隐式Intent 则含蓄了许多，它并不明确指出我们想要启动哪一个活
动，而是指定了一系列更为抽象的action 和category 等信息，然后交由系统去分析这个Intent，
并帮我们找出合适的活动去启动

使用隐式Intent，我们不仅可以启动自己程序内的活动，还可以启动其他程序的活动，
这使得Android 多个应用程序之间的功能共享成为了可能。