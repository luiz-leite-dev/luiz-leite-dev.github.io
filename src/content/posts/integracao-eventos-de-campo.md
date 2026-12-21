---
title: "Integração de eventos de campo: quando o ideal não está disponível"
description: "Um caso real de decisão arquitetural: integrar com um sistema de terceiro sem tempo real, automatizando o caminho feliz e transformando a exceção em rascunho revisável."
pubDatetime: 2026-12-21T01:08:00Z
featured: false
draft: false
tags:
  - arquitetura-de-software
  - integracao
  - java
  - spring-boot
  - trade-offs
  - adr
---

## Resumo

Uma plataforma web de produção agrícola precisava registrar eventos de campo a partir dos dados de um sistema especialista de terceiro. A integração ideal seria em tempo real, com o terceiro enviando cada registro assim que ele acontecesse. Essa opção não existia.

A solução construída foi um integrador em Java com Spring Boot que, diariamente, consultava a API do terceiro, agrupava os dados relevantes e registrava automaticamente os eventos completos. Quando faltava algum dado obrigatório, o integrador gerava um rascunho para o usuário revisar, completar e confirmar.

O resultado foi uma integração funcional que reduziu o tempo de cadastro e conferência dos mesmos eventos em dois sistemas distintos.

## Contexto

- Plataforma web de produção agrícola com um módulo de campo.
- Sistema especialista de terceiro registrando dados de operação em campo.
- Necessidade de transformar esses dados em eventos de campo na plataforma, sem digitação duplicada.

## Problema

Como ler e agrupar os dados do sistema de terceiro para gerar automaticamente os eventos de campo, se os dados chegavam em lote, referentes ao dia anterior, e nem sempre traziam tudo o que o registro exigia?

## Restrições

- A API do terceiro trazia muitos dados, todos de D-1.
- Nem todos os dados retornados eram necessários.
- Os dados precisavam ser processados e armazenados.
- O terceiro não tinha interesse em desenvolver a integração do lado dele.

## Alternativas consideradas

### 1. O terceiro consome as APIs da plataforma

O sistema especialista chamaria as APIs já expostas de cadastro de eventos de campo a cada novo registro.

- **Vantagem:** fluxo mais próximo do tempo real e responsabilidade de envio no sistema de origem.
- **Problema:** dependia de uma decisão e de um desenvolvimento que o terceiro não queria fazer.

### 2. A plataforma busca, agrupa e registra

Um worker/integrador consulta periodicamente o terceiro, filtra e agrupa os dados relevantes e registra os eventos.

- **Vantagem:** autonomia total para entregar, sem depender do roadmap do terceiro.
- **Problema:** dados de D-1, ou seja, nada de tempo real; e registros incompletos precisariam de tratamento.

## Decisão

A alternativa 2, com um cuidado importante: **automação com saída segura para o humano**.

```text
Sistema especialista
  -> API com dados de D-1
  -> Integrador Java / Spring Boot
  -> Agrupar e validar dados obrigatórios
       -> Completo: evento de campo registrado
       -> Incompleto: rascunho para revisão do usuário
```

Regras da decisão:

1. Consultar a API diariamente e considerar apenas os dados relevantes.
2. Agrupar os dados até formar um evento de campo.
3. Se todos os dados obrigatórios estiverem presentes, registrar automaticamente.
4. Se faltar algo, não descartar nem inventar: gerar um rascunho visível em tela para o usuário avaliar, preencher e completar o registro.

## Trade-offs

| Ganhamos                                      | Pagamos                                              |
| --------------------------------------------- | ---------------------------------------------------- |
| Entrega sem depender do terceiro              | Dados sempre de D-1, sem tempo real                  |
| Fim do cadastro duplicado nos casos completos | Um integrador para operar e monitorar                |
| Nenhum dado incompleto vira registro errado   | Uma etapa manual residual, só nos rascunhos          |
| O usuário continua no controle do que falta   | Agrupamento e validação viram responsabilidade nossa |

No mundo ideal, o terceiro disponibilizaria uma API em tempo real ou um gatilho a cada registro, e o valor da solução seria maior. Dadas as restrições reais, entregamos o melhor desenho possível: automatizar o caminho feliz e transformar a exceção em trabalho guiado, em vez de erro silencioso.

## Resultado

- Integração funcional em produção.
- Redução do tempo de cadastro e conferência de eventos de campo em dois sistemas distintos.
- Registros incompletos deixaram de ser um beco sem saída: viraram rascunhos acionáveis.

## Aprendizado

Nem sempre dá para trabalhar com o mundo ideal. O trabalho de arquitetura, aqui, foi avaliar restrições e alternativas e optar pela que melhor atendia ao negócio, sem fingir que a restrição não existia.

Três lições que levo deste caso:

1. **Autonomia de entrega é um atributo arquitetural.** Depender do roadmap de um terceiro também é uma decisão, e tem custo.
2. **Exceção bem desenhada vale mais que automação total.** O rascunho para revisão foi o que tornou a automação confiável.
3. **Trade-off explícito é melhor que trade-off escondido.** Aceitar D-1 conscientemente permitiu projetar o restante sem ilusões.

## ADR resumido

**Contexto:** dados de campo em sistema de terceiro, disponíveis apenas em lote D-1, sem interesse do terceiro em integrar do lado dele.

**Decisão:** integrador próprio em Java/Spring Boot, com consulta diária, agrupamento, validação e rascunho para registros incompletos.

**Alternativas:** terceiro consumindo nossas APIs; cadastro manual duplicado.

**Consequências positivas:** autonomia, menos digitação, exceção guiada.

**Consequências e riscos:** latência de um dia, operação do integrador e necessidade de monitorar falhas de consulta e mudanças na API do terceiro.

**Status:** aceito e em produção.
