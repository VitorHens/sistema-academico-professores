# 🎓 Sistema Acadêmico para Professores

<p align="center">
  <img src="public/imagens/logo.png" alt="Logo do Sistema Acadêmico" width="180">
</p>

Sistema web desenvolvido para gerenciamento de informações acadêmicas, com uma interface voltada ao trabalho de professores. A aplicação integra **front-end, API REST, autenticação JWT e banco de dados MySQL**.

## Roteiro de demonstração

Com a aplicação configurada, entre pela [tela de login](public/Login.html). Acompanhe uma turma desde o cadastro até o lançamento de notas.

1. Cadastre um aluno, um professor e uma disciplina.
2. Associe o professor e a disciplina a uma turma. Em seguida, matricule o aluno.
3. Abra [Notas](public/Notas.html) e selecione a matrícula para registrar nota e frequência.

[Documentação da API](API.md) · [Estrutura do banco](docs/banco.sql) · [Cliente HTTP](public/ApiService.js)

## Funcionalidades

- 👨‍🎓 Gerenciamento de alunos
- 👨‍🏫 Gerenciamento de professores
- 📚 Gerenciamento de disciplinas
- 🏫 Gerenciamento de turmas
- 📝 Controle de matrículas
- 📊 Cadastro de notas e frequência
- 🔐 Login de professores
- 🔑 Proteção de rotas com JWT (JSON Web Token)
- 🔄 Operações CRUD: cadastro, consulta, atualização e exclusão
- 💾 Persistência de dados em MySQL utilizando PDO

## 🛠️ Tecnologias utilizadas

- PHP
- Slim Framework 4
- JavaScript
- HTML5
- Bootstrap
- MySQL
- PDO
- JWT (`firebase/php-jwt`)
- Composer
- API REST

## 🏗️ Arquitetura

O back-end é organizado em camadas para separar as responsabilidades da aplicação:

```text
Interface Web
     ↓
   API REST
     ↓
Controllers
     ↓
 Services
     ↓
   DAOs
     ↓
  MySQL
```

O projeto também utiliza **Models, Routes e Middlewares** para organizar entidades, endpoints e autenticação.

## 🔐 Autenticação

O acesso aos recursos protegidos é feito por meio de **JWT (JSON Web Token)**. Após o login, o token é utilizado nas requisições para validar o acesso do professor aos recursos da API.

## 📡 API REST

A documentação dos principais endpoints está disponível em [`API.md`](./API.md).

A aplicação utiliza localmente:

```text
http://localhost:8080
```

## ▶️ Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/VitorHens/sistema-academico-professores.git
cd sistema-academico-professores
```

### 2. Instale as dependências

```bash
composer install
```

### 3. Configure o MySQL

Importe [docs/banco.sql](docs/banco.sql) em uma instância MySQL de desenvolvimento para criar o banco `universidadeWeb`. Confira os parâmetros de conexão em [public/index.php](public/index.php).

O servidor lê as variáveis de ambiente `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` e `DB_PASSWORD`. Veja os valores locais em [.env.example](.env.example). O PHP não carrega esse arquivo automaticamente. Exporte as variáveis no terminal antes de iniciar o servidor.

### 4. Configure a chave de assinatura e inicie o servidor

Defina uma nova chave aleatória em `JWT_SECRET` antes de iniciar. A chave anterior foi publicada no histórico e deve ser descartada. Use pelo menos 32 bytes e mantenha a mesma chave em todas as instâncias do servidor. Ao trocar a chave, os usuários precisam entrar novamente.

Em PowerShell, para uma sessão local de teste, execute os dois comandos na mesma janela.

```powershell
$env:JWT_SECRET = php -r "echo bin2hex(random_bytes(32));"
composer start
```

Em Bash, use o bloco abaixo.

```bash
export JWT_SECRET="$(php -r 'echo bin2hex(random_bytes(32));')"
composer start
```

Com a variável já configurada, você também pode iniciar diretamente com o servidor do PHP.

```bash
php -S localhost:8080 -t public
```

Depois acesse a aplicação pelo navegador em [Login](http://localhost:8080/Login.html).

O acesso por nome e ID é destinado à demonstração local com dados fictícios. A chave protege a assinatura dos tokens, mas não transforma o ID em uma senha individual.

## 📁 Estrutura principal

```text
├── public/             # Interface web e ponto de entrada da aplicação
├── src/api/            # Código da API
├── docs/               # Documentação complementar
├── API.md              # Documentação dos endpoints
├── composer.json       # Dependências e scripts PHP
└── composer.lock       # Versões das dependências
```

## 🎯 Objetivo do projeto

O projeto foi desenvolvido para praticar a construção de uma aplicação web completa, incluindo **consumo de API, autenticação, operações CRUD, organização em camadas e integração com banco de dados relacional**.

---

Desenvolvido por **Vitor Hens**.
