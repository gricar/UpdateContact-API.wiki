## Inicializar os serviços dependentes

### Rede compartilhada

```
docker network create contactmanager-network
```

### Mensageria

```
docker run -d --name contacts-rabbitmq --network contactmanager-network -p 5672:5672 -p 15672:15672 rabbitmq:management-alpine
```

### Banco de dados

```
docker run --name contacts-mssql --network contactmanager-network -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P@ssw0rd1" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

### Micro serviço

```
docker run --name update-contact-api --network contactmanager-network -p 8080:8080 -e "ConnectionStrings__RabbitMq=amqp://contacts-rabbitmq:5672" gricardo10/update-contact-api:1.0.1
```