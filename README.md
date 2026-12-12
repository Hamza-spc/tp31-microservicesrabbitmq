# TP 31 - Microservices Spring Boot avec RabbitMQ

## Projets

- `spring-rabbitmq-producer` : Producer REST, port 8123
- `spring-rabbitmq-consumer` : Consumer JSON, port 8223
- `microservices-messaging-producer` : Producer REST vers MySQL, port 8081
- `microservices-messaging-consumer` : Consumer RabbitMQ vers MySQL, port 8080

## Demarrage

```bash
docker compose up -d
```

## Mini-projet 1

Dans deux terminaux :

```bash
cd spring-rabbitmq-producer && mvn spring-boot:run
cd spring-rabbitmq-consumer && mvn spring-boot:run
```

Test :

```bash
curl -X POST http://localhost:8123/publish \
  -H "Content-Type: application/json" \
  -d '{"message":"je suis oussama de 2ite"}'
```

## Mini-projet 2

Dans deux terminaux :

```bash
cd microservices-messaging-producer && mvn spring-boot:run
cd microservices-messaging-consumer && mvn spring-boot:run
```

Test :

```bash
curl -X POST http://localhost:8081/api/produce \
  -H "Content-Type: application/json" \
  -d '{"userId":"1","userName":"oussama"}'
```

Vérifier la persistance :

```bash
docker compose exec mysql mysql -uroot -proot testdb -e "SELECT * FROM user;"
```

Interfaces : RabbitMQ `http://localhost:15672` (`guest` / `guest`).
