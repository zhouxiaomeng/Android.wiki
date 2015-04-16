getSectionForPosition() //根据该项的位置，获得所在分类的索引号
getPositionForSection() //根据分类列的索引号，获得该列的

widget.SectionIndexer这个接口中有三个方法：

1、Object[] getSections();

2、int getPositionForSection(int section);

3、int getSectionForPosition(int position);

关于SectionIndex的简单应用和常见问题：http://www.csdn.net/tag/SectionIndexer