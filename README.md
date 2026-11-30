# Administração Loja X

Sistema web de gestão administrativa desenvolvido em Node.js, Express e PostgreSQL, adaptado para trabalho acadêmico com banco de dados próprio e fluxo de primeiro acesso integrado.

---

## Visão geral e módulos

- **Autenticação e controle de acesso:** login com senha em hash bcrypt, tokens JWT de acesso curto, refresh tokens rotacionados em hash SHA-256, bloqueio por excesso de tentativas e auditoria de ações.
- **Primeiro acesso integrado:** ao iniciar com o banco vazio, o sistema abre diretamente a tela de criação do primeiro administrador.
- **Perfis de acesso:** Administrador, Venerável Mestre, Secretário, Chanceler, Tesoureiro, Fraternidade Feminina e Irmão, com validação em duas camadas (API e interface).
- **Venerância:** gestão de mandatos e quadro de oficiais.
- **Secretaria:** livro de atas (com impressão/PDF e travamento após arquivamento), sessões/eventos, calendário, comunicados e controle de envios.
- **Tesouraria:** financeiro (mensalidades, cobranças em lote, pagamento parcial, entradas e saídas avulsas, exportação CSV), solicitações de correção com aprovação, caixa com balancete e relatório por membro.
- **Chancelaria e Unidade:** cadastro completo de membros, familiares, frequência em sessões, visitações, relatórios e dados institucionais da Administração Loja X.

---

## Pré-requisitos

- **Node.js 20+**
- Banco **PostgreSQL 13+** (local via `embedded-postgres` incluso ou instância externa como Neon/Supabase)

---

## Como executar localmente do zero

No Windows, abra a pasta `administracao-loja-x` no VS Code e selecione **Terminal → Novo Terminal**. Use o Prompt de Comando (CMD) ou o PowerShell na pasta que contém `package.json`. Os passos 1 e 2 preparam a primeira execução. Nas próximas vezes, comece pelo passo 3.

### 1. Verificar o Node.js e instalar as dependências

```powershell
node -v
npm.cmd -v
```

Se algum comando não for reconhecido ou se a versão do Node.js for anterior à 20, instale a versão LTS com o comando abaixo. Depois, reabra o VS Code e confira as versões novamente.

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

Com o Node.js e o npm disponíveis, instale as dependências do projeto, incluindo o PostgreSQL de desenvolvimento.

```powershell
npm.cmd ci
```

### 2. Configurar o ambiente local

O bloco abaixo cria o arquivo `.env` a partir de `.env.example`, que já aponta para o banco local, e gera uma chave de sessão aleatória. Se você já tem um `.env`, confira se `DATABASE_URL` aponta para o banco local indicado em `.env.example`.

```powershell
node -e "const fs = require('fs'); if (fs.existsSync('.env')) console.log('.env ja existe'); else fs.writeFileSync('.env', fs.readFileSync('.env.example', 'utf8').replace(/^JWT_SECRET=.*/m, 'JWT_SECRET=' + require('crypto').randomBytes(48).toString('hex')), {flag:'wx'})"
```

### 3. Iniciar o PostgreSQL no primeiro terminal

```powershell
npm.cmd run dev:db
```

Aguarde a mensagem **PostgreSQL de desenvolvimento rodando na porta 55433**. Deixe esse terminal aberto. O banco `administracao_loja_x` guarda os dados na pasta `.devdb/`.

### 4. Iniciar o servidor Node.js no segundo terminal

Clique no **+** do terminal do VS Code. Na mesma pasta do projeto, execute:

```powershell
npm.cmd start
```

O comando prepara as tabelas e inicia o servidor. Mantenha os dois terminais abertos enquanto usa o site. Para verificar se o servidor está respondendo, abra a [página de saúde](http://localhost:3000/health).

### 5. Abrir o site e entrar no painel

Abra [http://localhost:3000](http://localhost:3000) no navegador. O servidor Node.js serve tanto a tela de acesso quanto o painel. Com o banco vazio, aparece **Configuração do primeiro acesso**. Cadastre o primeiro administrador para entrar no painel. Depois que você sair da conta, o mesmo endereço abrirá o login.

Você também pode criar o administrador pelo terminal depois de iniciar o banco e preparar as tabelas. Substitua o nome, o e-mail e a senha do exemplo.

```powershell
npm.cmd run user:create -- "Administrador" admin@exemplo.com "SenhaForte@2026" admin
```

---

## Comandos disponíveis

| Comando | Descrição |
| --- | --- |
| `npm start` | Executa `db:init` e inicia o servidor |
| `npm run dev` | Inicia o servidor em modo watch |
| `npm run dev:db` | Inicia o PostgreSQL embutido local (`.devdb/`, porta `55433`) |
| `npm run db:init` | Cria ou atualiza as tabelas do banco (`sql/schema.sql`) |
| `npm run user:create -- "Nome" email senha perfil` | Cria um usuário pelo terminal |
| `npm run user:reset -- email ["nova senha"]` | Redefine a senha de um usuário |
| `npm run seed:demo` | Carrega dados fictícios opcionais para testes (não é executado automaticamente) |
| `npm run seed:demo:remover` | Remove os dados fictícios do `seed:demo` |
| `npm run verificar` | Testa saúde e autenticação na API em execução |
| `npm test` | Executa a suíte de testes automatizados (`node --test`) |

---

## Estrutura do projeto

```text
administracao-loja-x/
├── public/               → interface web estática (HTML, CSS, JS, SVG)
├── scripts/              → script de verificação da API
├── sql/schema.sql        → schema idempotente do PostgreSQL
├── src/
│   ├── server.js         → ponto de entrada HTTP
│   ├── app.js            → configuração Express, Helmet, CSP e rotas
│   ├── config.js         → leitura e validação do .env
│   ├── db.js             → pool de conexão PostgreSQL
│   ├── schemas.js        → validação Zod de entradas e regras
│   ├── middleware/       → autenticação, autorização, erros e rate limit
│   ├── routes/           → endpoints REST por módulo
│   ├── lib/              → tokens JWT, auditoria, tesouraria e utilidades
│   └── scripts/          → inicialização do banco, usuários e banco local
├── tests/                → testes automatizados com node:test
├── .env.example          → modelo de variáveis de ambiente
└── render.yaml           → blueprint de deploy
```
