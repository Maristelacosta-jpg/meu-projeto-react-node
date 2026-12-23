# Meu Projeto Full Stack

Aplicação full stack criada com React, Vite, Node.js e Express.

[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)](https://github.com/features/actions)

## Sobre

O projeto possui duas partes independentes:

- **Frontend:** interface em React executada pelo Vite.
- **Backend:** API REST em Express que retorna o estado da aplicação.
- **CI:** workflow do GitHub Actions para validar o frontend e o backend.

A interface consulta `GET http://localhost:3000/api` e mostra a mensagem recebida do backend.

## Tecnologias

- React 19
- Vite
- JavaScript
- Node.js
- Express
- CORS
- GitHub Actions

## Estrutura

```text
meu-projeto-react-node/
├── backend/
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── .github/
│   └── workflows/
│       └── ci.yml
└── README.md
```

## Pré-requisitos

- Node.js 20 ou superior
- npm

## Executar localmente

Instale as dependências e inicie o backend em um terminal:

```bash
cd backend
npm install
npm start
```

O backend ficará disponível em `http://localhost:3000`.

Em outro terminal, instale as dependências e execute o frontend:

```bash
cd frontend
npm install
npm run dev
```

Abra o endereço informado pelo Vite, normalmente `http://localhost:5173`.

## API

### Verificar o backend

```http
GET /api
```

Exemplo de resposta:

```json
{
  "status": "ok",
  "mensagem": "Backend funcionando!"
}
```

## Scripts

### Frontend

```bash
npm run dev      # inicia o servidor de desenvolvimento
npm run build    # gera a versão de produção em dist/
npm run preview  # serve localmente o build de produção
npm run lint     # executa a análise estática
npm run deploy   # publica a pasta dist/ no GitHub Pages
```

### Backend

```bash
npm start  # inicia o servidor na porta 3000
```

## Build e validação

Para compilar o frontend:

```bash
cd frontend
npm run build
```

Para analisar o frontend:

```bash
cd frontend
npm run lint
```

O workflow `.github/workflows/ci.yml` é executado em pushes e pull requests para a branch `main`. Ele valida as dependências e executa o build do frontend e a inicialização do backend.
