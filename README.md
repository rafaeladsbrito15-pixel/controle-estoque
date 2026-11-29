# 🍛 Baiana Jú
### Um sabor da Bahia, agora na palma da mão.

> Sistema de pedidos para um delivery de comida baiana, desenvolvido para simular o fluxo de pedidos, gerenciamento de cardápio, regras de negócio, cálculos e armazenamento de dados.

<p align="center">
  <img src="https://img.shields.io/badge/Projeto-Baiana%20J%C3%BA-orange?style=for-the-badge" alt="Baiana Jú"/>
  <img src="https://img.shields.io/badge/Node.js-24-green?style=for-the-badge&logo=node.js" alt="Node.js 24"/>
  <img src="https://img.shields.io/badge/PostgreSQL-16%2B-blue?style=for-the-badge&logo=postgresql" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=for-the-badge" alt="Em desenvolvimento"/>
</p>

---

## 📖 Sobre o projeto

A **Baiana Jú** é um sistema de delivery de comida baiana que busca organizar e simplificar o processo de pedidos, desde a escolha dos pratos até o processamento das informações e gerenciamento dos dados.

O projeto está sendo desenvolvido de forma colaborativa, utilizando práticas de organização, versionamento e desenvolvimento incremental por meio de Sprints.

A proposta é construir um sistema que respeite as regras de negócio de um delivery real, incluindo valores mínimos de compra, descontos, taxas de entrega, horários de funcionamento e formas de pagamento.

## 🎯 Objetivos

- Desenvolver um sistema de pedidos organizado e funcional.
- Aplicar conceitos de programação em JavaScript.
- Implementar regras de negócio e cálculos automatizados.
- Estruturar e utilizar um banco de dados relacional.
- Praticar Git e GitHub em um ambiente colaborativo.
- Utilizar metodologias ágeis para acompanhar o desenvolvimento.

---

## 🍽️ Regras de negócio

| Regra | Descrição |
|---|---|
| 🛒 Pedido mínimo | R$ 30,00 em itens, sem incluir a taxa de entrega. |
| 🎟️ Cupom promocional | `PRIMEIRA10`: 10% de desconto nos itens, somente na primeira compra. |
| 📍 Área de entrega | Entregas somente nos bairros atendidos pelo sistema, com taxas específicas. |
| 🕐 Funcionamento | Pedidos disponíveis das 11h às 22h. |
| 💰 Pagamento | Dinheiro ou Pix, na entrega. |

---

## ⚙️ Funcionalidades e desenvolvimento

O projeto vem sendo construído progressivamente, com funcionalidades desenvolvidas e aprimoradas ao longo das Sprints.

- [x] Estrutura inicial do cardápio.
- [x] Criação e montagem de pedidos utilizando classes.
- [x] Armazenamento de pedidos em arquivo JSON.
- [x] Listagem de pedidos armazenados.
- [x] Exportação de relatórios em CSV.
- [x] Testes manuais de persistência de pedidos.
- [x] Estrutura inicial do banco de dados PostgreSQL.
- [x] Desenvolvimento de cálculos em JavaScript.
- [x] Implementação das regras de cálculo.

<sub>As marcações representam entregas já realizadas conforme o desenvolvimento registrado. O status detalhado de cada Sprint está na seção abaixo.</sub>

---

## 📈 Evolução do projeto | Sprints

### 🟢 Sprint 1 — Cardápio no ar

<details>
<summary><strong>Ver detalhes da Sprint 1</strong></summary>

- **Status:** Concluída.
- **Scrum Master:** (nome).
- **Objetivo:** construir a estrutura inicial do projeto e disponibilizar a base do cardápio e da montagem de pedidos.

</details>

### 🔵 Sprint 2 — Lógica e Integração

<details>
<summary><strong>Ver detalhes da Sprint 2</strong></summary>

- **Status:** Em desenvolvimento.
- **Scrum Master:** (nome).
- **Objetivo:** desenvolver a lógica de cálculo, as regras de negócio e a estrutura de banco de dados do sistema.

#### Entregas

- Implementação dos cálculos em JavaScript.
- Desenvolvimento das regras de cálculo.
- Criação e estruturação do banco de dados PostgreSQL.
- Implementação de funcionalidades relacionadas ao processamento dos pedidos.

</details>

<sub>Novas Sprints serão adicionadas conforme a evolução do projeto.</sub>

---

## 🧰 Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="20"/> Node.js | Execução do JavaScript no ambiente de servidor. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="20"/> JavaScript | Lógica de programação, regras de negócio e cálculos. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="20"/> PostgreSQL | Banco de dados relacional. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="20"/> Git | Controle de versão. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="20"/> GitHub | Colaboração, versionamento e gerenciamento do projeto. |
| Day.js | Manipulação de datas e horários. |

---

## 🖥️ Instalação e execução

### Pré-requisitos

- Node.js 24.
- Git.

Para conferir a instalação do Node.js:

```bash
node -v
```

### 1. Clone o repositório

```bash
git clone <url-do-repositorio>
```

### 2. Acesse o diretório

```bash
cd delivery-baiano-e9
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Execute o projeto

| Comando | Função |
|---|---|
| `npm start` | Monta dois pedidos utilizando as classes. |
| `npm run dev` | Executa novamente a aplicação a cada alteração salva. |
| `npm test` | Verifica as regras e o cardápio. |
| `node src/pedido-agora.js` | Monta um pedido utilizando a hora atual. |

---

## 📦 Dependências

| Biblioteca | Versão | Finalidade | Licença |
|---|---|---|---|
| [Day.js](https://day.js.org/) | ^1.11.23 | Manipulação de datas e horários em português. | MIT |

---

## 🗂️ Armazenamento de pedidos

Os pedidos são armazenados em:

```text
data/pedidos.json
```

O arquivo não é versionado no Git, permitindo que cada máquina mantenha seus próprios dados.

### Operações disponíveis

**Salvar um pedido**

```bash
node src/salvar-pedido.js
```

Grava um novo pedido, utilizando o próximo número disponível.

**Listar pedidos**

```bash
node src/listar-pedidos.js
```

Exibe os pedidos armazenados.

**Exportar relatório**

```bash
node src/relatorios/exportarCsv.js
```

Gera um relatório CSV em `data/relatorio-pedidos.csv`, compatível com o Excel.

---

## 🗄️ Banco de dados | PostgreSQL

O projeto possui uma estrutura de banco de dados PostgreSQL, com scripts SQL para criação, inserção e consulta de dados.

### Arquivos

| Arquivo | Finalidade |
|---|---|
| `db/schema.sql` | Criação da estrutura do banco de dados. |
| `db/seed.sql` | Inserção dos dados iniciais. |
| `db/consultas.sql` | Consultas para verificar e manipular os dados. |

### 🧪 Teste online

É possível testar os scripts sem instalar o PostgreSQL localmente, utilizando o [DB Fiddle](https://db-fiddle.com/) com PostgreSQL 17.

1. Cole o conteúdo de `db/schema.sql` e, abaixo, `db/seed.sql` no painel Schema SQL.
2. Cole as consultas de `db/consultas.sql` no painel Query SQL.
3. Clique em Run.

### 💻 Configuração local

Requisitos: PostgreSQL 16 ou superior e pgAdmin 4.

1. No pgAdmin, acesse Databases > Create > Database.
2. Crie o banco de dados com o nome `delivery`.
3. Clique com o botão direito no banco `delivery` e abra o Query Tool.
4. Abra o arquivo `db/schema.sql` e execute com F5.
5. Abra o arquivo `db/seed.sql` e execute com F5.
6. Para conferir os dados, utilize `db/consultas.sql`, executando uma consulta por vez.

Para recomeçar do zero, execute novamente `schema.sql` e `seed.sql`.

### Utilizando o psql (SQL Shell — Windows)

```sql
\c delivery
\i 'D:/projetos/delivery-baiano-eN/db/schema.sql'
\i 'D:/projetos/delivery-baiano-eN/db/seed.sql'
```

---

## 🧪 Testes manuais | Aula 14

| # | Teste realizado | Resultado esperado | Status |
|---|---|---|---|
| 1 | Apagar a pasta `data` e executar `node src/listar-pedidos.js`. | 0 pedido(s) no arquivo. | ✅ Aprovado |
| 2 | Executar `node src/salvar-pedido.js`. | Pedido 1 gravado: 3 pratos, R$ 114,00. | ✅ Aprovado |
| 3 | Executar `node src/salvar-pedido.js` novamente. | Pedido 2 gravado. | ✅ Aprovado |
| 4 | Fechar o terminal, abrir outro e executar `node src/listar-pedidos.js`. | 2 pedido(s) no arquivo, #1 e #2. | ✅ Aprovado |
| 5 | Buscar o pedido 99. | O pedido 99 não existe. | ✅ Aprovado |

---

## 🔐 Segurança das dependências

Verificação realizada utilizando o npm audit.

- **Data:** 17/11/2026.
- **Resultado:** `found 0 vulnerabilities`.

---

## 🤝 Contribuição

O desenvolvimento é realizado de forma colaborativa, utilizando branches, commits padronizados e Pull Requests.

### Fluxo de contribuição

**1. Atualize a main**

```bash
git switch main
git pull
```

**2. Crie sua branch**

```bash
git switch -c feat/nome-curto
```

Para correções:

```bash
git switch -c fix/nome-curto
```

**3. Faça commits padronizados**

```bash
git commit -m "feat: descrição da funcionalidade"
```

Tipos de commit utilizados:

| Tipo | Aplicação |
|---|---|
| `feat` | Novas funcionalidades. |
| `fix` | Correções. |
| `docs` | Documentação. |
| `refactor` | Reestruturação de código. |
| `test` | Testes. |
| `chore` | Tarefas de manutenção. |

**4. Envie a branch**

```bash
git push -u origin feat/nome-curto
```

**5. Abra um Pull Request**

Solicite a revisão de um colega.

**6. Após a aprovação**

Realize o merge e exclua a branch.

---

## 👥 Equipe de desenvolvimento

| Integrante | GitHub |
|---|---|
| (nome) | (usuário) |
| (nome) | (usuário) |
| (nome) | (usuário) |

---

<p align="center">
  <strong>Baiana Jú 🍛</strong><br/>
  <sub>Desenvolvido com dedicação, colaboração e um toque de sabor baiano.</sub>
</p>
