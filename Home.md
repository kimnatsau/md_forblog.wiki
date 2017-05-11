## Установка transmission (Minidlna, MC, LAMP (LinuxApacheMysqlPhp) и многое другое) на WD My Cloud f/w v04.xx.xx

 Репозиторий (Архив) софта, собранного для 4й версии официальной прошивки. (Для 3ей версии официальной прошивки используйте официальный репозиторий ftp.debian.org)
 Первым делом зайдите в администрирование и включите доступ по SSH.
 Запускаем, вбиваем адрес WDMC. Пользователь/пароль по умолчанию: root / welc0me

* Софт из моего репозитория можно ставить и в основную систему, но всёже лучше в Chroot - Меньше шансов сломать всё нафиг, да и проще восстановить после обновления прошивки.
* [Google Drive](https://drive.google.com/open?id=0B_6OlQ_H0PxVRXF4aFpYS2dzMEE&e=36232980 )
* [Зеркало #1](http://ftp.anionix.ru/WDMyCloud/WDMyCloud-Gen1/Chroot/&e=36232980 )
* [Зеркало #2](http://anionix.ddns.net/WDMyCloud/WDMyCloud-Gen1/Chroot/&e=36232980)
* [Зеркало #3](http://wd.hides.su/fox_exe/WDMyCloud-Gen1/Chroot/&e=36232980)


 Можно закинуть в папку Public, задать права на выполнение, и выполнить:
 ```
chmod a+x chroot-j64k.sh && ./chroot-j64k.sh
```
 Ну или качать прямо с моего сайта средствами самого девайса:
 ```
wget http://anionix.ddns.net/WDMyCloud/WDMyCloud-Gen1/Chroot/chroot-j64k.sh
chmod a+x chroot-j64k.sh && ./chroot-j64k.sh
```
После установки - нужно зайти в чрут и установить то, что хотим:
```
chroot /DataVolume/debian /bin/bash
apt update && apt upgrade
apt install transmission-daemon minidlna
```
 * Внимание: Папка "/DataVolume/shares" внутри чрута находится в "/mnt/"

 ## Донастройка Transmission Выполнить внутри Chroot'а (Предполагается, что Transmission уже установлен):
 ```
/etc/init.d/transmission-daemon stop
rm /root/.config/transmission-daemon/settings.json
ln -s /etc/transmission-daemon/settings.json /root/.config/transmission-daemon/settings.json
sed -i "s|\"rpc-whitelist-enabled\": true,|\"rpc-whitelist-enabled\": false,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"cache-size-mb\": 4,|\"cache-size-mb\": 8,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"port-forwarding-enabled\": false,|\"port-forwarding-enabled\": true,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"ratio-limit-enabled\": false,|\"ratio-limit-enabled\": true,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"scrape-paused-torrents-enabled\": true,|\"scrape-paused-torrents-enabled\": false,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"trash-original-torrent-files\": false,|\"trash-original-torrent-files\": true,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"umask\": 18,|\"umask\": 2,|g" /etc/transmission-daemon/settings.json
sed -i "s|\"download-dir\": \"/var/lib/transmission-daemon/downloads\",|\"download-dir\": \"/mnt/Public/Downloads\",|g" /etc/transmission-daemon/settings.json
/etc/init.d/transmission-daemon start
```
 ## Донастройка Minidlna/etc/init.d/minidlna stop
 ```
sed -i 's|media_dir=/var/lib/minidlna|media_dir=/mnt/Public|g' /etc/minidlna.conf
rm -f /var/lib/minidlna/files.db
/etc/init.d/minidlna start
```
Чего ещё есть в репозитории:

* Transmission-daemon
* mc
* minidlna
* ffmpeg
* curl
* rsync
* ntfs-3g
* htop
* zip, unzip, unrar, unrar-free, p7zip, p7zip-full, p7zip-rar
* locales
* openssh-server
* Web-server (apache2, php5, mysql-server/client)
* Bash + Base-files и прочий базовый хлам для создания Chroot окружения (debootstrap)



Полный список пакетов в репозитории:[http://ftp.anionix.ru/dists/jessie-64k/](http://ftp.anionix.ru/&e=36232980)

Ps: Добавлю и другие пакеты из официального репозитория, по запросу.


