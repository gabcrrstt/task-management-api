<p align="center"><img src="assets/cover.png" alt="Task management API" width="100%"/></p>

<h1 align="center">✅ Task Management API</h1>

<p align="center">API REST em NestJS para criar, consultar, atualizar e remover tarefas.</p>

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Estudo%20·%20curso%20de%20NestJS-2e8b57?style=flat-square" alt="Estudo · curso de NestJS"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

A REST API built with NestJS and TypeScript for managing tasks. It exposes a CRUD under the `/task` route (create, find by id, list with filters by title and status, update and delete). Tasks are kept in memory inside the service, so there is no database and data is lost when the server restarts.

</details>

## 📌 Sobre

API de gerenciamento de tarefas feita com NestJS. O módulo `task` expõe um CRUD completo em `/task`. As tarefas ficam guardadas em memória (um array no `TaskService`), sem banco de dados.

## ✨ O que tem aqui

Endpoints do `TaskController` (rota base `/task`):

| Método | Rota | O que faz |
|---|---|---|
| `POST` | `/task` | Cria uma tarefa |
| `GET` | `/task/:id` | Busca uma tarefa pelo `id` (404 se não existir) |
| `GET` | `/task?title=&status=` | Lista tarefas, com filtro opcional por título e status |
| `PUT` | `/task` | Atualiza a tarefa com o `id` enviado no corpo (400 se não existir) |
| `DELETE` | `/task/:id` | Remove a tarefa (404 se não existir) |

Formato da tarefa (`TaskDto`):

```json
{
  "id": "1",
  "title": "Estudar NestJS",
  "description": "Ler a documentação",
  "status": "TO_DO",
  "expirationDate": "2025-12-31T00:00:00.000Z"
}
```

## 🛠 Tecnologias

- NestJS 10 (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`)
- TypeScript
- Jest e Supertest (testes)
- ESLint e Prettier

## ▶ Como rodar

```bash
npm install
npm run start        # ou: npm run start:dev (modo watch)
```

O servidor sobe em `http://localhost:3000` (ou na porta definida em `PORT`).

Testes e lint, conforme os scripts do `package.json`:

```bash
npm run test
npm run test:e2e
npm run lint
```

## 📂 Estrutura

```text
src/
├── main.ts              # inicialização da aplicação
├── app.module.ts        # módulo raiz
└── task/
    ├── task.controller.ts   # rotas
    ├── task.service.ts      # regras e armazenamento em memória
    ├── task.dto.ts          # TaskDto e parâmetros de busca
    └── task.module.ts
test/                    # teste e2e
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
