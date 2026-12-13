# Meu Projeto Full Stack (React + Node.js)

Aplicação Full Stack estruturada em monorepo, com frontend desenvolvido em **React + Vite** e backend em **Node.js + Express**, incluindo integração contínua (CI/CD) via **GitHub Actions**.

## Estrutura do Projeto

```text
meu-projeto-react-node/
├── frontend/             # Interface do usuário (React + Vite)
│   ├── src/
│   │   ├── api.js        # Cliente HTTP centralizado (Fetch API + variáveis de ambiente)
│   │   └── App.jsx       # Componente principal
│   └── .env              # Variáveis de ambiente locais (VITE_API_URL)
├── backend/              # API REST (Node.js + Express)
│   └── server.js         # Servidor Express, rotas e configuração de CORS
├── .github/workflows/    # Automação de CI/CD (GitHub Actions)
└── README.md             # Documentação do projeto
