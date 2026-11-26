# Task API

API REST desenvolvida com Spring Boot para gerenciamento de tarefas (To-Do List).

## Tecnologias Utilizadas

* **Java** (25)
* **Spring Boot** (4.x)
* **Spring Web**
* **Maven / Gradle**
* **Banco de Dados:** *(ex: H2, PostgreSQL, MySQL)*

## Como Executar o Projeto

### Pré-requisitos
* JDK instalado
* Maven (ou utilize o wrapper `./mvnw` incluso no projeto)

### Passo a passo

1. Clone o repositório:
```bash
git clone https://github.com
cd task
```

2. Execute a aplicação:
```bash
./mvnw spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8081`

## Endpoints Principais

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/tasks` | Lista todas as tarefas |
| `GET` | `/tasks/{id}` | Busca uma tarefa por ID |
| `POST` | `/tasks` | Cria uma nova tarefa |
| `PUT` | `/tasks/{id}` | Atualiza uma tarefa existente |
| `DELETE` | `/tasks/{id}` | Remove uma tarefa |

### Exemplo de Requisição (`POST /tasks`)

```json
{
  "title": "Estudar Spring Boot",
  "description": "Configurar padrões de log no application.yml",
  "completed": false
}
```

## Configuração

As principais configurações da aplicação encontram-se em `src/main/resources/application.yml`:

* **Porta padrão:** `8081`
* **Logs:** Configurados em nível `DEBUG` para o pacote `io.github.danilotomassoni.task` e requisições web.

## Autor

**Danilo Tomassoni**  
GitHub: [@danilotomassoni](https://github.com)
