# Шаги для инициализации шардирования

## Поднимаем контейнеры
Запускаем из каталога mongo-sharding
```
docker compose up -d --build
```

## Автоматическия инициализация при помощи скрипта

```
bash ./init-sharding.sh
```

## Ручная инициализация

### Инициализация конфигурационного сервера

```
docker compose exec -it configSrv mongosh --port 27017
```
```
rs.initiate({
  _id: "config_server",
  configsvr: true,
  members: [{ _id: 0, host: "configSrv:27017" }]
})
```
```
exit()
```
### Инициализация шардов
```
docker compose exec -it shard_1 mongosh --port 27018
```
```
rs.initiate({
  _id: "shard1",
  members: [{ _id: 0, host: "shard_1:27018" }]
})
```
```
exit()
```
```
docker compose exec -it shard_2 mongosh --port 27019
```
```
rs.initiate({
  _id: "shard2",
  members: [{ _id: 0, host: "shard_2:27019" }]
})
```

```
exit()
```
### Создаем коллекцию через роутер

```
docker compose exec -it mongos_router_1 mongosh --port 27020
```
```
sh.addShard("shard1/shard_1:27018")
sh.addShard("shard2/shard_2:27019")
sh.shardCollection("somedb.helloDoc", { name: "hashed" })

sh.status()
```
В ```sh.status()``` должны появиться оба шарда и somedb.helloDoc

```
use somedb

for(var i = 0; i < 1000; i++) db.helloDoc.insert({age:i, name:"ly"+i})

db.helloDoc.countDocuments() 
```
```
exit();
```