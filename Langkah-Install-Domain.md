## Langkah Setup VPS (Ubuntu 14.04 x64) 
* Install EasyEngine `wget -qO ee rt.cx/ee && bash ee`  
* Install All Stack `ee stack install`  
* Install composer `curl -sS https://getcomposer.org/installer | php -- --filename=composer --install-dir=/usr/local/bin`  
* (Optional) Install Redis `ee stack install --redis`  
* Install Git  `apt-get install git`   

## Langkah Install Domain
* (Xshell): Create domain baru beserta database baru `ee site create domain.com --mysql`  
* (Xshell): Masuk ke directory domain `ee site cd domain.com`  
* (Xshell): Clone repository `git clone https://github.com/insfires/batic.git`  
* (WinSCP): Edit detail database di file `batic/.env` copy dari file `ee-config.php`    
* (Xshell): Masuk directory batic `cd batic`  
* (Xshell): Rubah public directory `ee site edit domain.com` dari `htdocs` ke `batic/public`  
* (Xshell): Update Vendor `composer install`  
* (Xshell): Generate Auto load `composer dump-autoload`  
* (Xshell): Installasi BaTic `php artisan batic:install` ikuti step by step nya    
* (Xshell): Rubah permission domain directorynya `chown -R www-data:www-data ../`    
* Login Admin, edit domainnya  
* Selebihnya bisa atur sesuka hati, bisa juga lihat2 artisan command    

## Langkah Setting CronJob
* (Xshell): Edit cronjob `crontab -e`  
* (Xshell): Tambahkan kode ini (paling bawah aja) `* * * * * php /var/www/domain.com/batic/artisan schedule:run >> /dev/null 2>&1`  

## Update Script
Ini enaknya kalo install git... pas ada update nggak perlu lagi replace2 file.... cukup pake perintah via SSH.
* (Xshell): Masuk ke directory domain `ee site cd domain.com`  
* (Xshell): Masuk ke directory batic `cd batic`  
* (Xshell): Update `git pull`  
* (Xshell): Update Vendor `composer update`  
* (Xshell): Generate Auto load `composer dump-autoload`  
* (Xshell): Balikkin permissionnya `chown -R www-data:www-data ../`  
  
### Spesial update 09 Maret 2017    
Spesial update untuk optimasi keyyword, pindah results keyword dari DB ke file, biar load site lebih wuzzzzz..... dan cache driver nggak bolak-balik mati.....
* (Xshell): Masuk ke directory domain `ee site cd domain.com`  
* (Xshell): Masuk ke directory batic `cd batic`  
* (Xshell): Update `git pull`  
* (Xshell): Update Vendor `composer update`  
* (Xshell): Generate Auto load `composer dump-autoload`  
* (Xshell): migrasi results `php artisan batic:migrate`  => prosesnya lama... tungguin aja.... jangan sampai koneksi terputus   
* (Xshell): hapus kolom results dari table keywords `php artisan migrate`    
* (Xshell): Balikkin permissionnya `chown -R www-data:www-data ../`  