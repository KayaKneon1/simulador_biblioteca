# Simulador de Biblioteca

Sistema web de biblioteca desenvolvido como projeto de estudos no IFPB, com cadastro e login de usuários, autenticação com JWT em cookie e senhas protegidas com hash bcrypt.

## Tecnologias

- Node.js e Express
- Prisma ORM com SQLite
- JWT (`jsonwebtoken`) e `cookie-parser`
- bcrypt para hash de senhas
- EJS para as telas

## Como rodar

```bash
cd biblioteca_project
npm install
cp .env.example .env   # ajuste os valores no seu .env local
npx prisma generate
npm run start:dev
```

> O arquivo `.env` é local e não deve ser versionado. Use o `.env.example` como modelo, sem segredos reais.

## O que o projeto demonstra

- Modelagem de dados com Prisma (usuários e empréstimos)
- Cadastro com senha em hash e login com token JWT
- Middleware de autenticação protegendo rotas
- Migração de sessão (`express-session`) para JWT, documentada no guia abaixo

---

# Autenticação com JWT + Bcrypt

Guia passo a passo para migrar de autenticação via `express-session` para **JWT (JSON Web Token)**, com hash de senhas usando **bcrypt** e leitura de token via **cookie-parser**.

---

## 1° Passo — Instalação das Dependências

Execute os comandos abaixo na **raiz do projeto**:

```bash
npm install express
npm install bcryptjs
npm install method-override
npm install cookie-parser
npm install bcrypt jsonwebtoken dotenv
```

---

## 2° Passo — Criando o arquivo `.env`

O arquivo .env guarda configurações e informações sensíveis fora do código principal. Na pasta do projeto, copie o modelo e ajuste localmente:

```bash
cp .env.example .env
```

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="troque-por-um-segredo-longo-e-aleatorio"
JWT_EXPIRES_IN="1h"
```

| Variável | Descrição |
|---|---|
| `DATABASE_URL` | Localiza o banco de dados |
| `JWT_SECRET` | Chave secreta usada para assinar e validar os tokens |
| `JWT_EXPIRES_IN` | Tempo de expiração do token (ex.: `1h`) |

---

## 3° Passo — Ajustando a Tabela `Usuario` do Prisma

Altere o model `Usuario` adicionando o campo `senha`:

```prisma
model Usuario {
  // [...]
  senha       String

  emprestimos Emprestimo[]
}
```

Depois, rode os comandos:

```bash
npm install @prisma/client
npm install @prisma/adapter-better-sqlite3 better-sqlite3
npx prisma generate
npm install ejs
```

---

## 4° Passo — Ajustes no `app.js` (criação e login)

**Acima das rotas**, garanta que o cadastro salve a senha com hash:

```js
await prisma.usuario.create({ data: { nome, email, senha: hashed } });
```

**No `try` da rota `/login`**, substitua a verificação antiga por:

```js
try {
  const usuario = await prisma.usuario.findUnique({ where: { email } });

  if (!usuario || usuario.senha !== senha) {
    return res.render('login.html', {
      erro: 'E-mail ou senha inválidos.',
      sucesso: null
    });
  }
}
```

---

## 5° Passo — Criando o middleware `auth.js`

Crie o arquivo `Middlewares/auth.js` com o conteúdo:

```js
const jwt = require('jsonwebtoken');

function autenticarJWT(req, res, next) {
    const authHeader = req.headers.authorization;
    const tokenFromHeader = authHeader && authHeader.startsWith('Bearer ') ? authHeader.split(' ')[1] : null;
    const token = tokenFromHeader || req.cookies?.token;

    if (!token) {
        return res.status(401).render('login.html', {
            erro: 'Autentique-se para continuar.', sucesso: null
        });
    }

    try {
        const payload = jwt.verify(token, process.env.JWT_SECRET);
        req.user = payload;
        return next();
    } catch (err) {
        console.error('Token inválido:', err.message);
        return res.status(401).render('login.html', {
            erro: 'Sessão inválida. Faça login novamente.', sucesso: null
        });
    }
}

function usuarioOpcional(req, res, next) {
    const token = req.cookies?.token;
    if (!token) {
        req.user = null;
        return next();
    }
    try {
        req.user = jwt.verify(token, process.env.JWT_SECRET);
    } catch (err) {
        req.user = null;
    }
    next();
}

module.exports = { autenticarJWT, usuarioOpcional };
```

---

## 6° Passo — Removendo `express-session` e configurando JWT

Remova do `app.js` o `require('express-session')` e o `app.use(session({ ... }))` antigos. Adicione:

```js
require('dotenv').config();

const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const cookieParser = require('cookie-parser');

const { autenticarJWT, usuarioOpcional } = require('./Middlewares/auth');
```

Logo após `const port = 5000;`, adicione `app.use(cookieParser());` e atualize o bloco de middlewares:

```js
app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.use(methodOverride('_method'));
app.use(logger);
app.use(usuarioOpcional);

app.use((req, res, next) => {
    res.locals.usuarioLogado = req.user || null;
    next();
});
```

---

## 7° Passo — Protegendo rotas e ajustando login/logout

```js
app.post('/emprestar',        autenticarJWT, async (req, res) => { /* ... */ });
app.post('/cadastrar-livro',  autenticarJWT, async (req, res) => { /* ... */ });
app.post('/devolver/:id',     autenticarJWT, async (req, res) => { /* ... */ });
```

Na rota `GET /login` e `GET /cadastro`, redirecione para `/livros` se `req.user` existir. No `POST /login`, troque a sessão por JWT:

```js
if (!usuario || !(await bcrypt.compare(senha, usuario.senha))) { /* ... */ }

const token = jwt.sign(
  { id: usuario.id, nome: usuario.nome, email: usuario.email },
  process.env.JWT_SECRET,
  { expiresIn: process.env.JWT_EXPIRES_IN || '1h' }
);

res.cookie('token', token, { httpOnly: true, secure: false });
res.redirect('/livros');
```

Rota `/logout`:

```js
app.get('/logout', (req, res) => {
  res.clearCookie('token');
  res.redirect('/login');
});
```

Cadastro com hash:

```js
const senhaHash = await bcrypt.hash(senha, 12);

await prisma.usuario.create({
  data: { nome, email, senha: senhaHash }
});

return res.redirect('/login?cadastro=ok');
```

---

## 8° Passo — (Opcional) Re-hash de senhas antigas

Se já existirem usuários com senhas em texto puro, crie `scripts/rehash-senhas.js` para aplicar bcrypt nas senhas antigas e execute com `node scripts/rehash-senhas.js`.

---

## Resumo do Fluxo

1. **Instalar** dependências (`bcryptjs`, `jsonwebtoken`, `cookie-parser`, `dotenv`).
2. **Configurar** variáveis de ambiente no `.env` a partir do `.env.example`.
3. **Adicionar** campo `senha` no model `Usuario` e regenerar o Prisma.
4. **Criar** o middleware `auth.js` com `autenticarJWT` e `usuarioOpcional`.
5. **Remover** `express-session` e usar **JWT via cookie**.
6. **Proteger** rotas sensíveis com `autenticarJWT`.
7. **Assinar** o token no login e **limpar** o cookie no logout.
8. *(Opcional)* Rodar script de re-hash para senhas antigas.

---

> **Dica:** mantenha o `JWT_SECRET` fora do versionamento (adicione `.env` ao `.gitignore`) e, em produção, use `secure: true` no cookie (requer HTTPS).
