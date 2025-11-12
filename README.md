# 🚀 LoobTechChallenges

![banner](https://img.shields.io/badge/LoobTech-Challenges-blue)

Bem-vindo ao LoobTechChallenges — uma coleção de desafios práticos de desenvolvimento de software pensada para levar você do iniciante ao avançado.

<!-- > Observação: os 10 primeiros exercícios (Fase 1) são exclusivamente de desenvolvimento de software, organizados do nível iniciante aao vançado. -->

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


## 📚 Fase 1 — 15 exercícios de Desenvolvimento de Software (iniciante → avançado)
> Observação: Todos os exercícios devem fornecer API REST com endpoints CRUD básicos para permitir o consumo para outras Apps(Web, Mobile ou DeskTop).

1. � Exercício 01 — Todo App (Iniciante/Intermediário)
   - Implemente um Todo App para gerenciamento de tarefas frequentes. Forneça exemplos de chamadas e testes de integração simples.
   - Observação para iniciantes: defina claramente os contratos (ex.: OpenAPI/Swagger), escreva testes de integração para os endpoints e documente como rodar a API localmente. Use Git e abra uma PR para revisão.

1. � Exercício 02 — Weather App (Iniciante/Intermediário)
   - Implemente uma App que pega informações do clima a tempo real e exiba-a para os usuários. 
   - Observação para iniciantes: defina claramente os contratos (ex.: OpenAPI/Swagger), escreva testes de integração para os endpoints e documente como rodar a API localmente. Use Git e abra uma PR para revisão.

3. � Exercício 03 — Coin conversor (Iniciante/Intermediário)
   - Implemente uma App que pega informações de par de moedas a tempo real e exiba-a para os usuários.
   - Que fornrça a converção da uma moeda para outra; 
   - Observação para iniciantes: defina claramente os contratos (ex.: OpenAPI/Swagger), escreva testes de integração para os endpoints e documente como rodar a API localmente. Use Git e abra uma PR para revisão.

4. 🟡 Exercício 04 — Turism Blog App (Intermediário)
   - Crie uma aplicação full-stack simples (backend + frontend minimalista) para gerenciar fornecer informações sobre lugares turísticos mais visitados e os que carecem de divulgação. Priorize rotas REST, persistência (SQLite/Postgres) e uma UI funcional.
   - Observação para iniciantes: separe responsabilidades (API vs UI), mantenha componentes testáveis, e documente os passos de setup para frontend e backend.

5. 🟡 Exercício 05 — QR create and reader App (Intermediário)
   - Desenvolva uma aplicação que cria códigos QRs apartir de informações fornecidas, encapsular essas informações dentro do código QR.
   - Implemente a funcionalidade de extração de informações apartir de um código QR fornecido (código esse que tenha sido gerado pela mesma aplicação).
   - Observação para iniciantes: comece com testes pequenos (unitários) para garantir o bom funcionamento da aplicação.

6. 🟡 Exercício 06 — Testes e Qualidade de Código (Intermediário)
   - Adicione cobertura de testes (unit/integration), linters e um arquivo de CI básico que execute os testes em PRs.
   - Observação para iniciantes: comece com testes pequenos (unitários) e configure um linter; treine o fluxo de abrir PRs e corrigir conforme feedback do pipeline.

7. 🟡 Exercício 07 — Art digital Gallery (Intermediário)
   - Desenvolva uma aplicação que simule uma galeria de arte e que sirva como ponto de venda das obras de arte;
   - Implemente as seguintes funcionalidades:
      - Add peça de arte por coleção ou independente;
      - Categorizar arte e permitir diferentes tipo de artes, como plásticas, retratos, realistas e etc;
      - Exibição normal(diária) de peças ou coleções de arte;
      - Criar e marcar evento de arte;
      - Exibição de peças em eventos marcados;
      - Venda e Compra de peça(s) de arte, para proporcionar renda aos fazedores de arte;

8. 🔵 Exercício 08 — Auth & Segurança (Intermediário/Avançado)
   - Implemente autenticação (JWT/OAuth básico), autorização por roles e proteja endpoints sensíveis. Documente possíveis vulnerabilidades e mitigação.

9. 🔵 Exercício 09 — Tech E-comerce app (Intermediário/Avançado)
   - Desenvolva um e-comerce de vendas de produtos tecnologico, como hardwares (IOT) e não só.
   - Implemente autenticação (JWT/OAuth básico), autorização por roles e proteja endpoints sensíveis. 
   - Implemente as seguintes funcionalidades:
      - Add, Edit, Remove e Listar produtos;
      - Categorizar produtos;
      - Add, Edit, View, Remove e partilha de carrinho de compra;
      - Fazer, devolver compra;
      - Add e Increment Fundos na plataforma;
      - Linha de suporte ao cliente.

10. 🔵 Exercício 10 — Music Streaming App(Avançado)
      - Desenvolva uma aplicação de Streaming de músicas antigas, nostálgicas. Só deve conter músicas antigas que tenham no mínimo 10 anos de existência. 
      - Implemente autenticação (JWT/OAuth básico), autorização por roles e proteja endpoints sensíveis.
      - Implemente as seguintes funcionalidades:

11. 🔵 Exercício 11 — Dockerização e CI/CD (Avançado)
      - Dockerize a aplicação, escreva um pipeline de CI (ex.: GitHub Actions) que rode testes e construa uma imagem; inclua instruções para deploy local com Docker Compose.

12. 🔵 Exercício 12 — Performance e Escalabilidade (Avançado)
      - Faça profiling da aplicação, identifique gargalos e implemente melhorias (cache, queries otimizadas, pooling). Inclua métricas antes/depois.

13. ⚫ Exercício 13 — Arquitetura baseada em Serviços (Avançado)
      - Refatore parte da aplicação para um design orientado a serviços (microservice ou modularização), usando mensageria simples (RabbitMQ/Kafka) ou chamadas inter-serviço.

14. ⚫ Exercício 14 — Projeto Capstone (Avançado)
      - Entregue um projeto completo integrando boas práticas: testes, CI/CD, containerização, observability (logs/metrics) e documentação de arquitetura. Deve ser reproduzível a partir do README.

15. ⚫ Exercício 15 — Ango Trip App (Avançado)
      - Desenvolva uma aplicação para promover o turísmo digital e que contrinbua na expansão e no desenvolvimento do turísmo na sua integra.
      - Implemente as seguintes funcionalidades:
         - Add pontos com potencial turístico, sua localização geográfica;
         - Criar uma versão virtual dos pontos turísticos;
         - Tradutor da língua detectada pelo sistema para o português e umbundo;
         - Guias Turísticos Virtuais;
         - Exploração Turística Virtual;
      - Entregue um projeto completo integrando boas práticas: testes, CI/CD, containerização, observability (logs/metrics) e documentação de arquitetura. Deve ser reproduzível a partir do README.

---

## 🛠️ Como organizar sua entrega

- Estrutura recomendada: `desafios/desafio-01/` com `README.md`, código, `requirements.txt`/`package.json`, e instruções de execução.
- Use uma branch por desafio: `feature/desafio-01`.
- Inclua um pequeno checklist no README do desafio com critérios de aceitação.

<!-- ## ✅ Sugestões visuais (posso aplicar)

- Adicionar thumbnails por desafio em `assets/` (screenshots, diagramas).  
- Gerar badges com status do desafio (ex.: tests passing) via GitHub Actions.  
- Incluir GIFs curtos demonstrando a aplicação em ação. -->

   <!-- ## 📎 Próximos passos (posso implementar)

   1. Criar templates iniciais para 1–3 desafios (README, checklist, sample code).  
   2. Adicionar uma pasta `assets/` com imagens/placeholder para cada desafio.  
   3. Adicionar um workflow básico de GitHub Actions que rode testes.

   Diga quais 1–3 desafios quer que eu gere templates primeiro — eu crio as pastas, README iniciais e arquivos mínimos (requirements/template). 

   --- -->

Licença: consulte o arquivo `LICENSE`.
