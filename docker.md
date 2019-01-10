docker pull richarvey/nginx-php-fpm

docker run -d richarvey/nginx-php-fpm


docker ps ==> 078121731da4

docker inspect 078121731da4



 docker exec -it 078121731da4 bash



/var/www/html
d

docker run -d -v /home/bahmed/toto/:/var/www/html/ richarvey/nginx-php-fpm 

//pour configurer le mysql:

docker run --name my-container-name -p 6603:3306  -e MYSQL_ROOT_PASSWORD=secret  -e MYSQL_ROOT_HOST=% -d mysql/mysql-server

host: your docker host ip
port: 6603
user: root
pwd: secret

demarrer les container: mysql

    docker run --name test1-mysql -e MYSQL_ROOT_PASSWORD=password -d mysql/mysql-server 

Pour demarrer phpmyadmin: https://gerardnico.com/db/mysql/docker

  docker run --name myadmin -d --link test1-mysql:db -p 8080:80 phpmyadmin/phpmyadmin

https://confluence.atlassian.com/jirakb/configuring-database-connection-results-in-error-host-xxxxxxx-is-not-allowed-to-connect-to-this-mysql-server-358908249.html
