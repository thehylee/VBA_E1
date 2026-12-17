1. 기본 패키지 업데이트

먼저 SSH 접속 후:

sudo -i

apt update
apt full-upgrade -y

apt install -y \
  nginx \
  mariadb-server \
  unzip \
  curl \
  wget \
  bzip2 \
  tar \
  ca-certificates \
  redis-server \
  certbot \
  python3-certbot-nginx

설치 확인:

nginx -v
mariadb --version

Debian 13에서 PHP 8.4가 기본 PHP이므로 다음을 설치합니다.

apt install -y \
  php8.4-fpm \
  php8.4-cli \
  php8.4-common \
  php8.4-mysql \
  php8.4-gd \
  php8.4-curl \
  php8.4-xml \
  php8.4-mbstring \
  php8.4-zip \
  php8.4-intl \
  php8.4-bcmath \
  php8.4-gmp \
  php8.4-imagick \
  php8.4-apcu \
  php8.4-redis

Nextcloud가 요구하는 주요 PHP 모듈에는 curl, GD, xml, mbstring, zip, pdo_mysql 등이 포함됩니다. intl 등은 추가로 권장됩니다.

확인:

php -v
php -m

특히:

php -m | grep -E 'curl|gd|xml|mbstring|zip|intl|mysqli|pdo_mysql|apcu|redis'
2. 서비스 활성화
systemctl enable --now nginx
systemctl enable --now mariadb
systemctl enable --now php8.4-fpm
systemctl enable --now redis-server

확인:

systemctl status nginx
systemctl status mariadb
systemctl status php8.4-fpm
systemctl status redis-server
3. MariaDB 초기 보안 설정
mariadb-secure-installation

각 질문에 보통 다음처럼 설정하면 됩니다.

Switch to unix_socket authentication [Y/n] Y
Change the root password? [Y/n] N
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y

그다음 Nextcloud 전용 DB와 사용자를 만듭니다.

mariadb

MariaDB에서:

CREATE DATABASE nextcloud
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;

CREATE USER 'nextcloud'@'localhost'
  IDENTIFIED BY '여기에_긴_랜덤_비밀번호';

GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextcloud'@'localhost';

FLUSH PRIVILEGES;

EXIT;

예를 들어 DB 비밀번호는 반드시 충분히 긴 랜덤 문자열을 사용하세요.

Nextcloud는 MariaDB/MySQL에서 InnoDB와 READ COMMITTED 등의 조건을 요구합니다.

4. MariaDB 설정

Pi 3B+에서는 기본값을 그대로 사용하는 것보다 메모리를 조금 줄이는 것이 좋습니다.

nano /etc/mysql/mariadb.conf.d/60-nextcloud.cnf

다음 정도로 넣습니다.

[mysqld]
innodb_buffer_pool_size = 128M
innodb_log_file_size = 32M
innodb_file_per_table = 1
transaction_isolation = READ-COMMITTED
character-set-server = utf8mb4
collation-server = utf8mb4_general_ci

저장 후:

systemctl restart mariadb

확인:

mariadb -e "SHOW VARIABLES LIKE 'transaction_isolation';"
5. Nextcloud 다운로드

Nextcloud는 공식 서버 배포본(tarball)을 사용하는 방법이 가장 단순합니다. 공식 문서도 Linux 수동 설치에서 tar archive 방식을 안내합니다.

먼저:

cd /tmp

최신 버전을 자동으로 가져오는 대신, 설치 시점의 안정 버전을 확인해서 지정하는 것을 권장합니다.

예:

wget https://download.nextcloud.com/server/releases/nextcloud-34.0.0.tar.bz2

압축 해제:

tar -xjf nextcloud-34.0.0.tar.bz2
mv nextcloud /var/www/

권한:

chown -R www-data:www-data /var/www/nextcloud

공식 문서에서도 occ 실행과 Nextcloud 디렉터리의 소유자를 www-data로 설정하도록 안내합니다.

6. Nextcloud 데이터 디렉터리

중요합니다.

가능하면 Nextcloud의 data를 웹 루트인 /var/www 바깥에 두는 게 좋습니다. Nextcloud 공식 보안 문서도 데이터 디렉터리를 웹 루트 밖에 두는 것을 권장합니다.

예를 들어 외장 SSD를 /mnt/nextcloud-data로 마운트한다고 하면:

mkdir -p /mnt/nextcloud-data

chown -R www-data:www-data /mnt/nextcloud-data

chmod 750 /mnt/nextcloud-data

Pi 3B+에서 Nextcloud를 실제 파일 저장용으로 쓸 거라면 SD카드보다는 USB SSD를 강력히 추천합니다.

7. PHP 8.4 설정

Pi 3B+에서는 PHP-FPM 프로세스 수를 적게 잡아야 합니다.

nano /etc/php/8.4/fpm/pool.d/www.conf

다음 항목을 찾아:

pm = dynamic
pm.max_children = 5

Pi 3B+라면 우선:

pm = dynamic
pm.max_children = 3
pm.start_servers = 1
pm.min_spare_servers = 1
pm.max_spare_servers = 2
pm.max_requests = 500

Nextcloud 공식 튜닝 문서에서도 PHP-FPM의 기본 pm.max_children=5가 동시 요청을 제한할 수 있으며, 메모리 누수에 대비해 pm.max_requests를 설정할 수 있다고 설명합니다.

PHP 설정:

nano /etc/php/8.4/fpm/php.ini

다음 값을 찾아 수정합니다.

memory_limit = 512M

upload_max_filesize = 10G
post_max_size = 10G

max_execution_time = 3600
max_input_time = 3600

output_buffering = 0

date.timezone = Asia/Seoul

Pi 3B+에서 memory_limit=512M이라고 해서 항상 512MB를 사용하는 것은 아니지만, 1GB RAM에서 여러 PHP worker가 동시에 동작하면 메모리가 부족해질 수 있습니다.

8. APCu 설정
nano /etc/php/8.4/mods-available/apcu.ini

다음 추가:

apc.enabled=1
apc.shm_size=32M
apc.ttl=7200
apc.enable_cli=1

Pi 3B+에서는 APCu를 32MB 정도로 시작하는 것을 권합니다.

PHP-FPM 재시작:

systemctl restart php8.4-fpm

확인:

php -m | grep -i apcu
9. Nginx 설정

Nextcloud 공식 Nginx 설정을 기반으로 하는 것이 좋습니다. Nginx에서는 PHP-FPM의 socket 경로가 정확해야 하며 잘못 지정하면 502 Bad Gateway가 발생할 수 있습니다.

기본 설정을 제거:

rm -f /etc/nginx/sites-enabled/default

새 설정:

nano /etc/nginx/sites-available/nextcloud

우선 HTTP만 사용해서 다음처럼 설정합니다.

upstream php-handler {
    server unix:/run/php/php8.4-fpm.sock;
}

server {
    listen 80;
    listen [::]:80;

    server_name cloud.example.com;

    root /var/www/nextcloud;

    index index.php index.html /index.php$request_uri;

    client_max_body_size 10G;

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    location = /.well-known/carddav {
        return 301 /remote.php/dav/;
    }

    location = /.well-known/caldav {
        return 301 /remote.php/dav/;
    }

    location ^~ /.well-known/acme-challenge/ {
        allow all;
    }

    location ^~ /.well-known {
        return 301 /index.php$request_uri;
    }

    location / {
        try_files $uri $uri/ /index.php$request_uri;
    }

    location ~ \.php(?:$|/) {
        rewrite ^/(?!index|remote|public|cron|core/ajax/update|status|ocs/v[12]|updater/.+|ocs-provider/.+|.+/richdocumentscode/proxy) /index.php$request_uri;

        fastcgi_split_path_info ^(.+?\.php)(/.*)$;

        set $path_info $fastcgi_path_info;

        try_files $fastcgi_script_name =404;

        include fastcgi_params;

        fastcgi_param PATH_INFO $path_info;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        fastcgi_param HTTPS on;

        fastcgi_pass php-handler;

        fastcgi_read_timeout 3600;
        fastcgi_send_timeout 3600;
    }

    location ~ \.(?:css|js|mjs|svg|gif|png|html|ttf|woff2?|ico|jpg|jpeg|map|ogg|flac)$ {
        try_files $uri /index.php$request_uri;

        expires 6M;
        access_log off;

        add_header Cache-Control "public, immutable";
    }

    location ~ \.(?:bak|config|conf|db|log|ini|sh|sql|tar|gz)$ {
        deny all;
    }

    location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {
        deny all;
    }
}

활성화:

ln -s /etc/nginx/sites-available/nextcloud \
      /etc/nginx/sites-enabled/nextcloud

문법 검사:

nginx -t

정상이면:

systemctl reload nginx
10. PHP-FPM 연결 확인
ls -l /run/php/php8.4-fpm.sock

정상이라면 대략:

srw-rw---- 1 www-data www-data ... /run/php/php8.4-fpm.sock

확인:

systemctl status php8.4-fpm

그리고:

nginx -t
11. 웹브라우저에서 Nextcloud 설치

DNS가 다음처럼 설정되어 있어야 합니다.

cloud.example.com
        ↓
    Raspberry Pi IP

예를 들어 Pi IP가:

192.168.0.50

이라면 공유기의 DNS/포트포워딩 등을 적절히 설정합니다.

브라우저에서:

http://cloud.example.com

접속합니다.

Nextcloud 설치 화면이 나오면:

관리자 계정

원하는 관리자 ID/비밀번호.

데이터 폴더
/mnt/nextcloud-data이
데이터베이스
MySQL/MariaDB

입력:

Database user:
nextcloud

Database password:
아까 만든 DB 비밀번호

Database name:
nextcloud

Database host:
localhost

설치 버튼을 누릅니다.

12. CLI로 설치하는 방법도 있음

웹 설치 대신 SSH에서 바로 설치할 수도 있습니다.

cd /var/www/nextcloud

그리고:

sudo -u www-data php occ maintenance:install \
  --database=mysql \
  --database-name=nextcloud \
  --database-user=nextcloud \
  --database-pass='DB비밀번호' \
  --admin-user=admin \
  --admin-pass='관리자비밀번호' \
  --data-dir=/mnt/nextcloud-data

Nextcloud 공식 문서에서도 occ maintenance:install을 이용한 headless/CLI 설치를 지원합니다.

설치 후:

sudo -u www-data php occ status

정상이라면 Nextcloud 버전과 설치 상태가 나옵니다.

13. trusted_domains 설정

Pi의 IP로도 접근할 예정이라면:

sudo -u www-data php occ config:system:set trusted_domains 0 \
  --value=cloud.example.com

IP도 추가:

sudo -u www-data php occ config:system:set trusted_domains 1 \
  --value=192.168.0.50

확인:

sudo -u www-data php occ config:system:get trusted_domains
14. Redis 설정

Nextcloud에서는 Redis를 사용하는 것이 좋습니다.

systemctl enable --now redis-server

테스트:

redis-cli ping

결과:

PONG

그 다음:

sudo -u www-data php occ config:system:set redis host \
  --value=/run/redis/redis-server.sock

하지만 Debian에서 Redis socket 설정을 확인해야 합니다.

grep -E '^(port|unixsocket|unixsocketperm)' \
  /etc/redis/redis.conf

만약 socket이 설정되어 있지 않으면 TCP localhost를 사용하는 방법도 있습니다.

sudo -u www-data php occ config:system:set redis host \
  --value=127.0.0.1

sudo -u www-data php occ config:system:set redis port \
  --value=6379
15. Nextcloud 파일 locking 설정
sudo -u www-data php occ config:system:set memcache.local \
  --value='\OC\Memcache\APCu'

Redis를 transactional locking에 사용:

sudo -u www-data php occ config:system:set memcache.locking \
  --value='\OC\Memcache\Redis'

그리고 Redis 설정이 제대로 되어 있어야 합니다.

공식 문서의 PHP 설정에서도 APCu를 권장 캐시 모듈로 안내하고 있습니다.

16. Cron 설정

Nextcloud에서 매우 중요합니다.

www-data의 cron을 엽니다.

crontab -u www-data -e

다음 한 줄 추가:

*/5 * * * * php -f /var/www/nextcloud/cron.php

확인:

crontab -u www-data -l

웹 관리 화면에서도:

관리 설정
 → 기본 설정
 → 백그라운드 작업
 → Cron

으로 설정합니다.

17. HTTPS 적용

외부에서 사용할 거라면 HTTPS를 반드시 사용하는 것을 권장합니다.

먼저 DNS가:

cloud.example.com → 집의 공인 IP

를 가리키게 하고, 공유기에서:

TCP 80  → Raspberry Pi
TCP 443 → Raspberry Pi

를 포워딩합니다.

그 후:

certbot --nginx -d cloud.example.com

질문에 따라 진행하면 됩니다.

테스트:

certbot renew --dry-run
18. 설치 후 Nextcloud 최종 설정

다음 정도를 추가하는 것을 추천합니다.

cd /var/www/nextcloud

기본 URL:

sudo -u www-data php occ config:system:set overwriteprotocol \
  --value=https

그리고:

sudo -u www-data php occ config:system:set default_phone_region \
  --value=KR

타임존은:

sudo -u www-data php occ config:system:set timezone \
  --value=Asia/Seoul
19. Pi 3B+에서 특히 중요한 부분

여기가 중요합니다.

Pi 3B+ + 1GB RAM에서는 일반적인 PC용 Nextcloud 설정을 그대로 적용하면 버벅일 가능성이 높습니다.

추천 구조는:

                    Internet
                       │
                       │ HTTPS
                       ▼
                ┌──────────────┐
                │    Nginx     │
                └──────┬───────┘
                       │
                       ▼
                ┌──────────────┐
                │ PHP 8.4 FPM  │
                │ max_children │
                │      = 3     │
                └──────┬───────┘
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
       ┌──────────┐        ┌──────────┐
       │ MariaDB  │        │  Redis   │
       └──────────┘        └──────────┘
             │
             ▼
       /mnt/nextcloud-data
             │
             ▼
          USB SSD

특히 데이터 저장 위치를 USB SSD로 하는 것이 중요합니다.

20. Pi 3B+에서 추가로 권장하는 것

스왑도 조금 늘려주는 것이 좋습니다.

현재 확인:

free -h
swapon --show

Raspberry Pi OS 설정에 따라 swap이 이미 있을 수 있으므로 무조건 새 swap을 만들지는 마세요.

예를 들어 기존 swap이 너무 작다면 dphys-swapfile 또는 zram 구성을 확인한 뒤 조정합니다.

free -h

에서:

Mem:   ~900M
Swap:  0B

처럼 나오면 Nextcloud 업데이트나 PHP 작업 중 OOM이 발생할 가능성이 있습니다.

21. 설치 후 점검 명령

한 번에 다음을 실행해 보세요.

php -v

nginx -v

mariadb --version

systemctl --no-pager status nginx

systemctl --no-pager status php8.4-fpm

systemctl --no-pager status mariadb

systemctl --no-pager status redis-server

sudo -u www-data php /var/www/nextcloud/occ status

그리고:

sudo -u www-data php /var/www/nextcloud/occ check

로그:

tail -f /var/www/nextcloud/data/nextcloud.log

Nginx:

tail -f /var/log/nginx/error.log

PHP:

journalctl -u php8.4-fpm -f
한 가지 더 중요한 점

Pi 3B+에서 Nextcloud를 돌릴 목적이라면 저는 PHP 8.4 + Nginx + MariaDB + Redis + USB SSD 구성으로 잡는 것을 추천합니다.

현재 Nextcloud 문서상 Debian 13 + PHP 8.4는 정식 지원 범위이고, Nginx+PHP-FPM도 지원됩니다.

다만 Pi 3B+의 1GB RAM 때문에 다음처럼 최소화하는 게 좋습니다.

OS          Raspberry Pi OS Lite 64-bit / Debian 13
Web         Nginx
PHP         PHP 8.4 FPM
DB          MariaDB
Cache       Redis + APCu
Nextcloud   최신 안정판
Storage     USB SSD
PHP workers 3개부터 시작
Cron        system cron
HTTPS       Let's Encrypt
