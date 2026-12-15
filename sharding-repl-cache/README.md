# Шаги для инициализации шардирования

## Поднимаем контейнеры
Запускаем из каталога mongo-sharding-repl
```
docker compose up -d --build
```

## Автоматическая инициализация при помощи скрипта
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
docker compose exec -it shard1_1 mongosh --port 27018
```
```
rs.initiate({
  _id: "shard1",
  members: [
    { _id: 0, host: "shard1_1:27018" },
    { _id: 1, host: "shard1_2:27018" },
    { _id: 2, host: "shard1_3:27018" }
  ]
})
```
```
exit()
```
```
docker compose exec -it shard2_1 mongosh --port 27019
```
```
rs.initiate({
  _id: "shard2",
  members: [
    { _id: 0, host: "shard2_1:27019" },
    { _id: 1, host: "shard2_2:27019" },
    { _id: 2, host: "shard2_3:27019" }
  ]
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
sh.addShard("shard1/shard1_1:27018,shard1_2:27018,shard1_3:27018")
sh.addShard("shard2/shard2_1:27019,shard2_2:27019,shard2_3:27019")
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

## Допущения

в docker compose у pymongo_api в MONGODB_URL указан один роутер, так как образ kazhem/pymongo_api:1.0.0, обязательный из условия задачи выдает ошибку 500, если клиент подключен к нескольким mongos. 
В коммите 8d68949ab6bf9f88cedb067e771a4a7869e88b03 без использования обязательного образа приложение подключено к обоим роутерам со схемы