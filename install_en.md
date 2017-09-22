**install UMI Admin without composer require **

1.Download the newest master version, unzip files and move it under root of laravel folder <br>
2.modify composer.json file, add **"YM\\\\": "src/"** to psr-4 autoload <br>
3.after step 4, run command **composer dump-autoload**, then run command **php artisan umi:install** <br>
4.all done<br>