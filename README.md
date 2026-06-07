# 📋 API de Usuários com Express + Prisma

Uma API REST construída com **Node.js**, **Express** e **Prisma ORM** para gerenciamento de usuários com persistência em banco de dados.

---

## 🚀 Tecnologias

- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/)
- [Prisma ORM](https://www.prisma.io/)
- [TypeScript](https://www.typescriptlang.org/)

---

## 📦 Instalação

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

2. Instale as dependências:

```bash
npm install
```

3. Configure o banco de dados no arquivo `.env`:

```env
DATABASE_URL="sua-url-do-banco-aqui"
```

4. Rode as migrations do Prisma:

```bash
npx prisma migrate dev
```

5. Inicie o servidor:

```bash
npx ts-node index.ts
```

O servidor estará rodando em `http://localhost:3000`.

---

## 🛣️ Rotas

### Criar usuário

**Body (JSON):**

```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "age": 25
}
```

**Resposta:** `201 Created`

```json
{
  "message": "Usuário criado com Sucesso"
}
```

---

### Listar todos os usuários

**Resposta:** `200 OK` com a lista de todos os usuários cadastrados.

---

### Atualizar usuário

**Parâmetro:** `id` do usuário a ser atualizado.

**Body (JSON):**

```json
{
  "name": "João Atualizado",
  "email": "joao.novo@email.com",
  "age": 26
}
```

**Resposta:** `201 Created` com os dados atualizados.

---

### Deletar usuário
**Parâmetro:** `id` do usuário a ser deletado.

**Resposta:** `200 OK`

```json
"Usuário deletado com Sucesso"
```

---

## 📁 Estrutura do Projeto

├── index.ts          # Arquivo principal da aplicação
├── lib/
│   └── prisma.ts     # Instância do Prisma Client
├── prisma/
│   └── schema.prisma # Schema do banco de dados
└── .env              # Variáveis de ambiente

---

## 📄 Licença

Este projeto está sob a licença MIT.
