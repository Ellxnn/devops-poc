# DevOps PoC - API Health Check

## Descrição

Este projeto foi desenvolvido como Prova de Conceito (PoC) para a disciplina de DevOps.

A aplicação consiste em uma API simples desenvolvida em Node.js utilizando Express, contendo uma rota de verificação de saúde da aplicação (`/health`).

O objetivo principal é demonstrar a implementação de uma esteira de CI/CD automatizada, contemplando:

* Testes automatizados
* Build de imagem Docker
* Deploy automático em ambiente de nuvem
* Integração contínua com GitHub Actions

---

## Tecnologias Utilizadas

* Node.js
* Express
* Jest
* Supertest
* Docker
* GitHub Actions
* Render

---

## Estrutura do Projeto

```text
devops-poc/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── src/
│   ├── app.js
│   └── server.js
│
├── tests/
│   └── health.test.js
│
├── Dockerfile
├── package.json
├── package-lock.json
└── README.md
```

---

## Executando Localmente

### Instalar dependências

```bash
npm install
```

### Iniciar aplicação

```bash
npm start
```

A aplicação ficará disponível em:

```text
http://localhost:3000
```

---

## Endpoint Disponível

### Health Check

```http
GET /health
```

Resposta:

```json
{
  "status": "ok"
}
```

---

## Executando os Testes

```bash
npm test
```

---

## Executando com Docker

### Build da imagem

```bash
docker build -t devops-poc .
```

### Executar container

```bash
docker run -p 3000:3000 devops-poc
```

---

## Pipeline CI/CD

A esteira de integração e entrega contínua é executada automaticamente a cada push para a branch `main`.

Fluxo:

1. Execução dos testes automatizados
2. Build da imagem Docker
3. Deploy automático no Render

---

## Aplicação em Produção

URL da aplicação:

https://devops-poc-akd1.onrender.com

Health Check:

https://devops-poc-akd1.onrender.com/health

---

## Autor

Projeto desenvolvido para a disciplina de DevOps.
