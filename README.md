<div align="center">

# 🚀 Meu Projeto Full Stack — React + Node.js

**Aplicação Full Stack moderna em arquitetura monorepo, integrando frontend reativo em React + Vite com API REST em Node.js + Express e automação CI/CD.**

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)

</div>

---

## 📋 Sobre o Projeto

Este repositório demonstra a construção e integração de uma aplicação Full Stack completa, separando claramente as responsabilidades entre interface do usuário, regras de negócio no servidor e validação contínua de código.

### ✨ Destaques da Arquitetura
* **Comunicação Desacoplada:** Cliente HTTP centralizado (`frontend/src/api.js`) utilizando **Fetch API** e variáveis de ambiente do Vite (`VITE_API_URL`).
* **Segurança & Configuração:** Gerenciamento de origens cruzadas com **CORS** e isolamento de credenciais via **Dotenv** (`.env`).
* **Integração Contínua (CI):** Pipeline automatizado no **GitHub Actions** que valida dependências, build do frontend e execução do backend a cada alteração.

---

## 🗂️ Estrutura de Pastas

```text
meu-projeto-react-node/
├── 📁 frontend/                # Aplicação cliente (React + Vite)
│   ├── 📁 public/              # Arquivos estáticos e ícones
│   ├── 📁 src/
│   │   ├── 📄 api.js           # Cliente HTTP centralizado com tratamento de erros
│   │   ├── 📄 App.jsx          # Componente principal da interface
│   │   └── 📄 main.jsx         # Ponto de entrada do React
│   ├── 📄 .env                 # Variáveis de ambiente locais (não versionado)
│   └── 📄 package.json         # Dependências e scripts do frontend
│
├── 📁 backend/                 # Servidor e API REST (Node.js + Express)
│   ├── 📄 server.js            # Configuração do Express, CORS e rotas da API
│   └── 📄 package.json         # Dependências e scripts do servidor
│
├── 📁 .github/workflows/       # Esteira de CI/CD
│   └── 📄 ci.yml               # Workflow de validação e build automatizado
│
├── 📄 .gitignore               # Arquivos ignorados pelo Git
└── 📄 README.md                # Documentação do projeto
