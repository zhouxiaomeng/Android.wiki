
遇到问题：fragment should provider a default constructor 
解决方案：
将
public NesFragment(int pos){
	this.pos = pos;
}
替换成：
  public static NewsFragment newsInstance(int pos){
	  NewsFragment newsFragment = new NewsFragment();
        Bundle args = new Bundle();
        args.putInt("pos",pos);
        newsFragment.setArguments(args);
	   return newsFragment;
    }
原因：在Android中，对于缺省的Constructor 系统会进行销毁和重建，如果用它传数据，数据将会丢失