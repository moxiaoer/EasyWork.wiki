1. 首选创建集合所有Tab页面的Fragment类，该类继承`BaseHomeFragment`，同时添加相应布局文件id

```
public class IndexFragment extends BaseHomeFragment {

   ...

   @Override
   protected int getLayoutRes() {
       return R.layout.fragment_index;
   }

   ...
}
```

布局文件`fragment_index.xml`代码如下，这里的tab使用了开源的[FlycoTabLayout](https://github.com/H07000223/FlycoTabLayout#dependence)，可以自行查看完整的设置

**注意：`ViewPager`的id和`CommonTabLayout`的id请保持与下面示例一致**

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <android.support.v4.view.ViewPager
        android:id="@id/base_tabLayout_viewPager"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:layout_marginBottom="56dp"/>

    <com.flyco.tablayout.CommonTabLayout
        android:id="@id/base_tabLayout"
        android:layout_width="match_parent"
        android:layout_height="56dp"
        app:tl_iconWidth="32dp"
        app:tl_iconHeight="32dp"
        app:tl_textSelectColor="#2C97DE"
        app:tl_textUnselectColor="#66000000"
        app:tl_indicator_width="0dp"/>

</LinearLayout>
```

2. 设置该类为单例模式

```
public class IndexFragment extends BaseHomeFragment {

   ...

   public static IndexFragment newInstance() {
        Bundle args = new Bundle();
        IndexFragment fragment = new IndexFragment();
        fragment.setArguments(args);

        return fragment;
   }

   ...
}
```

3. 设置Tab的图标和标题，以及相应的page页

```
public class IndexFragment extends BaseHomeFragment {

   ...

   private String[] mTitles = {"首页", "信息", "联系人", "设置"};

   private int[] mIconUnselectIds = {
            R.drawable.tab_home_unselect, R.drawable.tab_speech_unselect,
            R.drawable.tab_contact_unselect, R.drawable.tab_more_unselect};

   private int[] mIconSelectIds = {
            R.drawable.tab_home_select, R.drawable.tab_speech_select,
            R.drawable.tab_contact_select, R.drawable.tab_more_select};

   @Override
   protected void initTable() {

       setmFragments(new BaseFragment[]{HomeFragment.newInstance(), MessageFragment.newInstance(),
            ContactsFragment.newInstance(),MessageFragment.newInstance()}); //设置page页

       setmIconSelectIds(mIconSelectIds); //设置选中的所有图标
       setmIconUnSelectIds(mIconUnselectIds); //设置未选中的所有图标
       setmTitles(mTitles); //设置标题

       setInitChooseTab(0); //设置默认选中的是第几页
   }

   ...
}

```
4. 创建所有的page页，都些类都是继承了`BaseFragment`，以HomeFragment为例，完整示例代码如下：

```
public class HomeFragment extends BaseFragment{


    public static HomeFragment newInstance() {

        Bundle args = new Bundle();
        HomeFragment fragment = new HomeFragment();
        fragment.setArguments(args);
        return fragment;

    }

    @Override
    public void initToolBar(Toolbar toolbar) {

    }

    @Override
    protected void getBundleExtras(Bundle bundle) {

    }

    @Override
    protected int getLayoutRes() {
        return R.layout.layout_home; //相应的布局资源文件id
    }

    @Override
    protected void initView(View view) {

    }

    @Override
    protected void initLogic() {

    }
}

```

5. 需要展示Tab的Activity继承`BaseSupportFragmentActivity`，完整的示例代码如下：

```
public class MainActivity extends BaseSupportFragmentActivity {


    @Override
    public SupportFragment setFragment() {
        return IndexFragment.newInstance(); //这里返回的是在第一步创建的Fragment的示例，用于将集合了Tab的Fragment加载到Activity中
    }

    @Override
    protected void getBundleExtras(Bundle bundle) {

    }

    @Override
    public void initPresenter() {

    }

    @Override
    public void initView() {


    }

    @Override
    public void initLogic() {

    }
}

```