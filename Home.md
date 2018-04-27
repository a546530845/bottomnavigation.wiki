Welcome to the bottomnavigation wiki!
1.底部导航代码中有两种方式
测试展现形式如下：<br>
![](https://github.com/a546530845/bottomnavigation/blob/master/app/src/main/image/1.png)<br>
代码为2类：
第一类：google给我们制定的福利
布局：<android.support.percent.PercentRelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    >

    <!--<FrameLayout-->
    <!--android:id="@+id/fl_fragment"-->
    <!--android:layout_width="match_parent"-->
    <!--android:layout_height="match_parent"-->
    <!--android:layout_above="@+id/bottomNavigationView"-->
    <!--/>-->
    <android.support.v4.view.ViewPager
        android:id="@+id/viewpager"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_above="@+id/bottomNavigationView" />



    <android.support.design.widget.BottomNavigationView
        android:id="@+id/bottomNavigationView"
        android:layout_width="match_parent"
        android:layout_height="50dp"
        android:layout_alignParentBottom="true"
        app:itemIconTint="@drawable/selector_bottom_navigation"
        app:itemTextColor="@drawable/selector_bottom_navigation"
        app:menu="@menu/menu_bottom_navigation"
        android:background="#50000000"
        />
</android.support.percent.PercentRelativeLayout>
最为主要的就是google提供的这个类
android.support.design.widget.BottomNavigationView，另外则是需要制定menu,这里面的就是你的底部导航样式
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <item
        android:id="@+id/item_1"
        android:icon="@mipmap/img_1"
        android:title="@string/menu_bottom_navigation1"
        />
    <item
        android:id="@+id/item_2"
        android:icon="@mipmap/img_2"
        android:title="@string/menu_bottom_navigation2"
      />

    <item
        android:id="@+id/item_3"
        android:icon="@mipmap/img_3"
        android:title="@string/menu_bottom_navigation3"
        />

</menu>
第二类：自定义
package com.zxg.bottomnavigation;

import android.content.Context;
import android.content.res.TypedArray;
import android.graphics.Color;
import android.graphics.drawable.Drawable;
import android.util.AttributeSet;
import android.view.Gravity;
import android.view.View;
import android.widget.ImageView;
import android.widget.LinearLayout;
import android.widget.TextView;

/**
 * Author ：zxg on 2018/4/18 14:42
 * email : remotecountry@163.com
 * date : 2018/4/18
 */

/**
 * 必须设置图片和文字颜色
 */
public class BottomView extends LinearLayout {
    /**
     * 选中状态默认为false
     */
    private boolean check  = false;
    private Drawable drawable_selected;
    private Drawable drawable_normal;
    private int bottom_text_color_selected;
    private int bottom_text_color_normal;
    private String text_content = "幸福";
    private View lineView;
    private ImageView imageView;
    private TextView textView;
    /**
     * 默认title的文字颜色,单位sp
     */
    private final int default_title_text_color = Color.parseColor("#88000000");

    public BottomView(Context context) {
        this(context, null);
    }

    public BottomView(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public BottomView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        initByAttributes(context,attrs,defStyleAttr);
    }

    /**
     * 实例化传入数据，和设置数据
     * @param context
     * @param attrs
     * @param defStyleAttr
     */
    private void initByAttributes(Context context, AttributeSet attrs, int defStyleAttr) {
        //获取xml中传入的数据
        TypedArray attributes = context.getTheme().obtainStyledAttributes(attrs, R.styleable.BottomView, defStyleAttr, 0);
        check = attributes.getBoolean(R.styleable.BottomView_bottomview_check,false);
        drawable_normal = attributes.getDrawable(R.styleable.BottomView_bottomview_image_src_normal);
        drawable_selected = attributes.getDrawable(R.styleable.BottomView_bottomview_image_src_selected);
        bottom_text_color_normal = attributes.getColor(R.styleable.BottomView_bottomview_text_color_normal, default_title_text_color);
        bottom_text_color_selected = attributes.getColor(R.styleable.BottomView_bottomview_text_color_selected, default_title_text_color);
        text_content = attributes.getString(R.styleable.BottomView_bottomview_text_content);
        attributes.recycle();

        //设置布局和布局view的数据
        lineView = View.inflate(context, R.layout.bottom_view, null);
        this.addView(lineView);
        this.setGravity(Gravity.CENTER);//设置居中
        imageView = lineView.findViewById(R.id.bottom_iv);
        textView = lineView.findViewById(R.id.bottom_tv);

        changeCheckStatus(check);

    }
    /**
     * 设置选中状态
     * @param checkStatus
     */
    public void changeCheckStatus(boolean checkStatus){
        this.check = checkStatus;
        if(!check){
            if (null != drawable_normal) {
                imageView.setImageDrawable(drawable_normal);
            }
            if (null != text_content) {
                textView.setText(text_content);
            }
            textView.setTextColor(bottom_text_color_normal);
        }else {
            if (null != drawable_selected) {
                imageView.setImageDrawable(drawable_selected);
            }
            if (null != text_content) {
                textView.setText(text_content);
            }
            textView.setTextColor(bottom_text_color_selected);
        }
    }
//    private void setImageSrc(int resourceSrc) {
//        imageView.setImageResource(resourceSrc);
//    }
//
//    private void setTextColor(int resourceColor) {
//        textView.setTextColor(resourceColor);
//    }
//
//    private void setText_content(String text_content) {
//        textView.setText(text_content);
//    }
}
以上为自定义类
布局使用上  <com.zxg.bottomnavigation.BottomView
                android:id="@+id/bottom_3"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_weight="1"
                android:clickable="true"
                android:onClick="onClickEvent"
                zxg:bottomview_image_src_normal="@mipmap/img_3"
                zxg:bottomview_image_src_selected="@mipmap/img_3_selected"
                zxg:bottomview_text_color_normal="@color/colorLightGreen"
                zxg:bottomview_text_color_selected="@color/colorTextGrey"
                zxg:bottomview_text_content="测试3"></com.zxg.bottomnavigation.BottomView>


以上两类，具体使用代码可在源代码中看到
异同点：
都可以做到底部导航
，google提供的相对简单使用，动画好，但是可制定性差，如果有很多自己的东西的话会显示出不够来
，自定义的可以做到自己修改，对于各种配置比较好，适应各种要求
2.dialog模块封装，不具述
3.loadviewhelper，不具述<br>
![](https://github.com/a546530845/bottomnavigation/blob/master/app/src/main/image/2.png)

