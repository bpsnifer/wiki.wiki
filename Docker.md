## Установка docker

`wget -qO- https://get.docker.com/ | sh`

Разрешаем выполнять docker от текущего пользователя  
`sudo usermod -aG docker $(whoami)`

## Установка docker-compose
Устанавливаем pip  
`sudo apt-get -y install python-pip`  
Устанавливаем docker-compose через pip  
`sudo pip install docker-compose`
