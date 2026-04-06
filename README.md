📘 Respostas
Middleware no Express

Middleware funciona como uma etapa intermediária que processa a requisição antes dela chegar na rota final.

Ele é essencial porque aplicações mobile geralmente enviam dados em JSON, e o Express não interpreta isso automaticamente. Por isso usamos:app.use(express.json());Assim, os dados ficam disponíveis em req.body.

NoSQL vs SQL
SQL: usa tabelas com estrutura definida, menos flexível para mudanças
NoSQL: trabalha com dados mais dinâmicos (como JSON), facilitando alterações

Como um catálogo de livros pode sofrer mudanças frequentes, o NoSQL costuma ser mais adequado, pois exige menos ajustes estruturais.

Hashing com bcryptjs

Hashing converte a senha em um formato irreversível.

O bcrypt:

Gera hashes seguros
Adiciona um “salt” para aumentar a proteção

Isso garante que, mesmo em caso de vazamento do banco, as senhas reais não sejam expostas.

.env e dotenv

O arquivo .env armazena informações sensíveis, como chaves e credenciais.

O dotenv é usado para carregar essas variáveis no projeto.

Vantagens:

Evita expor dados no código
Aumenta a segurança da aplicação
Resumo
Middleware permite lidar com JSON nas requisições
NoSQL é mais flexível para dados que mudam com frequência
bcrypt protege as senhas
.env guarda informações sensíveis com segurança
📘 Fluxo de Cadastro (React Native + MongoDB)

Quando um usuário cria uma conta no app, o processo segue estas etapas:

Preenchimento do formulário
O usuário informa username, email e senha
Envio para o backend
Os dados são enviados em JSON para a API
Processamento no servidor
O Express interpreta os dados via express.json()
Validação
O backend verifica se os campos são válidos e se o email já está cadastrado
Criptografia da senhaconst hash = await bcrypt.hash(password, 10);Armazenamento no banco
Os dados são salvos no MongoDB com a senha criptografada
Resposta ao aplicativo
A API retorna sucesso ou erro (como email duplicado)

