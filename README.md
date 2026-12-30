# API Pedidos
[🇺🇸 Read in English](#api-pedidos-1)

Projeto de estudo de **CI/CD com GitHub Actions**: build, testes e deploy de uma aplicação Spring Boot no AWS Elastic Beanstalk. Feito durante o curso Java Avançado - Formação Arquiteto DevOps, da COTI Informática.

> O foco é a pipeline. A aplicação ainda não tem endpoints, entidades nem regras de pedidos. As funcionalidades listadas na descrição do Swagger não foram implementadas.

## Tecnologias
Java 21, Spring Boot 4.2.0, Spring Data JPA, PostgreSQL 17, H2 (testes), Actuator, springdoc-openapi, Docker Compose, GitHub Actions, AWS Elastic Beanstalk

## Pipeline
Definida em [`.github/workflows/pipeline-main.yml`](.github/workflows/pipeline-main.yml). Roda a cada push na `main`, e cada etapa só começa se a anterior passar.

| Etapa | O que faz |
|---|---|
| `BUILD` | Compila e empacota com `mvn -B package -DskipTests` e publica o `.jar` como artefato |
| `TESTS` | Roda `mvn -B verify`. Hoje há um teste, que verifica se a aplicação sobe com o H2 |
| `DEPLOY` | Baixa o artefato do `BUILD` e envia para o Elastic Beanstalk com a action `einaregilsson/beanstalk-deploy` |

### Secrets
Cadastre em **Settings → Secrets and variables → Actions**:

| Nome | Uso |
|---|---|
| `AWS_ACCESS_KEY_ID` | Credencial AWS usada no deploy |
| `AWS_SECRET_ACCESS_KEY` | Credencial AWS usada no deploy |

### Ambiente na AWS
A pipeline não cria a infraestrutura. A aplicação `api-pedidos` e o ambiente `Api-pedidos-env` precisam existir na região `us-east-2`. A porta e a conexão com o banco usadas no ambiente também não são configuradas por este repositório.

## Endpoints
| Rota | Descrição |
|---|---|
| `GET /actuator/health` | Estado da aplicação e do banco |
| `GET /swagger-ui/index.html` | Swagger, ainda sem operações |

## Pré-requisitos
- Java 21
- Docker, para rodar com PostgreSQL

## Como executar
No Linux e no macOS, execute antes `chmod +x mvnw`.

```bash
git clone https://github.com/samuelmsilva2v/api-pedidos.git
cd api-pedidos
```

**Com PostgreSQL**
```bash
docker compose up -d
./mvnw spring-boot:run
```
O Compose sobe o PostgreSQL em `localhost:5433` e o pgAdmin em `http://localhost:5051`. As credenciais locais estão no `docker-compose.yml`.

**Sem Docker, com H2 em memória**
```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=test
```

A aplicação sobe em `http://localhost:8081`.

## Testes
```bash
./mvnw verify
```
Usa o perfil `test`, com H2. Não precisa de Docker.

---

# API Pedidos
[🇧🇷 Leia em Português](#api-pedidos)

A study project on **CI/CD with GitHub Actions**: build, tests and deployment of a Spring Boot application to AWS Elastic Beanstalk. Built during the "Java Avançado - Formação Arquiteto DevOps" course by COTI Informática.

> The focus is the pipeline. The application has no order endpoints, entities or business rules yet. The features listed in the Swagger description have not been implemented.

## Technologies
Java 21, Spring Boot 4.2.0, Spring Data JPA, PostgreSQL 17, H2 (tests), Actuator, springdoc-openapi, Docker Compose, GitHub Actions, AWS Elastic Beanstalk

## Pipeline
Defined in [`.github/workflows/pipeline-main.yml`](.github/workflows/pipeline-main.yml). It runs on every push to `main`, and each stage only starts if the previous one succeeds.

| Stage | What it does |
|---|---|
| `BUILD` | Compiles and packages with `mvn -B package -DskipTests` and publishes the `.jar` as an artifact |
| `TESTS` | Runs `mvn -B verify`. There is currently one test, which checks that the application starts with H2 |
| `DEPLOY` | Downloads the `BUILD` artifact and sends it to Elastic Beanstalk with the `einaregilsson/beanstalk-deploy` action |

### Secrets
Add them under **Settings → Secrets and variables → Actions**:

| Name | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS credential used for the deployment |
| `AWS_SECRET_ACCESS_KEY` | AWS credential used for the deployment |

### AWS environment
The pipeline does not create the infrastructure. The `api-pedidos` application and the `Api-pedidos-env` environment must already exist in the `us-east-2` region. The port and database connection used in that environment are not configured by this repository either.

## Endpoints
| Route | Description |
|---|---|
| `GET /actuator/health` | Application and database status |
| `GET /swagger-ui/index.html` | Swagger, with no operations yet |

## Prerequisites
- Java 21
- Docker, to run with PostgreSQL

## How to run
On Linux and macOS, run `chmod +x mvnw` first.

```bash
git clone https://github.com/samuelmsilva2v/api-pedidos.git
cd api-pedidos
```

**With PostgreSQL**
```bash
docker compose up -d
./mvnw spring-boot:run
```
Compose starts PostgreSQL at `localhost:5433` and pgAdmin at `http://localhost:5051`. The local credentials are in `docker-compose.yml`.

**Without Docker, using in-memory H2**
```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=test
```

The application runs at `http://localhost:8081`.

## Tests
```bash
./mvnw verify
```
Uses the `test` profile, with H2. Docker is not required.
