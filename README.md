# 🎓 Escola de Cursos

Sistema web para gerenciamento acadêmico, desenvolvido para organizar cursos, módulos, instrutores, categorias, turmas, matrículas e alunos em uma única aplicação.

A plataforma permite administrar a estrutura dos cursos, acompanhar a formação das turmas e gerenciar as matrículas dos alunos, aplicando regras de negócio para controle de vagas, relacionamentos e integridade dos dados.

<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%2010-512BD4?logo=dotnet&logoColor=white" alt="C# e .NET 10">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=dotnet&logoColor=white" alt="ASP.NET Core MVC">
  <img src="https://img.shields.io/badge/Entity%20Framework%20Core-ORM-512BD4?logo=dotnet&logoColor=white" alt="Entity Framework Core">
  <img src="https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/AutoMapper-Mapping-BE3434?style=flat" alt="AutoMapper">
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white" alt="Microsoft Azure">
</p>

<p align="center">
  <a href="https://escola-de-cursos-d6bagnbrc3h9dacj.chilecentral-01.azurewebsites.net/">
    <img src="https://img.shields.io/badge/🌐_ACESSAR_APLICAÇÃO_PUBLICADA-4169A1?style=for-the-badge" alt="Acessar aplicação publicada">
  </a>
</p>

<p align="center">
  <img src="./.docs/home.gif" alt="Demonstração da aplicação Escola de Cursos" width="850">
</p>

---

## 📌 Sobre o projeto

A **Escola de Cursos** é uma aplicação web desenvolvida com ASP.NET Core MVC, utilizando C# e Entity Framework Core.

O sistema foi desenvolvido no contexto da formação da Academia do Programador e contempla funcionalidades para gerenciamento acadêmico, desde a organização dos cursos e seus módulos até a administração de turmas, instrutores, alunos e matrículas.

A aplicação utiliza arquitetura em camadas, separando as responsabilidades de apresentação, aplicação, domínio e infraestrutura.

## ⚙️ Funcionalidades

| Módulo | O que oferece | Demonstração |
|---|---|---|
| 🎓 **Cursos** | Cadastro, edição, exclusão e consulta de cursos, com categorias, descrição, carga horária e nível. | [Visualizar GIF](./.docs/cursos.gif) |
| 📚 **Módulos** | Gerenciamento dos módulos vinculados aos cursos, com título, descrição, duração e ordem de apresentação. | [Visualizar GIF](./.docs/modulos.gif) |
| 👨‍🏫 **Instrutores** | Cadastro, edição, exclusão e consulta de instrutores. | [Visualizar GIF](./.docs/instrutores.gif) |
| 🏷️ **Categorias** | Gerenciamento de categorias e consulta dos cursos vinculados. | [Visualizar GIF](./.docs/categorias.gif) |
| 🏫 **Turmas** | Cadastro, edição, exclusão e consulta de turmas, com curso, instrutor, período e capacidade. | [Visualizar GIF](./.docs/turmas.gif) |
| 📝 **Matrículas** | Cadastro de matrículas, consulta por turma e alteração da situação dos alunos. | [Visualizar GIF](./.docs/matriculas.gif) |
| 👥 **Alunos** | Cadastro, edição, exclusão e consulta de alunos. | [Visualizar GIF](./.docs/alunos.gif) |

---

## 📋 Requisitos funcionais e regras de negócio

### 🎓 1. Módulo de Cursos

**Requisitos funcionais**

- Cadastrar novos cursos.
- Editar cursos cadastrados.
- Excluir cursos cadastrados.
- Visualizar os cursos disponíveis.
- Consultar os módulos vinculados a um curso.

**Regras de negócio**

Campos obrigatórios:

- Título (entre 2 e 100 caracteres).
- Descrição (entre 2 e 100 caracteres).
- Categoria.
- Carga horária.
- Nível (Iniciante, Intermediário ou Avançado).

Validações:

- O título do curso deve ser único.
- A categoria deve existir.
- A carga horária deve ser maior que zero.
- Não permitir excluir um curso que possua turmas vinculadas.
- Ao excluir um curso, seus módulos vinculados são removidos em cascata.

---

### 📚 2. Módulo de Módulos

**Requisitos funcionais**

- Cadastrar módulos em um curso.
- Editar módulos cadastrados.
- Excluir módulos.
- Visualizar os módulos de um curso.
- Organizar os módulos pela ordem de apresentação.

**Regras de negócio**

Campos obrigatórios:

- Título (entre 2 e 100 caracteres).
- Descrição (entre 2 e 100 caracteres).
- Duração em horas.
- Ordem de apresentação.

Validações:

- Todo módulo deve estar vinculado a um curso.
- A duração deve ser maior que zero.
- A ordem deve ser maior que zero.
- Não permitir duas ordens iguais dentro do mesmo curso.
- Os módulos devem ser apresentados em ordem crescente.

---

### 👨‍🏫 3. Módulo de Instrutores

**Requisitos funcionais**

- Cadastrar novos instrutores.
- Editar instrutores cadastrados.
- Excluir instrutores.
- Visualizar os instrutores cadastrados.

**Regras de negócio**

Campos obrigatórios:

- Nome (entre 2 e 100 caracteres).
- CPF (11 dígitos).
- Telefone (10 ou 11 dígitos).
- E-mail (formato válido).

Validações:

- Não permitir CPF duplicado.
- Não permitir e-mail duplicado.
- Não permitir excluir um instrutor que possua turmas vinculadas.

---

### 🏷️ 4. Módulo de Categorias

**Requisitos funcionais**

- Cadastrar novas categorias.
- Editar categorias cadastradas.
- Excluir categorias.
- Visualizar as categorias cadastradas.
- Consultar os cursos vinculados a uma categoria.

**Regras de negócio**

Campo obrigatório:

- Título (entre 2 e 100 caracteres).

Validações:

- O título da categoria deve ser único.
- Uma categoria pode ser cadastrada sem cursos associados.
- Não permitir excluir uma categoria que possua cursos vinculados.

---

### 🏫 5. Módulo de Turmas

**Requisitos funcionais**

- Cadastrar novas turmas.
- Editar turmas cadastradas.
- Excluir turmas.
- Visualizar as turmas cadastradas.
- Consultar os alunos matriculados.
- Consultar as matrículas vinculadas à turma.

**Regras de negócio**

Campos obrigatórios:

- Nome (entre 2 e 100 caracteres).
- Curso.
- Instrutor.
- Data de início.
- Data de término.
- Capacidade de alunos.

Validações:

- O curso deve existir.
- O instrutor deve existir.
- A data de início não pode ser anterior à data atual.
- A data de término deve ser posterior à data de início.
- A capacidade deve estar entre 1 e 30 alunos.
- Não permitir excluir uma turma que possua matrículas ativas.
- Quando permitida a exclusão, as matrículas restantes são removidas em cascata.

---

### 📝 6. Módulo de Matrículas

**Requisitos funcionais**

- Cadastrar novas matrículas.
- Visualizar as matrículas de uma turma.
- Editar a situação de uma matrícula.
- Consultar os alunos vinculados a uma turma.

**Regras de negócio**

Campos:

- Aluno.
- Turma.
- Data da matrícula.
- Situação (Ativa, Cancelada ou Concluída).

Validações:

- O aluno deve estar previamente cadastrado.
- A turma deve existir.
- A data da matrícula é atribuída automaticamente pelo sistema.
- Uma nova matrícula deve iniciar com a situação Ativa.
- Não permitir mais de uma matrícula para o mesmo aluno na mesma turma.
- O cadastro de matrículas deve respeitar a capacidade máxima da turma.
- Somente matrículas ativas são consideradas no controle de vagas.
- A reativação de uma matrícula também deve respeitar a capacidade disponível.
- A alteração da situação permite cancelar, concluir ou reativar uma matrícula.

---

### 👥 7. Módulo de Alunos

**Requisitos funcionais**

- Cadastrar novos alunos.
- Editar alunos cadastrados.
- Excluir alunos.
- Visualizar os alunos cadastrados.

**Regras de negócio**

Campos obrigatórios:

- Nome (entre 2 e 100 caracteres).
- CPF (11 dígitos).
- Telefone (10 ou 11 dígitos).
- E-mail (formato válido).
- Endereço (entre 2 e 100 caracteres).

Validações:

- Não permitir CPF duplicado.
- Não permitir e-mail duplicado.
- Um aluno pode participar de diferentes turmas.
- Não permitir excluir um aluno que possua matrículas ativas.
- Quando não houver matrículas ativas, as matrículas restantes são removidas antes da exclusão do aluno.

---

## 🛠️ Tecnologias utilizadas

| Categoria | Tecnologias |
|---|---|
| Linguagem | C# |
| Plataforma | .NET 10 |
| Framework | ASP.NET Core MVC |
| Interface | Razor Views, Tag Helpers, Bootstrap 5.3.8, Bootstrap Icons e CSS |
| Banco de dados | SQL Server |
| ORM | Entity Framework Core 10 |
| Mapeamento | AutoMapper 16 |
| Resultados | FluentResults |
| Logging | Serilog |
| Monitoramento | New Relic |
| Projeto de banco de dados | Microsoft.Build.Sql |
| Integração e publicação | GitHub Actions |
| Hospedagem | Microsoft Azure |

---

## 🏗️ Arquitetura e organização do projeto

O projeto utiliza uma arquitetura em camadas, separando as responsabilidades da aplicação e organizando os componentes por módulos funcionais.

A solução `EscolaDeCursos.slnx` contém quatro projetos principais:

| Projeto | Responsabilidade |
|---|---|
| `EscolaDeCursos.WebApp` | Camada de apresentação, controllers, ViewModels, views Razor e configuração da aplicação. |
| `EscolaDeCursos.Aplicacao` | Serviços, DTOs, consultas e regras de aplicação dos módulos. |
| `EscolaDeCursos.Dominio` | Entidades, enums, interfaces e regras de negócio. |
| `EscolaDeCursos.Infra` | Repositórios, DbContext, mapeamentos do Entity Framework Core, migrations e logging. |

### Relacionamentos principais

O modelo de dados contempla os seguintes relacionamentos:

- Uma categoria pode possuir vários cursos.
- Um curso pode possuir vários módulos.
- Um curso pode possuir várias turmas.
- Um instrutor pode estar vinculado a várias turmas.
- Um aluno pode participar de várias turmas.
- Uma turma pode possuir vários alunos.

A relação entre alunos e turmas é representada pela entidade **Matrícula**, que registra a data e a situação de cada vínculo.

O Entity Framework Core gerencia os relacionamentos, chaves estrangeiras, índices únicos e restrições de exclusão.

---

## 🚀 Como utilizar

### Pré-requisitos

- .NET 10 SDK.
- SQL Server ou SQL Server LocalDB.
- PowerShell.
- Acesso ao NuGet para restauração das dependências.
- Ferramenta `dotnet-ef` versão 10.0.9.
- Chave de licença do New Relic.

### 1. Clone o repositório

```bash
git clone https://github.com/JuliaaHartmann/escola-de-cursos.git
```

### 2. Acesse a pasta do projeto

```bash
cd escola-de-cursos
```

### 3. Restaure as dependências

```bash
dotnet restore EscolaDeCursos.slnx
```

### 4. Compile a solução

```bash
dotnet build EscolaDeCursos.slnx --no-restore
```

### 5. Configure o ambiente

A aplicação utiliza User Secrets para armazenar configurações sensíveis.

Defina os caminhos dos projetos no PowerShell:

```powershell
$web = "EscolaDeCursos.WebApp/EscolaDeCursos.WebApp.csproj"
$infra = "EscolaDeCursos.Infra/EscolaDeCursos.Infra.csproj"
```

Configure a licença do New Relic:

```powershell
dotnet user-secrets set "Infra:NewRelic:LicenseKey" "<SUA_CHAVE_NEW_RELIC>" --project $web
```

A aplicação utiliza SQL Server LocalDB como configuração padrão de desenvolvimento.

Caso utilize outra instância do SQL Server, configure a connection string:

```powershell
dotnet user-secrets set "ConnectionStrings:SqlServerEF" "<SUA_CONNECTION_STRING>" --project $web
```

A chave de licença do AutoMapper pode ser configurada opcionalmente:

```powershell
dotnet user-secrets set "Apresentacao:AutoMapper:LicenseKey" "<SUA_CHAVE_AUTOMAPPER>" --project $web
```

Não inclua credenciais ou chaves privadas no repositório.

### 6. Instale a ferramenta Entity Framework Core

Caso ainda não possua a ferramenta `dotnet-ef`, instale a versão compatível com o projeto:

```powershell
dotnet tool install --global dotnet-ef --version 10.0.9
```

### 7. Prepare o banco de dados

A partir da raiz do repositório, aplique as migrations do Entity Framework Core:

```powershell
dotnet ef database update --project $infra --startup-project $web -- --environment Development
```

Esse procedimento prepara o esquema do banco de dados utilizando as migrations da aplicação.

### 8. Execute a aplicação

```powershell
dotnet run --project $web --no-build --launch-profile http
```

### 9. Fluxo inicial de utilização

Para explorar as funcionalidades com o banco de dados vazio, siga esta sequência:

1. Cadastre uma categoria.
2. Cadastre um curso.
3. Cadastre um instrutor.
4. Cadastre um aluno.
5. Crie uma turma vinculando o curso e o instrutor.
6. Acesse as matrículas da turma e matricule os alunos.
7. Acesse o curso para cadastrar e organizar seus módulos.

---

## ☁️ Produção e publicação

O projeto possui integração contínua e publicação automatizada por meio do GitHub Actions e Microsoft Azure.

O workflow está localizado em:

`.github/workflows/main_escola-de-cursos.yml`

### Processo de publicação

O workflow contempla três etapas principais:

| Etapa | Descrição |
|---|---|
| Build | Compilação da aplicação em Release e geração do pacote de publicação. |
| Banco de dados | Aplicação das migrations no Azure SQL Database. |
| Deploy | Publicação da aplicação no Azure App Service. |

### Serviços utilizados

| Serviço | Finalidade |
|---|---|
| GitHub Actions | Automação do processo de build e publicação. |
| Azure SQL Database | Armazenamento dos dados da aplicação. |
| Azure App Service | Hospedagem e execução da aplicação web. |
| Azure CLI | Automação das operações de publicação. |

O workflow é acionado por atualizações na branch `main` ou por execução manual.

As configurações sensíveis utilizadas na publicação são armazenadas nos GitHub Repository Secrets.

---

## 👩‍💻 Colaboradores

- Júlia Hartmann — [@JuliaaHartmann](https://github.com/JuliaaHartmann)
- Natália Bortoli Vieira — [@nataliavieirab](https://github.com/nataliavieirab)

**Projeto revisado pela [Academia do Programador](https://academiadoprogramador.com.br).**
