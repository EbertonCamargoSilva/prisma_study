# NestJS API com Prisma e MySQL

API REST completa com CRUD de usuários, utilizando NestJS, Prisma ORM, MySQL e documentação Swagger.

## 🚀 Tecnologias

- **NestJS** - Framework Node.js
- **Prisma** - ORM para banco de dados
- **MySQL** - Banco de dados
- **Swagger** - Documentação da API
- **Docker** - Containerização do MySQL
- **TypeScript** - Linguagem de programação

## 📋 Pré-requisitos

- Node.js (v18 ou superior)
- Docker e Docker Compose
- npm ou yarn

## 🔧 Instalação e Configuração

### 1. Instalar dependências

```bash
npm install
```

### 2. Subir o banco de dados MySQL com Docker

```bash
docker-compose up -d
```

### 3. Gerar o Prisma Client

```bash
npm run prisma:generate
```

### 4. Executar as migrations

```bash
npm run prisma:migrate
```

### 5. Iniciar a aplicação

```bash
# Modo desenvolvimento
npm run start:dev

# Modo produção
npm run build
npm run start:prod
```

## 📚 Documentação da API

Após iniciar a aplicação, acesse a documentação Swagger em:

```
http://localhost:3000/api
```

## 🛠️ Endpoints Disponíveis

### Users

- `POST /users` - Criar novo usuário
- `GET /users` - Listar todos os usuários
- `GET /users/:id` - Buscar usuário por ID
- `PATCH /users/:id` - Atualizar usuário
- `DELETE /users/:id` - Deletar usuário

## 📦 Estrutura do Projeto

```
├── prisma/
│   └── schema.prisma          # Schema do banco de dados
├── src/
│   ├── users/
│   │   ├── create-user.dto.ts
│   │   ├── update-user.dto.ts
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│   ├── app.module.ts
│   ├── main.ts
│   └── prisma.service.ts
├── docker-compose.yml
├── .env
├── package.json
└── README.md
```

## 🗄️ Modelo de Dados

### User

```typescript
{
  id: number;
  name: string;
  email: string;
  createdAt: Date;
  updatedAt: Date;
}
```

## 🔍 Scripts Úteis

```bash
# Prisma Studio (interface visual do banco)
npm run prisma:studio

# Gerar Prisma Client
npm run prisma:generate

# Criar nova migration
npm run prisma:migrate
```

## 🐳 Docker

Para parar o container do MySQL:

```bash
docker-compose down
```

Para remover os volumes (apaga os dados):

```bash
docker-compose down -v
```

## 📝 Variáveis de Ambiente

Arquivo `.env`:

```
DATABASE_URL="mysql://root:password@localhost:3306/nestjs_db"
PORT=3000
```

## 🧪 Testando a API

### Criar usuário

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"João Silva","email":"joao@email.com"}'
```

### Listar usuários

```bash
curl http://localhost:3000/users
```

## 📄 Licença

Este projeto está sob a licença MIT.
