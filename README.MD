## FORMULA 1 API (Node + Fastify)

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js"/>
  <img src="https://img.shields.io/badge/TypeScript-5.4+-3178C6?style=for-the-badge&logo=typescript"/>
  <img src="https://img.shields.io/badge/Fastify-4.x-000000?style=for-the-badge&logo=fastify"/>
  <img src="https://img.shields.io/badge/TSX-4.7+-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/TSUP-8.0+-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/REST_API-100000?style=for-the-badge"/>
</p>

<div align="center">
  <b>🇧🇷 Português | <a href="#english-version">🇺🇸 English below</a></b>
</div>

---

## 📑 Sumário | Table of Contents
- [Sobre o Projeto | About](#sobre-o-projeto--about)
- [Funcionalidades | Features](#funcionalidades--features)
- [Tecnologias | Technologies](#tecnologias--technologies)
- [Estrutura | Structure](#estrutura--structure)
- [Configuração | Configuration](#configuração--configuration)
- [Instalação e Execução | Setup & Run](#instalação-e-execução--setup--run)
- [Endpoints da API | API Endpoints](#endpoints-da-api--api-endpoints)
- [Autor | Author](#autor--author)

---

## Sobre o Projeto | About

**PT-BR:**
> Formula 1 API é uma API REST simples desenvolvida em Node.js com TypeScript e Fastify. Ela fornece endpoints para consultar equipes da F1, pilotos e detalhes de um piloto específico. É ideal para estudos e prototipagem de APIs rápidas com Fastify.

**EN:**
> Formula 1 API is a simple REST API built with Node.js, TypeScript, and Fastify. It exposes endpoints to fetch F1 teams, drivers, and details of a specific driver. Great for learning and prototyping fast APIs with Fastify.

---

## 🚀 Funcionalidades | Features

**PT-BR:**
- **Listar equipes**: `GET /teams` retorna todas as equipes cadastradas
- **Listar pilotos**: `GET /drivers` retorna todos os pilotos cadastrados
- **Buscar piloto por ID**: `GET /drivers/:id` retorna detalhes de um piloto
- **CORS habilitado**: Configuração de CORS liberado para desenvolvimento
- **Resposta JSON**: Retornos padronizados com status HTTP adequados

**EN:**
- **List teams**: `GET /teams` returns all registered teams
- **List drivers**: `GET /drivers` returns all registered drivers
- **Get driver by ID**: `GET /drivers/:id` returns a driver's details
- **CORS enabled**: Open CORS configuration for development
- **JSON Response**: Standardized responses with proper HTTP status codes

---

## 🚀 Tecnologias | Technologies

**PT-BR:**
- **Node.js 18+**: Runtime JavaScript
- **TypeScript 5.4+**: Tipagem estática
- **Fastify 4.x**: Framework web performático
- **@fastify/cors**: Plugin de CORS
- **TSX 4.7+**: Execução TS com hot reload
- **TSUP 8.0+**: Bundler para build

**EN:**
- **Node.js 18+**: JavaScript runtime
- **TypeScript 5.4+**: Static typing
- **Fastify 4.x**: High-performance web framework
- **@fastify/cors**: CORS plugin
- **TSX 4.7+**: TS runner with hot reload
- **TSUP 8.0+**: Bundler for builds

---

## 🗂️ Estrutura | Structure
```
node-formula-1/
├── src/
│   └── server.ts
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

---

## ⚙️ Configuração | Configuration

**PT-BR:**
- Não requer `.env` por padrão. O servidor inicia na porta `3333` (veja `src/server.ts`).

**EN:**
- No `.env` required by default. The server starts at port `3333` (see `src/server.ts`).

---

## ⚙️ Instalação e Execução | Setup & Run

**PT-BR:**
1. **Pré-requisitos:** Node.js 18+ e npm
2. **Instale as dependências:**
   ```bash
   npm install
   ```
3. **Execute em desenvolvimento:**
   ```bash
   npm run start:dev
   ```
4. **Executar com hot reload (watch):**
   ```bash
   npm run start:watch
   ```
5. **Gerar build (tsup):**
   ```bash
   npm run dist
   ```
6. **Subir build (script existente):**
   ```bash
   npm run start:dist
   ```

**EN:**
1. **Prerequisites:** Node.js 18+ and npm
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Run in development:**
   ```bash
   npm run start:dev
   ```
4. **Run with hot reload (watch):**
   ```bash
   npm run start:watch
   ```
5. **Generate build (tsup):**
   ```bash
   npm run dist
   ```
6. **Start built app (existing script):**
   ```bash
   npm run start:dist
   ```

---

## 📡 Endpoints da API | API Endpoints

Base URL: `http://localhost:3333`

**PT-BR:**
- `GET /teams` — Lista todas as equipes
- `GET /drivers` — Lista todos os pilotos
- `GET /drivers/:id` — Retorna os detalhes de um piloto pelo ID

**Exemplos (curl):**
```bash
curl http://localhost:3333/teams
curl http://localhost:3333/drivers
curl http://localhost:3333/drivers/1
```

**Exemplos de resposta:**

- `GET /teams` (200):
```json
{
  "teams": [
    { "id": 1, "name": "McLaren", "base": "Woking, United Kingdom" }
  ]
}
```

- `GET /drivers` (200):
```json
{
  "drivers": [
    { "id": 1, "name": "Max Verstappen", "team": "Red Bull Racing" }
  ]
}
```

- `GET /drivers/:id` (404):
```json
{ "message": "Driver Not Found" }
```

**EN:**
- `GET /teams` — Lists all teams
- `GET /drivers` — Lists all drivers
- `GET /drivers/:id` — Returns a driver's details by ID

**Examples (curl):**
```bash
curl http://localhost:3333/teams
curl http://localhost:3333/drivers
curl http://localhost:3333/drivers/1
```

**Response examples:**

- `GET /teams` (200):
```json
{
  "teams": [
    { "id": 1, "name": "McLaren", "base": "Woking, United Kingdom" }
  ]
}
```

- `GET /drivers` (200):
```json
{
  "drivers": [
    { "id": 1, "name": "Max Verstappen", "team": "Red Bull Racing" }
  ]
}
```

- `GET /drivers/:id` (404):
```json
{ "message": "Driver Not Found" }
```

---

## 👨‍💻 Autor | Author

**PT-BR:**

<div align="center">

**Rodolfo M. F. Abreu**  
Desenvolvedor de software apaixonado por tecnologia, aprendizado contínuo e boas práticas de programação. Sempre em busca de novos desafios e oportunidades para colaborar em projetos inovadores.

[![GitHub](https://img.shields.io/badge/GitHub-rodolfomfabreu-black?style=for-the-badge&logo=github)](https://github.com/salamandery)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rodolfo%20Abreu-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/rodolfo-marques-ferreira-de-abreu/)

Sinta-se à vontade para entrar em contato para dúvidas, sugestões ou colaborações!

</div>

**EN:**

<div align="center">

**Rodolfo M. F. Abreu**  
Software developer passionate about technology, continuous learning, and best programming practices. Always looking for new challenges and opportunities to collaborate on innovative projects.

[![GitHub](https://img.shields.io/badge/GitHub-rodolfomfabreu-black?style=for-the-badge&logo=github)](https://github.com/salamandery)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rodolfo%20Abreu-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/rodolfo-marques-ferreira-de-abreu/)

Feel free to get in touch for questions, suggestions, or collaborations!

</div>

---

<div align="center">
  <b>Feito com 💙 para estudos de Node.js, TypeScript, Fastify e APIs REST.<br/>
  Made with 💙 for Node.js, TypeScript, Fastify and REST APIs studies.</b>
</div>

---

<div align="center" id="english-version">
  <b>🇺🇸 English version above | <a href="#top">🇧🇷 Versão em português acima</a></b>
</div>