# User Admin - Gestão de Usuários

Projeto full-stack para gestão de usuários com testes automatizados de integração e interface.

## 📋 Estrutura do Projeto

```
.
├── user-admin/          # Frontend em React
├── user-api/            # Backend em Express.js
└── workflows/           # Workflows de CI/CD
```

---

## 🧪 Testes Implementados

### Backend - user-api

#### 1. **User Repository Tests** (`user-repository.spec.js`)

Testes unitários da camada de persistência com MongoDB.

| Teste | Descrição |
|-------|-----------|
| `findOneById` | Busca usuário por ID no banco de dados |
| `findOneById (exceção)` | Lança exceção quando usuário não existe |
| `findOneByEmail` | Busca usuário por e-mail |
| `findOneByEmail (exceção)` | Lança exceção quando e-mail não existe |
| `insert` | Insere novo usuário no banco de dados |
| `update` | Atualiza dados de um usuário existente |
| `delete` | Remove um usuário do banco de dados |

**Tecnologias:** Jest, MongoDB, BSON

#### 2. **API Tests** (`app.spec.js`)

Testes de integração dos endpoints HTTP usando Supertest.

##### GET /users
- ✅ Retorna lista vazia quando não há usuários
- ✅ Retorna lista com múltiplos usuários

##### POST /users
- ✅ Inclui novo usuário no banco de dados (status 201)
- ⏳ Valida duplicação de e-mails (teste pendente)

##### GET /users/:id
- ✅ Retorna dados de um usuário existente
- ✅ Retorna status 404 para usuário não existente

**Tecnologias:** Jest, Supertest, Express.js

---

### Frontend - user-admin

#### Tests com Cypress (`users.spec.js`)

Testes E2E (end-to-end) da interface de gestão de usuários.

##### 📝 Listagem de Usuários
- ✅ **Contendo 1 usuário**: Cria um usuário via API e valida na tabela
- ✅ **Sem usuários**: Exibe mensagens padrão quando lista vazia
  - "No User yet"
  - "Do you want to add one?"
  - Botão "Create" disponível

##### ➕ Criação de Usuário
- ✅ Abre formulário de cadastro
- ✅ Preenche campos (nome e e-mail)
- ✅ Submete formulário
- ✅ Confirma salvamento na listagem

##### ✏️ Edição de Usuário
- ✅ Carrega dados do usuário no formulário
- ✅ Altera nome e e-mail
- ✅ Salva alterações
- ✅ Valida atualização ao recarregar

##### 🗑️ Remoção de Usuário
- ✅ Remove usuário a partir da listagem
- ✅ Retorna para estado vazio após exclusão

**Tecnologias:** Cypress, React, Material-UI

---

## 🚀 Como Executar os Testes

### Pré-requisitos

- Node.js 14+
- Docker (para MongoDB)
- npm ou yarn

### Instalação

```bash
# Backend
cd user-api
npm install

# Frontend
cd ../user-admin
npm install
```

### Iniciar Serviços

```bash
# Terminal 1: Banco de dados (MongoDB)
docker-compose up  # Na pasta user-api

# Terminal 2: API
cd user-api
npm start          # Roda em http://localhost:4000

# Terminal 3: Frontend
cd user-admin
npm start          # Roda em http://localhost:3000
```

### Executar Testes

#### Backend - Testes unitários e integração
```bash
cd user-api
npm test           # Executa testes com Jest
```

#### Frontend - Testes E2E
```bash
cd user-admin
npm run cypress:open    # Abre interface interativa do Cypress
# ou
npm run cypress:run     # Executa testes em modo headless
```

---

## 📊 Cobertura de Testes

| Componente | Tipo | Framework | Status |
|-----------|------|-----------|--------|
| User Repository | Unitário | Jest | ✅ Completo |
| API Endpoints | Integração | Jest + Supertest | ✅ Parcial |
| Interface | E2E | Cypress | ✅ Funcional |

---

## 🔧 Tecnologias Utilizadas

### Backend
- **Express.js** - Framework HTTP
- **MongoDB** - Banco de dados NoSQL
- **Jest** - Framework de testes
- **Supertest** - Testes de API HTTP
- **ESLint** - Linter

### Frontend
- **React** - Biblioteca UI
- **React Admin** - Admin dashboard
- **Cypress** - Testes E2E
- **Material-UI** - Componentes UI

---

## 📝 Notas Importantes

1. **Limpeza de Banco**: Antes de cada teste Cypress, o banco é limpo via `npm run clear:db`
2. **Fixtures**: Cypress utiliza dados mockados em `cypress/fixtures/`
3. **Intercept**: Testes usam `cy.intercept()` para aguardar requisições HTTP
4. **Status Codes**: 
   - `200` - Requisição bem-sucedida
   - `201` - Recurso criado
   - `404` - Recurso não encontrado

---

## 🐛 Troubleshooting

### MongoDB não conecta
```bash
docker-compose up -d  # Certifique-se que está rodando
```

### Testes Cypress falham com timeout
```bash
# Aumente o timeout em cypress.json
"defaultCommandTimeout": 10000
```

### Porta 4000 em uso
```bash
lsof -i :4000  # Find process
kill -9 <PID>   # Kill process
```

---

## 📄 Licença

ISC

---

**Desenvolvido com ❤️ para testes de qualidade**
