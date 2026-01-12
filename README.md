# Padrões Táticos de DDD - Gestão de Pedidos para E-commerce

Projeto educacional em NestJS que demonstra os **padrões táticos de Domain-Driven Design** através de um fluxo de gerenciamento de pedidos de e-commerce.

**Domínio de Negócio:** Sistema de gerenciamento de pedidos de e-commerce cobrindo todo o fluxo desde a criação do carrinho de compras até o processamento de pagamentos e cumprimento do pedido.

## Jornada de Aprendizado

### Aula 1: Iniciando com Padrões Táticos

**Conceitos Centrais:** Agregados, Objetos-Valor, Entidades, Repositório

Aprendizado dos blocos fundamentais do DDD implementando um carrinho de compras:

- Construir **Objetos-Valor** (Money, Quantity) para eliminar a obsessão por primitivos
- Criar o **Agregado ShoppingCart** com regras de negócio e gerenciamento de estado
- Implementar o **Padrão de Repositório** para abstração de persistência
- Entender **limites de agregado** e garantias de consistência
- Integrar com serviços de aplicação e controllers do NestJS

**Principais Aprendizados:** Como agregados fazem cumprir invariantes e mantêm consistência dentro de limites transacionais.

---

### Aula 2: Serviços de Domínio e de Aplicação

**Conceitos Centrais:** Serviços de Domínio, Serviços de Aplicação, Padrão Gateway, Anti-Corruption Layer

Transformar carrinhos de compras em pedidos enquanto coordena com contextos externos:

- Modelar o **Agregado Order** com ciclo de vida distinto do ShoppingCart
- Construir **Serviços de Domínio** para operações que abrangem múltiplos agregados
- Implementar o **Padrão Gateway** para integração com contexto externo de Pricing
- Aplicar **Anti-Corruption Layer** para isolar o domínio de modelos externos
- Orquestrar fluxos complexos com **Serviços de Aplicação**

**Principais Aprendizados:** Como serviços de domínio coordenam operações de negócio mantendo a lógica do domínio pura e isolada de dependências externas.

---

### Aula 3: Integração entre Contextos

**Conceitos Centrais:** Máquinas de Estado, Integração entre Contextos, Bounded Contexts

Implementar o processamento de pagamento síncrono entre bounded contexts:

- Projetar a **Máquina de Estados do Pedido** com transições controladas
- Criar um **Payments Bounded Context** separado (simulando microsserviços)
- Usar o **Padrão Gateway** para comunicação entre contextos
- Aplicar **Anti-Corruption Layer** entre contextos

**Principais Aprendizados:** Como bounded contexts mantêm autonomia enquanto se integram de forma síncrona com garantias de consistência imediata.

---

### Aula 4: Eventos de Domínio e Consistência Eventual

**Conceitos Centrais:** Eventos de Domínio, Arquitetura Orientada a Eventos, Message Bus, Consistência Eventual

Refatorar o processamento de pagamento para uma arquitetura orientada a eventos:

- Implementar **Eventos de Domínio** para capturar momentos do negócio
- Construir infraestrutura de **Message Bus** para comunicação pub/sub
- Criar **Publishers** e **Handlers** de eventos
- Aplicar **Anti-Corruption Layer** aos payloads de eventos
- Entender as trocas relativas à **consistência eventual**

**Principais Aprendizados:** Como a arquitetura orientada a eventos permite baixo acoplamento entre bounded contexts, aceitando a consistência eventual.

---

## Configuração do projeto

```bash
$ npm install
```

## Compilar e executar o projeto

```bash
# modo de desenvolvimento
$ npm run start

# modo watch
$ npm run start:dev

# modo produção
$ npm run start:prod
```

## Executar testes

```bash
# testes unitários
$ npm run test

# testes e2e
$ npm run test:e2e

# cobertura de testes
$ npm run test:cov
```
