** 如果不能正常使用composer的小伙伴可以按照以下流程操作**
1. 下载最新的master版本或者最初可安装v0.1.2.2版本（点击branch然后点击tags选择v0.1.2.2，然后下载）
1. 解压并且将得到的src文件夹放到laravel框架的根目录
1. 修改根目录下的composer.json文件，添加 "YM\\\\": "src/" 到 psr-4 自动加载下。
1. 在执行完第4步的时候（也就是修改完了env文件 并且 添加完了服务提供者之后） 执行命令 composer dump-autoload， 然后再执行第5步 php artisan umi:install 之后就大工告成了