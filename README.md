# Servidor Docker

### Dependências:
- Docker Engine
- Docker Compose
- WSL

```
https://www.docker.com/products/docker-desktop/
```

### Verificações:
```
docker --version
```
```
docker-compose --version
```

### Iniciar projeto Django com Docker Compose:
```
docker-compose run app1 django-admin startproject setup .
```
ou
```
docker-compose run --workdir /app app1 django-admin startproject setup .
```

### Iniciar app do Django com Docker Compose:
```
docker-compose run app1 python manage.py startapp meu_app
```

### Migrações do Django com Docker Compose:
```
docker-compose run app1 python manage.py makemigrations
```
```
docker-compose run app1 python manage.py migrate
```

### Como rodar:
- No terminal, dentro da pasta principal, execute:
```
docker-compose up --build
```

### Interromper:
```
docker-compose down
```
