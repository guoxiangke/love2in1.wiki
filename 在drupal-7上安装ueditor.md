https://www.drupal.org/project/ueditor


UEditor (百度编辑器) is Baidu web front-end R & D department developed
WYSIWYG rich text web editor, with a lightweight, customizable,
and focus on user experience and other characteristics,
the open source BSD license, allowing free use and modify the code.

I have used many editors, but ultimately I think UEditor is the best, so I want more people to know and use it.

if you have any question about this module, please create a
issue and let me know, I will always always always ...keep
actively maintained, enjoy!

Demo: http://ueditor.baidu.com/website/onlinedemo.html
The demo is chinese, You can use the English version on your download.

Installation
-------------
1. Download the ueditor in
http://ueditor.baidu.com/website/index.html.
2. Unzip it into sites/all/libraries,
so that there's like sites/all/libraries/ueditor/ueditor.all.js.
3. Do like this https://drupal.org/node/2286333
4. Enabled ueditor module.
5. Go to admin/people/permissions and grant permission to any roles that need to be
able to upload file with ueditor.
6. Configure the module at admin/config/content/wysiwyg (You must save at least
once, so that the editor is initialized, otherwise, the editor does not appear)
7. Configure the module at admin/config/content/ueditor (Optional)

Known Issues
-----------------
#2286333: switch the text format, the editor disappears
#2286537: with field_image upload,the editor disappears

Tips: The official website of the Chinese,
You can use the google translation, the operation so easy.

Project Information

Maintenance status: Actively maintained
Development status: Under active development
Module categories: Content, Content Display, Filters/Editors, Third-party Integration
Reported installs: 95 sites currently report using this module. View usage statistics.
Downloads: 675
Last modified: August 3, 2014
Downloads

Other releases
Version	 Download	 Date	 Links
7.x-2.2	tar.gz (20.01 KB) | zip (23.92 KB)	 2014-Aug-03	Notes
Development releases
Version	 Download	 Date	 Links
7.x-2.x-dev	tar.gz (20.01 KB) | zip (23.93 KB)	 2014-Aug-03	Notes
View all releases

http://ftp.drupal.org/files/projects/ueditor-7.x-2.2.tar.gz


这节课，我们讲下如何在drupal下安装 百度编辑器ueditor。
1、先安装两个模块：WYSIWYG 和 Libraries
2、下载百度编辑器ueditor代码 
选择php版 utf-8那个。
然后解压到sites/all/libraries 并改名为ueditor即可。
百度编辑器演示：http://ueditor.baidu.com/website/onlinedemo.html
3、下载并安装 druapl模块ueditor
4、接下来看视频如何安装。
目前这个模块有几个问题：(2014-Jul-10 7.x-2.1这个版本)
1、切换 格式时。 When you switch the format, the editor disappears ,
解决方法看：  https://www.drupal.org/node/2286333
2、在admin/config/development/performance， 使用 合并 JavaScript 文件时， 编辑器会消失。
3、图片上传没有使用imce这个模块。用的是另一种上传图片的方式，这不是问题，但对于要使用imce模块的用户来说不方便。
4、还没有中文语言包 在 https://localize.drupal.org/translate/downloads （这个用户可以自己翻译，具体看第4课）

