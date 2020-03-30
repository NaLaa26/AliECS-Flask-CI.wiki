# 预览配置

想要预览OSS上的图片，需要进行以下设置。

1. 确认上传的文件类型为图片类型(如：image/jpeg)。

   目前的upload/jpg接口默认会把图片设置为jpg格式，所以这一步不需要额外设置

2. 绑定一个用户域名

   a. 对于绑定域名，首先需要一个认证过的域名。然后是基于已有域名进行操作。

   选择域名服务——解析设置——添加记录，添加域名解析设置：

   ![1585559963224](D:\AliECS-Flask-CI.wiki\images\解析设置列表.png)

   ![1585559738978](D:\AliECS-Flask-CI.wiki\images\解析设置.png)

   b. 找到OSS对象设置，选择Bucket列表——Bucket——传输管理——绑定用户域名

   ![1585560102742](D:\AliECS-Flask-CI.wiki\images\OSS域名管理.png)

   绑定好域名以后，等待域名服务器更新（几分钟）后，即可成功访问

   ![1585560244889](D:\AliECS-Flask-CI.wiki\images\OSS域名添加.png)

   添加完成后，即可在浏览器中使用域名访问资源了。

   ![1585560428018](D:\AliECS-Flask-CI.wiki\images\OSS图片预览.png)

