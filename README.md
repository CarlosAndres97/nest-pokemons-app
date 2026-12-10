<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>
# Ejecutar en desarrollo

1. Clonar el repositorio
2. Ejecutar

```bash
yarn install
```
3. Tener nest-cli instalado de manera global
```bash
yarn global add @nestjs/cli
```
4. Levantar la base de datos
```bash
docker-compose up -d
```
## Stack usado
- NestJS
- MongoDB

5. Clonar el archivo ```.env.template``` y renombrar a ```.env```

6. LLenar las variables definidas en ```.env```

7. Ejecutar Seed

```
localhost:3000/api/v2/seed
```

8. Ejecutar en desarrollo ```yarn start:dev```


# Production build
1. Crear el archivo ```.env.prod```
2. Llenar las variables de entorno de prod
3. Crear la imagen 
```
docker-compose -f docker-compose.prod.yaml --env-file .env.prod up --build
```
