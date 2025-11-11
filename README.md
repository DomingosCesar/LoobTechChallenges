# 🚀 LoobTechChallenges

![banner](https://img.shields.io/badge/LoobTech-Challenges-blue)

Bem-vindo ao LoobTechChallenges — uma coleção de desafios práticos de desenvolvimento de software pensada para levar você do iniciante ao avançado.

> Observação: os 10 primeiros exercícios (Fase 1) são exclusivamente de desenvolvimento de software, organizados do nível iniciante ao avançado.

---

## ✨ Visual e badges

![license](https://img.shields.io/badge/license-MIT-green)
![tasks](https://img.shields.io/badge/fase-1-brightgreen)

Use emojis e badges como auxílio visual; se preferir, posso adicionar um banner customizado (local) ou imagens de exemplo por desafio.

## 🎯 Objetivo

Fornecer desafios claros, replicáveis e com critérios de avaliação para praticar boas práticas de engenharia de software: código limpo, testes, documentação e entrega reprodutível.

Para iniciantes que já desenvolvem softwares: cada exercício da Fase 1 deve ser usado como um caso prático para aplicar princípios de engenharia de software. Isso inclui, quando aplicável:

- Levantamento mínimo de requisitos (o que o problema precisa resolver).
- Design simples (estrutura de pastas, modularização, contratos de API).
- Controle de versão com Git (commits claros, uso de branches, Pull Requests).
- Testes automatizados (unitários e, quando possível, integração).
- Documentação mínima e instruções de execução (README, exemplos de chamadas).
- Código revisado (use PRs e comentários para aprender com feedback).
- Integração contínua básica (executar testes na pipeline).

A ideia é que iniciantes pratiquem não só a construção funcional, mas também a engenharia que torna o software sustentável e colaborativo.


## 10 projects for Loob Tech Challenges:
```
    - Todo App;
    - Weather App;
    - Blog App;
    - QR create and reader App;
    - Coin conversor with real-time data;
    - Art digital Gallery;
    - IA&ML repository App;
    - Music Streaming App;
    - Tech E-comerce app;
    - Ango Trip App.
```

## 📚 Fase 1 — 8 exercícios de Desenvolvimento de Software (iniciante → avançado)

1. � Exercício 01 — API REST Simples (Iniciante/Intermediário)
   - Implemente uma API REST com endpoints CRUD básicos (ex.: gerenciamento de contatos). Forneça exemplos de chamadas e testes de integração simples.
   - Observação para iniciantes: defina claramente os contratos (ex.: OpenAPI/Swagger), escreva testes de integração para os endpoints e documente como rodar a API localmente. Use Git e abra uma PR para revisão.

2. 🟡 Exercício 02 — Aplicação Web CRUD (Intermediário)
   - Crie uma aplicação full-stack simples (backend + frontend minimalista) para gerenciar tarefas. Priorize rotas REST, persistência (SQLite/Postgres) e uma UI funcional.
   - Observação para iniciantes: separe responsabilidades (API vs UI), mantenha componentes testáveis, e documente os passos de setup para frontend e backend.

3. 🟡 Exercício 03 — Testes e Qualidade de Código (Intermediário)
   - Adicione cobertura de testes (unit/integration), linters e um arquivo de CI básico que execute os testes em PRs.
   - Observação para iniciantes: comece com testes pequenos (unitários) e configure um linter; treine o fluxo de abrir PRs e corrigir conforme feedback do pipeline.

4. 🔵 Exercício 04 — Auth & Segurança (Intermediário/Avançado)
   - Implemente autenticação (JWT/OAuth básico), autorização por roles e proteja endpoints sensíveis. Documente possíveis vulnerabilidades e mitigação.

5. 🔵 Exercício 05 — Dockerização e CI/CD (Avançado)
   - Dockerize a aplicação, escreva um pipeline de CI (ex.: GitHub Actions) que rode testes e construa uma imagem; inclua instruções para deploy local com Docker Compose.

6. 🔵 Exercício 06 — Performance e Escalabilidade (Avançado)
   - Faça profiling da aplicação, identifique gargalos e implemente melhorias (cache, queries otimizadas, pooling). Inclua métricas antes/depois.

7. ⚫ Exercício 07 — Arquitetura baseada em Serviços (Avançado)
   - Refatore parte da aplicação para um design orientado a serviços (microservice ou modularização), usando mensageria simples (RabbitMQ/Kafka) ou chamadas inter-serviço.

8. ⚫ Exercício 08 — Projeto Capstone (Avançado)
    - Entregue um projeto completo integrando boas práticas: testes, CI/CD, containerização, observability (logs/metrics) e documentação de arquitetura. Deve ser reproduzível a partir do README.

---

## 🛠️ Como organizar sua entrega

- Estrutura recomendada: `desafios/desafio-01/` com `README.md`, código, `requirements.txt`/`package.json`, e instruções de execução.
- Use uma branch por desafio: `feature/desafio-01`.
- Inclua um pequeno checklist no README do desafio com critérios de aceitação.

## ✅ Sugestões visuais (posso aplicar)

- Adicionar thumbnails por desafio em `assets/` (screenshots, diagramas).  
- Gerar badges com status do desafio (ex.: tests passing) via GitHub Actions.  
- Incluir GIFs curtos demonstrando a aplicação em ação.

## 📎 Próximos passos (posso implementar)

1. Criar templates iniciais para 1–3 desafios (README, checklist, sample code).  
2. Adicionar uma pasta `assets/` com imagens/placeholder para cada desafio.  
3. Adicionar um workflow básico de GitHub Actions que rode testes.

Diga quais 1–3 desafios quer que eu gere templates primeiro — eu crio as pastas, README iniciais e arquivos mínimos (requirements/template). 

---

Licença: consulte o arquivo `LICENSE`.
