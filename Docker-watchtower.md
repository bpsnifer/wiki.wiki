Необходимо выполнить авторизацию:
```
docker login http://${SERVER_HOST}:${PORT}
```

```
  watchtower:
    image: v2tec/watchtower
    volumes:
      - /root/.docker/config.json:/config.json
      - /var/run/docker.sock:/var/run/docker.sock
    command: --interval 30
```

`/root/.docker/config.json` - путь до вашего файла авторизаций, если вы запускали не от root то путь будет другой.