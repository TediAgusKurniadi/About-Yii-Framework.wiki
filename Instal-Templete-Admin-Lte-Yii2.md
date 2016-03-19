Pastikan composer Sudah Terinslat Di Koputer  Anda

* Jalankan Shell Xampp
* masuk Ke Folder Project C:\xampp\htdocs\advanced
* Ketik :composer require dmstr/yii2-adminlte-asset "2.*"

Internet Harus Online
***

* Setelah Selesai Instal

* Tabahkan components Di backend/config/main-local.php

* 'components' => [
*     'view' => [
*          'theme' => [
*              'pathMap' => [
*                 '@app/views' => '@vendor/dmstr/yii2-adminlte-asset/example-views/yiisoft/yii2-advanced-app'
*              ],
*          ],
*     ],
* ]