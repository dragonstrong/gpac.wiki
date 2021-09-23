# 修改gui



![在这里插入图片描述](https://img-blog.csdnimg.cn/9a9c75e148b14eaaadad4011b7b7e054.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 1. 可能与修改GUI有关

![在这里插入图片描述](https://img-blog.csdnimg.cn/b916246f211747a9a0636cdd71560eec.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 2. 定义了GF_MPD_AdaptationSet、GF_MPD_Representation、GF_MPD_SegmentList等结构体,分别对应mpd文件中的AdaptationSet、Representation、SegmentList

`/gpac_public/include/gpac/mpd.h`

`/gpac_public/src/media_tools/mpd.c`


![在这里插入图片描述](https://img-blog.csdnimg.cn/2fddb8e91e584f58a32499fbdf728c47.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 3. 可能与dash协议码率选择、srd描述符有关

`/gpac_public/src/filters/dasher.c`

![在这里插入图片描述](https://img-blog.csdnimg.cn/507a0a5b8a6247d1bb780512f26dcd22.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 4. 生成mpd文件

![在这里插入图片描述](https://img-blog.csdnimg.cn/2cf74156aeb7441790d300d14d47c093.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 5. 根据url下载分片
`src/media_tools/dash_client.c`**中的**`gf_dash_download_resource`**函数 ：**

![在这里插入图片描述](https://img-blog.csdnimg.cn/52e834b784484e19a7796b9bf5ba49b5.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 6. 修改GUI布局

**参照main_menu.xml和strings.xml**

 ` /gpac_public/applications/osmo4_android_studio/app/src/main/res/menu/main_menu.xml`

![在这里插入图片描述](https://img-blog.csdnimg.cn/374aee5a2efb47feb6843b06ee13b57b.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)

## 7. 菜单触发事件


`/gpac_public/applications/osmo4_android_studio/app/src/main/java/com/gpac/Osmo4/Osmo4.java`

![在这里插入图片描述](https://img-blog.csdnimg.cn/8d4e78480b6d4761be7e6ae3bb60ade3.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBAZHJhZ29uc3Ryb25n,size_20,color_FFFFFF,t_70,g_se,x_16)


# 修改GUI注意事项

**keyboard一定要保留，它就是面板，否则程序会闪退**

![在这里插入图片描述](https://img-blog.csdnimg.cn/2f2f84e4a1714c889ffd41a58c50ab82.png)

最简GUI链接：[https://github.com/dragonstrong/gpac/tree/master/simple_gui](https://github.com/dragonstrong/gpac/tree/master/simple_gui)
