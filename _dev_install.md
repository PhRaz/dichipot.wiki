# Installation en dev

```
git clone https://github.com/PhRaz/dichipot.git
update .env.local file with credentials
update .env.local file with APP_ENV=dev
docker-compose build
docker-compose up -d
docker exec -it dichipot_php bash
cd dichipot
composer install
composer require encore (tester sans cette ligne)
yarn install
yarn encore dev
php bin/console cache:clear
php bin/console doctrine:schema:update --force
```
## restore the db

```
aws configure ... 
cd /home/ec2-user/dichipot
aws s3 cp s3://dichipot/xxx.sql.gz .
gunzip xxx.sql.gz
sudo mv xxx.sql .docker/data/db/
docker exec -it dichipot_mysql bash
mysql -uroot -proot sf4 </var/lib/mysql/xxx.sql
````
