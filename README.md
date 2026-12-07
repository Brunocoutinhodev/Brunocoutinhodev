# Olá, eu sou o Bruno Coutinho 👋

Desenvolvedor Backend focado em **Java & Spring Boot**, com interesse em **arquitetura de sistemas, APIs REST, persistência de dados e automação quantitativa para o mercado financeiro**.

Atualmente concentro meus esforços no desenvolvimento e evolução de uma infraestrutura proprietária de negociação automatizada de ponta a ponta — integrando processamento de mercado em tempo real, motor de decisão desacoplado, telemetria e gestão de risco.

---

### 🛠️ Stack & Ferramentas

* **Backend:** Java 21, Spring Boot 3, Spring Web (REST APIs), Spring Data JPA / Hibernate, Lombok, Maven
* **Banco de Dados & Dados:** PostgreSQL, exportação e auditoria analítica em CSV
* **Integração & Mercado Financeiro:** MetaTrader 5 (MQL5), comunicação HTTP/JSON bidirecional de baixa latência
* **Infraestrutura & Versionamento:** Git, GitHub, empacotamento `.jar` e deploy em ambiente Windows Server / VPS

---

### 🚀 Projeto em Destaque — Sniper Quant *(Repositório Privado)*

Sistema backend desenvolvido em **Java 21 + Spring Boot 3** que atua como o motor de decisão quantitativo de um Expert Advisor para **MetaTrader 5** (mercado de commodities / `XAUUSD`).

> *Por questões de propriedade intelectual, o código-fonte e as regras proprietárias de negociação permanecem em repositório privado. A arquitetura e trechos estruturais podem ser apresentados em entrevistas técnicas.*

**Principais desafios de engenharia resolvidos:**
* **Desacoplamento arquitetural:** Retirada da carga analítica do MQL5 para um servidor Spring Boot estruturado em camadas, facilitando manutenção, testes e evolução contínua.
* **Ponte bidirecional em tempo real:** API REST HTTP (`/api/mtf-candles`) recebendo fechamentos de velas continuamente e devolvendo comandos de execução e controle de estado em JSON.
* **Processamento multitemporal concorrente:** Motor capaz de avaliar múltiplos timeframes em paralelo com controle de estado por sessão, trava global de exposição e sincronização segura de ciclos.
* **Telemetria e auditoria quantitativa:** Persistência estruturada em PostgreSQL e geração automatizada de relatórios CSV para validação estatística (*backtest vs. conta Demo*), controle de *slippage*, *drawdown* e custos reais de execução.
* **Pronto para operação contínua:** Build enxuto via Maven (`.jar` com controle de heap JVM) projetado para execução 24/5 em VPS ao lado do terminal de negociação.

---

### 📊 Atividade no GitHub

Grande parte do meu desenvolvimento atual ocorre em repositórios privados ligados à arquitetura do projeto acima — as contribuições exibidas no gráfico abaixo refletem essa rotina contínua de commits.

---

### 📫 Contato

* **LinkedIn:** [linkedin.com/in/seu-perfil](https://linkedin.com/in/[seu-linkedin])
* **E-mail:** [seu-email@exemplo.com](mailto:[seu-email@exemplo.com])
