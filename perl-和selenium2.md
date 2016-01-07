# perl 和selenium2
## 背景
需要从网站抓取一些信息，这个网站登录的时候，使用了js加密，这样就不能通过post明文密码和用户名直接登陆了。
利用selenium2 就可以跳过js加密这个过程。

## 方法

### step1 创建一个webdriver，你也可以称它为浏览器

```Perl
	#定义浏览器的的偏好，about:config, 比如首页是什么，下载文件存放在什么地方，等等
	my $profile = Selenium::Remote::Driver::Firefox::Profile->new();
	$profile->set_preference(
	   'browser.startup.homepage' => 'http://www.baidu.com',
	   'browser.download.folderList'=>2,
	   'browser.download.dir'=>'F:\\scifiner_sele2TEST\\',
         );
        #这里的driver就是浏览器
	my $driver=Selenium::Remote::Driver->new('firefox_profile' => $profile);
	 
```

### step2 定位webelement

```Perl
my $login_url="https://scifinder.cas.org/scifinder/login";
	$driver->get($login_url);
	my $username_elm=$driver->find_element_by_id("loginUser");
     #通过while 循环，防止网络太慢，页面没加载好找不到元素，很重要
	while(1)
       {
	   if($username_elm==0)
	   {
	       sleep(2);
	        $username_elm=$driver->find_element_by_id("loginUser");
	   }
	   else
	   {
	       last;	
	   }	
		
       }  
	
	$username_elm->send_keys($name); #往这个元素中填用户名
```
### step3 登陆
```Perl
my $login_elm=$driver->find_element_by_id("commandSignIn");
	$login_elm->click();	#模拟点击登陆按钮
	sleep (20);
```

## 总结
这是一个非常好的模块，值得一试。