# Node.js API com Supabase

API em Node.js integrada ao Supabase, com suporte a CORS e documentação Swagger.

## Pré-requisitos

Antes de iniciar, você precisa ter instalado em sua máquina:

- [Node.js](https://nodejs.org/) (versão 18 ou superior recomendada)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/)
- Conta no [Supabase](https://supabase.com/) e um projeto criado

## Instalação

1. Clone o repositório:

```bash
git clone <URL_DO_REPOSITORIO>
cd nodejs-supabase
Instale as dependências:

bash
Copiar código
npm install
ou, se usar yarn:

bash
Copiar código
yarn install
Configuração
Crie um arquivo .env na raiz do projeto:

env
Copiar código
SUPABASE_URL=<sua-url-do-supabase>
SUPABASE_KEY=<sua-chave-anon-ou-service-role>
PORT=3000
Ajuste o arquivo index.js para usar as variáveis do .env e inicializar o Supabase.

Scripts úteis
Executar em modo produção:

bash
Copiar código
npm start
Executar em modo desenvolvimento com reload automático:

bash
Copiar código
npm run dev
Documentação da API
A documentação Swagger estará disponível em:

bash
Copiar código
http://localhost:3000/api-docs
Tecnologias
Node.js

Express

Supabase

Swagger (documentação)

CORS

dotenv