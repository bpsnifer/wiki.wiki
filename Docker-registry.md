# Установка docker registry

### Устанавливаем зависимости  
```
sudo apt-get -y install apache2-utils
```  

### Создаем директории
```
mkdir ~/docker-registry && cd $_  
mkdir data 
mkdir nginx
``` 

### Настраиваем docker-compose

Редактируем docker-compose.yml  

```
nano docker-compose.yml
```  

Вставляем содержимое:  
```
registry:
  image: registry:2
  environment:
    REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
  volumes:
    - ./data:/data

nginx:
  image: "nginx:1.9"
  ports:
    - 443:443
  links:
    - registry:registry
  volumes:
    - ${CERT_DIRECTORY}:/etc/nginx/cert:ro
    - ./nginx/:/etc/nginx/conf.d:ro
```
В `${CERT_DIRECTORY}` необходимо указать полный путь локального хранилища сертификатов  

### Настраиваем nginx (для доступа через SSL и Авторизации)
```
nano ~/docker-registry/nginx/registry.conf
```

Вставляем содержимое:  
```
upstream docker-registry {
  server registry:5000;
}

server {
  listen 443 ssl;
  server_name ${SERVER_HOST};

  # SSL
  # ssl on;
  # ssl_certificate /etc/nginx/conf.d/domain.crt;
  # ssl_certificate_key /etc/nginx/conf.d/domain.key;

  ssl_stapling on;
  ssl_stapling_verify on;

  ssl_certificate /etc/nginx/cert/fullchain.pem;
  ssl_certificate_key /etc/nginx/cert/privkey.pem;
  ssl_trusted_certificate /etc/nginx/cert/chain.pem;

  # disable any limits to avoid HTTP 413 for large image uploads
  client_max_body_size 0;

  # required to avoid HTTP 411: see Issue #1486 (https://github.com/docker/docker/issues/1486)
  chunked_transfer_encoding on;

  location /v2/ {
    # Do not allow connections from docker 1.5 and earlier
    # docker pre-1.6.0 did not properly set the user agent on ping, catch "Go *" user agents
    if ($http_user_agent ~ "^(docker\/1\.(3|4|5(?!\.[0-9]-dev))|Go ).*$" ) {
      return 404;
    }

    # To add basic authentication to v2 use auth_basic setting plus add_header
    auth_basic "registry.localhost";
    auth_basic_user_file /etc/nginx/conf.d/registry.password;
    add_header 'Docker-Distribution-Api-Version' 'registry/2.0' always;

    proxy_pass                          http://docker-registry;
    proxy_set_header  Host              $http_host;   # required for docker client's sake
    proxy_set_header  X-Real-IP         $remote_addr; # pass on real client's IP
    proxy_set_header  X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header  X-Forwarded-Proto $scheme;
    proxy_read_timeout                  900;
  }
}
```
В `${SERVER_HOST}` необходимо указать hostname сервера  

Обратите внимание, сервер настраивается для работы через сертификаты выданные let\`s encrypt и по умолчанию обязательно должны существовать следующие файлы `fullchain.pem`, `privkey.pem`, `chain.pem` в директории с сертификатами. Если вы используете самоподписные сертификаты, то следующие строки необходимо закоментировать:
```
  ssl_stapling on;
  ssl_stapling_verify on;

  ssl_certificate /etc/nginx/cert/fullchain.pem;
  ssl_certificate_key /etc/nginx/cert/privkey.pem;
  ssl_trusted_certificate /etc/nginx/cert/chain.pem;
```
и раскоментировать:
```
  # ssl on;
  # ssl_certificate /etc/nginx/conf.d/domain.crt;
  # ssl_certificate_key /etc/nginx/conf.d/domain.key;
```

### Добавление пользователя
```
cd ~/docker-registry/nginx
htpasswd -c registry.password ${USERNAME}
```
${USERNAME} - Логин

Для дальнейшего добавление пользователей, необходимо исключить ключ -c т.е:
```
htpasswd registry.password ${USERNAME}
```

Запускаем
```
cd ~/docker-registry/
docker-compose up -d
```

### Авторизация
```
docker login https://${SERVER_HOST}
docker login https://${SERVER_HOST}:${PORT}
```
**Авторизацию необходимо выполнить как без указания порта, так и с ней.**  
${SERVER_HOST} - хост сервера  
${PORT} - порт **(порт необходимо указывать обязательно, иначе не будет работать авторизация в docker-compose)**

### Загрузка образа
Ставим тэг на образ
```
sudo docker tag ${IMAGE_NAME} ${SERVER_HOST}/${REPOSITORY_NAME}:latest
```
${IMAGE_NAME} - имя образа, посмотреть образы можно через команду `docker images`  
${SERVER_HOST} - хост сервера    
${REPOSITORY_NAME} - название репозитория (сервиса)   

Загружаем образ в репозиторий
```
docker push ${SERVER_HOST}/${REPOSITORY_NAME}:latest
```

### Получение образа
В docker-compose имя образа необходимо обязательно указывать с портом
```
srv:
  image: ${SERVER_HOST}:${PORT}/${REPOSITORY_NAME}:latest
```
По умолчанию порт 443  

```
docker pull ${SERVER_HOST}/${REPOSITORY_NAME}:latest
```

