# 🎨 Sistema de Gerenciamento para Salão de Beleza

Um sistema completo de gerenciamento desenvolvido com React + TypeScript (frontend) e Node.js + MySQL (backend).

## 🚀 Como Executar

### Pré-requisitos
- Node.js (versão 16 ou superior)
- MySQL (versão 8.0 ou superior)
- npm ou yarn

### 1. Configurar o Banco de Dados
1. Instale e configure o MySQL
2. Crie um banco de dados chamado `beleza_store`
3. Configure as credenciais no arquivo `front/backend/config.env`

### 2. Configurar o Backend
```bash
# Navegar para o backend
cd front/backend

# Instalar dependências
npm install

# Inicializar o banco de dados
npm run init-db

# Iniciar o servidor
npm run dev
```

### 3. Configurar o Frontend
```bash
# Em um novo terminal, navegar para o frontend
cd front

# Instalar dependências
npm install

# Iniciar o servidor de desenvolvimento
npm run dev
```

## 🌐 Acessos
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **Credenciais**: admin@salao.com / admin123

## 📁 Estrutura do Projeto
```
├── front/                 # Frontend React + TypeScript
│   ├── src/
│   │   ├── components/   # Componentes React
│   │   ├── pages/        # Páginas da aplicação
│   │   └── services/     # Serviços de API
│   └── backend/          # Backend Node.js + Express
│       ├── config/       # Configurações
│       ├── routes/       # Rotas da API
│       └── scripts/      # Scripts de inicialização
└── docs/                 # Documentação
```

## 🎯 Funcionalidades
- ✅ Dashboard com estatísticas
- ✅ Gerenciamento de produtos
- ✅ Gerenciamento de clientes
- ✅ Sistema de agendamentos
- ✅ Interface responsiva
- ✅ API REST completa
- ✅ Banco de dados MySQL
- ✅ Autenticação de usuários

## 🔧 Tecnologias Utilizadas
- **Frontend**: React, TypeScript, Vite, Tailwind CSS
- **Backend**: Node.js, Express.js, MySQL2
- **Banco de Dados**: MySQL
- **Autenticação**: JWT (JSON Web Tokens)

## 📝 Notas Importantes
- O sistema usa MySQL como banco de dados
- Todas as configurações estão no arquivo `front/backend/config.env`
- O usuário padrão é criado automaticamente durante a inicialização
- O sistema inclui dados de exemplo para teste

## 🐛 Solução de Problemas
- Verifique se o MySQL está rodando
- Confirme as credenciais no arquivo `config.env`
- Execute `npm run init-db` para recriar as tabelas
- Verifique se as portas 3000 e 5000 estão disponíveis

## 📞 Suporte
Para mais detalhes, consulte o arquivo `front/INSTRUCOES_EXECUCAO.md`



