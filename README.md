# ✅ Gerenciador de Tarefas API

API REST desenvolvida com Java e Spring Boot para gerenciamento de tarefas.

## 🚀 Tecnologias utilizadas
- Java 21
- Spring Boot 3.5
- Spring Data JPA
- PostgreSQL 15
- Docker
- Lombok
- Maven

## ⚙️ Funcionalidades
- ✅ Criar tarefa
- ✅ Listar todas as tarefas
- ✅ Buscar tarefa por ID
- ✅ Atualizar tarefa
- ✅ Deletar tarefa

## 🐳 Como rodar o banco de dados
```bash
docker run --name postgres-cadastro -e POSTGRES_PASSWORD=123456 -e POSTGRES_DB=cadastro_db -p 5433:5432 -d postgres:15
```

## ▶️ Como rodar o projeto
```bash
./mvnw spring-boot:run
```

## 📡 Endpoints da API
| Método | URL | Descrição |
|--------|-----|-----------|
| GET | /api/tarefas | Lista todas as tarefas |
| GET | /api/tarefas/{id} | Busca tarefa por ID |
| POST | /api/tarefas | Cria nova tarefa |
| PUT | /api/tarefas/{id} | Atualiza tarefa |
| DELETE | /api/tarefas/{id} | Deleta tarefa |