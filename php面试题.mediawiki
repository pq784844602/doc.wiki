基础题：
1.表单中 get与post提交方法的区别?  
答:get是发送请求HTTP协议通过url参数传递进行接收,而post是实体数据,可以通过表单提交大量信息.

2.session与cookie的区别?
答:session:储存用户访问的全局唯一变量,存储在服务器上的php指定的目录中的（session_dir）的位置进行的存放     cookie:用来存储连续訪問一个頁面时所使用，是存储在客户端，对于Cookie来说是存储在用户WIN的Temp目录中的。      两者都可通过时间来设置时间长短

3. 禁用COOKIE 后 SEESION 还能用吗?
在php中能：在asp中不能；
在PHP中，通过相关的配置，可以让Session不依赖Cookie而存在。
PHP中的Session在默认情况下是使用客户端的Cookie来保存Session ID的，所以当客户端的cookie出现问题的时候就会影响Session了。必须注意的是：Session不一定必须依赖Cookie，这也是Session相比Cookie的高明之处。当客户端的Cookie被禁用或出现问题时，PHP会自动把Session ID附着在URL中，这样再通过Session ID就能跨页使用Session变量了。但这种附着也是有一定条件的，即“php.ini中的session.use_trans_sid = 1“，或者编译时打开打开了“--enable-trans-sid”选项。

4.写出你常用的linux命令

5.说明下列HTTP状态码代表什么意思
200, 301, 404, 502, 503 
答：
200 OK 一切正常，对GET和POST请求的应答文档跟在后面。 
301 Moved Permanently 客户请求的文档在其他地方，新的URL在Location头中给出，浏览器应该自动地访问新的URL 
404 Not Found 无法找到指定位置的资源。这也是一个常用的应答。 
502 Bad Gateway 服务器作为网关或者代理时，为了完成请求访问下一个服务器，但该服务器返回了非法的应答。 
503 Service Unavailable 服务器由于维护或者负载过重未能应答。例如，Servlet可能在数据库连接池已满的情况下返回503。服务器返回503时可以提供一个Retry-After头。

6.PHP中include()与require()的区别说明
require一个文件存在错误的话，那么程序就会中断执行了，并显示致命错误,这个函数通常放在 PHP 程序的最前面。
include一个文件存在错误的话，那么程序不会中端，而是继续执行，并显示一个警告错误，这个函数一般是放在流程控制的处理部分中。

7.写一个函数，能够遍历一个文件夹下的所有文件和子文件夹。
function listDir($dir = '.'){
	if ($handle = opendir($dir)) {
		while (false !== ($file = readdir($handle))) {
			if($file == '.' || $file == '..'){
				continue;
			}
			if(is_dir($sub_dir = realpath($dir.'/'.$file))){
				echo 'FILE in PATH:'.$dir.':'.$file.'<br>';
				listDir($sub_dir);
			}else{
				echo 'FILE:'.$file.'<br>';
			}
		}
		closedir($handle);
	}
}
8、写一个排序算法，可以是冒泡排序或者是快速排序，假设待排序对象是一个维数组。

9、MySQL数据库中的字段类型varchar和char的主要区别是什么?那种字段的查找效率要高，为什么?
答：Varchar是变长，节省存储空间，char是固定长度。查找效率要char型快，因为varchar是非定长，必须先查找长度，然后进行数据的提取，比char定长类型多了一个步骤，所以效率低一些

10、mysql innodb myisam 区别
答：http://blog.sina.com.cn/s/blog_6e322ce70100xwve.html

11、mysql性能优化


