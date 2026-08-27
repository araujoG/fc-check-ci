# CI SonarCloud Challenge

Este é um projeto simples em Node.js que implementa uma calculadora básica e serve como demonstração de uma pipeline de Integração Contínua (CI) utilizando **GitHub Actions** integrada com o **SonarCloud** para análise de qualidade e cobertura de código.

## 📋 Funcionalidades

A calculadora (`src/calculator.js`) possui as seguintes operações matemáticas:
- **Soma** (`add`)
- **Subtração** (`subtract`)
- **Multiplicação** (`multiply`)
- **Divisão** (`divide`) — com validação para impedir divisão por zero.

---

## 🛠️ Tecnologias Utilizadas

- **Node.js** (Ambiente de execução)
- **Jest** (Framework de testes unitários e cobertura)
- **GitHub Actions** (Automação da pipeline de CI)
- **SonarCloud** (Análise de qualidade de código, segurança e cobertura)

---

## 📂 Estrutura do Projeto

```text
├── .github/
│   └── workflows/
│       └── ci.yaml           # Configuração do GitHub Actions
├── src/
│   ├── calculator.js         # Lógica da calculadora
│   └── index.js              # Ponto de entrada (demonstração de uso)
├── tests/
│   └── calculator.test.js    # Testes unitários com Jest
├── package.json              # Configurações de dependências e scripts do Node.js
└── sonar-project.properties  # Configuração de integração com o SonarCloud
```

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
Você precisará ter o [Node.js](https://nodejs.org/) instalado em sua máquina (versão recomendada: >= 18 ou 20).

### 1. Instalar as dependências
Clone o repositório e execute o seguinte comando no terminal para instalar as dependências de desenvolvimento (como o Jest):
```bash
npm install
```

### 2. Rodar a aplicação
Para rodar o ponto de entrada da aplicação e ver a calculadora em ação:
```bash
npm start
```

### 3. Executar os testes unitários e cobertura
Para rodar os testes unitários e gerar o relatório de cobertura de código (que será salvo na pasta `/coverage`):
```bash
npm test
```

---

## 🔄 Pipeline de Integração Contínua (CI)

A pipeline está configurada via GitHub Actions no arquivo [`.github/workflows/ci.yaml`](file:///c:/Users/garau/fc-check-ci/.github/workflows/ci.yaml) e realiza os seguintes passos automaticamente a cada evento de trigger:

1. **Trigger**:
   - Evento de `push` nas branches `main` e `develop`.
   - Evento de `pull_request` apontando para a branch `main`.
2. **Setup**:
   - Baixa o código do repositório (`actions/checkout@v4`).
   - Configura a versão `20` do Node.js.
3. **Instalação e Testes**:
   - Instala as dependências (`npm install`).
   - Executa os testes gerando o relatório de cobertura (`npm test`).
4. **Análise do SonarCloud**:
   - Envia o relatório de cobertura (`coverage/lcov.info`) e os arquivos-fonte para análise estática e segurança do SonarCloud.

---

## ☁️ Configuração do SonarCloud

O arquivo [`sonar-project.properties`](file:///c:/Users/garau/fc-check-ci/sonar-project.properties) configura a integração:
- **Organização e Chave do Projeto**: Configurados sob as propriedades `sonar.organization` e `sonar.projectKey`.
- **Análise de Cobertura**: Aponta para o relatório gerado pelo Jest em `coverage/lcov.info`.
- **Exclusões**: Ignora pastas como `node_modules` e `coverage`.

Para que a pipeline funcione no GitHub Actions, é necessário configurar o segredo `SONAR_TOKEN` nas configurações de Secrets do repositório no GitHub.
