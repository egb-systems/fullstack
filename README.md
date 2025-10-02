# Desafio de Desenvolvimento Full Stack

Bem-vindo(a) ao Desafio de Desenvolvimento Full Stack!

Este desafio visa avaliar suas habilidades em **Desenvolvimento Backend (Node.js/TypeScript)** e **Desenvolvimento Frontend (Web)**, focando em estrutura de código, clean code, e implementação de funcionalidades CRUD básicas (Criação e Listagem) com um banco de dados relacional.

---

## 🚀 O Desafio

O objetivo é criar um sistema simples para **registro e listagem de infrações de trânsito**, onde cada infração está vinculada a um contrato.

### 💾 Modelagem de Dados

O sistema deve trabalhar com duas entidades principais em um banco de dados relacional:

1.  **Contrato (`Contract`)**
    * `id`: Sequencial (Chave Primária)
    * `name`: `string` (Ex: 'Engebras')
    * `createdAt`: Timestamp
    * `updatedAt`: Timestamp

2.  **Infração de Trânsito (`TrafficViolation`)**
    * `id`: Sequencial (Chave Primária)
    * `contractId`: Chave Estrangeira (`FK`) para a tabela `Contract`
    * `speed`: Velocidade registrada na infração
    * `address`: Endereço onde a infração foi registrada
    * `createdAt`: Timestamp
    * `updatedAt`: Timestamp

### ⚙️ Requisitos Funcionais

O sistema deve suportar as seguintes operações através de uma API e interface de usuário:

| Funcionalidade | Backend (API) | Frontend (Interface) |
| :--- | :--- | :--- |
| **Registro de Infração** | Rota **`POST`** para criar uma nova infração. | Formulário para input de dados, incluindo a **seleção do Contrato** ao qual a infração pertence. |
| **Listagem de Infrações** | Rota **`GET`** para listar todas as infrações registradas. | Exibição da lista de infrações (pode ser em formato de **Card**, **Tabela** ou o que você considerar visualmente mais claro). |

---

## 💻 Stack Tecnológica

### Backend

* **Linguagem/Runtime:** Node.js (versão **20 ou superior**)
* **Linguagem de Tipagem:** **TypeScript**
* **Banco de Dados:** Relacional (Fica a seu critério, exemplos: PostgreSQL, MySQL, SQLite, etc.)

### Frontend

* **Tecnologia:** Fica a seu critério.
* **Estrutura:** Deve incluir a criação de *services* e outros componentes necessários para consumir a API.

---

## ✅ O que será avaliado

A avaliação será focada na qualidade e na aderência às boas práticas de desenvolvimento.

### Critérios Essenciais

| Categoria | Backend | Frontend |
| :--- | :--- | :--- |
| **Estrutura** | Organização da **Estrutura de Pastas** (ex: separação de controllers, services, repositories, models). | Organização da **Estrutura de Pastas** (ex: separação de components, services, pages). |
| **Qualidade do Código** | Aplicação de **Clean Code** e boas práticas de tipagem com **TypeScript**. | Aplicação de **Clean Code** (legibilidade, clareza, modularidade). |
| **Funcionalidade** | Implementação correta das rotas **`POST`** e **`GET (List)`** com o banco de dados. | Formulário funcional e tela de listagem clara e informativa. |

### Nice to Have (Diferenciais)

Estes itens **não** são obrigatórios, mas demonstram um nível avançado de conhecimento e serão considerados um forte diferencial.

* **Testes Unitários:** Implementação de testes para as principais regras de negócio ou serviços.
* **Transação (Transaction):** Utilização de transações de banco de dados onde for aplicável.
* **Framework Frontend Específico:** Uso do **Angular** para o desenvolvimento do Frontend.
* **Dockerização:** Arquivos `Dockerfile` e `docker-compose.yml` para facilitar a execução do projeto.
* **Documentação Adicional:** Documentação da API (ex: com Swagger) ou instruções detalhadas de como rodar o projeto.

---

## 📄 Entrega

Por favor, envie o resultado do seu desafio em um **repositório Git público** (GitHub, GitLab, etc.), garantindo que o `README.md` na raiz do projeto contenha:

1.  **Instruções claras** de como clonar, instalar dependências e rodar a aplicação (Backend e Frontend).
2.  **Tecnologias** utilizadas em cada parte.
3.  Quaisquer **decisões importantes** de arquitetura ou design que você tenha tomado.