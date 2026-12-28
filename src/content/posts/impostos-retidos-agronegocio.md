---
title: "Impostos retidos no agronegócio: modernizar sem copiar o legado"
description: "Um caso real de decisão arquitetural: transformar imposto em configuração por parceiro e operação, em vez de copiar para a web um legado onde cada novo imposto exigia campos novos em várias tabelas."
pubDatetime: 2026-12-28T09:16:00Z
featured: false
draft: false
tags:
  - arquitetura-de-software
  - legado
  - agronegocio
  - java
  - trade-offs
  - adr
---

## Resumo

O módulo de Armazenagem de uma plataforma web precisava de uma solução moderna de configuração e cálculo de impostos retidos do agronegócio — o épico de Retenções, com itens como Funrural e Senar — inspirada no ERP legado em Delphi, mas não uma cópia dele.

No legado, cada novo imposto era uma mudança de estrutura: campos novos em várias tabelas, uma flag nova por natureza de operação e manutenção espalhada, principalmente na montagem das observações da nota fiscal. A nova solução inverteu isso: retenção virou configuração, por parceiro e por operação.

Minha participação foi principalmente no refinamento e planejamento das sprints e no desenvolvimento do backend Java de parte do épico. A modelagem já estava avançada quando migrei para o time, desenhada pelo arquiteto/analista com um representante de negócio.

## Contexto

- Plataforma web do agronegócio, evoluindo a partir de um ERP legado em Delphi.
- Épico de Retenções no módulo de Armazenagem, desenhado originalmente para cerealistas (armazenadoras de grãos): configuração e cálculo de impostos retidos (Funrural, Senar, entre outros).
- Os cálculos aparecem em telas operacionais como Romaneio, Devolução e Fixação.
- No legado, não existia cadastro configurável de retenções: cada novo imposto exigia criar campos novos em várias tabelas e manutenção em vários lugares, principalmente na montagem das observações da nota fiscal, para destacar as alíquotas aplicadas e, opcionalmente, frases prontas exigidas por cada imposto.
- As alíquotas ficavam em preferências e variáveis de empresa; se uma alíquota mudava, não havia histórico de vigência e alteração, além do registro em cada nota fiscal.
- Calcular/descontar ou não na nota fiscal dependia de flags no cadastro das naturezas de operação (CFOPs) — uma flag para cada imposto.

## Problema

Como criar uma solução moderna de configuração e cálculo de retenções na plataforma web, inspirada no ERP Delphi, sem repetir as limitações dele?

## Restrições

- Era uma rotina crítica: erro de cálculo de retenção tem impacto fiscal e financeiro direto, e a nota fiscal precisa destacar corretamente alíquotas e frases exigidas por cada imposto.
- Não havia pressão de prazo: os primeiros clientes do módulo eram produtores rurais, que inicialmente não calculavam retenções. A primeira cerealista usando a rotina só chegou meses depois da entrega.
- O legado era a referência de comportamento, mas não necessariamente o desenho ideal.

## Alternativas consideradas

### 1. Migrar copiando o legado

Reproduzir na web a funcionalidade existente no Delphi, mudando só a tecnologia.

- **Vantagem:** menor risco de divergência de comportamento; caminho mais previsível.
- **Problema:** carrega para a plataforma nova as limitações do legado — campo novo a cada imposto, flag nova a cada CFOP, observação de nota fiscal montada à mão. Troca a tecnologia, mas não melhora a solução.

### 2. Criar uma solução web melhor, inspirada no legado

Usar o legado como fonte de conhecimento de negócio, mas redesenhar a experiência e o modelo: protótipos de alta fidelidade do cadastro de retenções e da apresentação dos cálculos nas telas de Romaneio, Devolução, Fixação, entre outras, validados com os stakeholders antes do desenvolvimento.

- **Vantagem:** entrega melhor que o legado em usabilidade e manutenção, com validação prévia.
- **Problema:** exige mais discovery, modelagem e validação antes de codificar.

## Decisão

A alternativa 2: **modernizar a experiência e o modelo, preservando o conhecimento de negócio do legado**.

```text
ERP legado Delphi (conhecimento de negócio)
  -> Protótipos de alta fidelidade: cadastro de retenções
  -> Protótipos da apresentação dos cálculos nas telas operacionais
  -> Validação com stakeholders
  -> Desenvolvimento: backend Java e plataforma web
  -> Romaneio, Devolução, Fixação
```

Regras da decisão:

1. O legado inspira, mas não dita o desenho: o que era limitação da tecnologia antiga não vira requisito da nova.
2. Validar antes de construir: cadastro e apresentação dos cálculos prototipados em alta fidelidade e aprovados pelos stakeholders.
3. Transformar imposto em configuração, não em estrutura: em vez de campos novos em várias tabelas a cada novo imposto, um cadastro de retenções configurável — com configuração de retenção **por parceiro** (cliente, fornecedor etc.) e **por operação** (compra, venda, depósito etc.). A nova solução também passou a guardar o histórico de vigência das alíquotas, que no legado só existia no registro de cada nota fiscal.

## Trade-offs

| Ganhamos                                                                                  | Pagamos                                                                               |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Solução melhor que a do legado, não só mais nova                                          | Tempo de discovery, modelagem e prototipação antes do código                          |
| Novo imposto vira configuração, não alteração de tabelas e de vários pontos de manutenção | Modelagem mais complexa no início                                                     |
| Configuração por parceiro e por operação, em vez de flags espalhadas por CFOP             | Entrega à frente da demanda real: o primeiro uso por uma cerealista veio meses depois |

O ponto mais delicado foi a validação. No PDI registrei que optamos por não criar testes unitários para garantir o prazo; revisitando o caso, não havia pressão de prazo e não lembro se essa foi uma decisão explícita. O que houve foi validação manual dos cálculos, comparando os resultados do sistema com uma planilha de cálculo mantida pelo próprio time (negócio, arquiteto e desenvolvedores) — um oráculo independente da implementação.

E há um risco que só aparece depois: como os primeiros clientes não calculavam retenções, o feedback real de uso só veio meses após a entrega, quando a primeira cerealista passou a usar a rotina. Construir à frente da demanda dá tempo para modelar bem, mas adia a prova mais importante, que é o uso real.

## Resultado

- Solução mais moderna e com usabilidade melhor que a do legado.
- Retenção configurável por parceiro e por operação, em vez de estrutura nova a cada imposto.
- Histórico de vigência das alíquotas guardado na solução.
- Validação dos cálculos contra planilha de referência durante os testes manuais.
- Primeiro uso real por uma cerealista meses depois da entrega.
- Não tenho evidência concreta de resultado em números (erro, adoção ou tempo) — e prefiro dizer isso a inventar uma métrica.

## Aprendizado

Muitas vezes queremos construir algo do zero, mas é importante buscar inspiração no que já existe e entregar algo melhor, focado em usabilidade e em valor para o negócio e para o usuário.

Quatro lições que levo deste caso:

1. **Legado é conhecimento, não é especificação.** Copiar a tela antiga preserva também os problemas dela; o que vale migrar é a regra de negócio entendida.
2. **Quando cada novo caso exige mudar a estrutura, o problema é o modelo.** Campo novo em várias tabelas, flag nova por imposto e observação de nota fiscal montada à mão são sintomas de uma regra de negócio que deveria ser dado configurável, não código espalhado.
3. **Cálculo crítico pede um oráculo.** Comparar o sistema com uma planilha independente foi a forma de ganhar confiança sem depender só da leitura do código. Hoje, eu transformaria essa planilha em casos de teste automatizados — a validação manual valida a entrega, mas não protege a próxima mudança.
4. **Entregar antes da demanda adia a validação real.** Sem cliente usando a rotina, protótipo e planilha seguram a qualidade até certo ponto; o uso real, meses depois, é que prova o desenho.

## ADR resumido

**Contexto:** configuração e cálculo de impostos retidos do agronegócio precisavam sair do ERP Delphi para o módulo de Armazenagem da plataforma web. No legado, cada novo imposto exigia campos novos em várias tabelas, flags por CFOP e manutenção nas observações da nota fiscal, sem histórico de vigência das alíquotas.

**Decisão:** redesenhar a solução inspirada no legado, com cadastro de retenções configurável por parceiro e por operação e histórico de vigência das alíquotas, protótipos de alta fidelidade validados com stakeholders antes do desenvolvimento.

**Alternativas:** migrar copiando a funcionalidade do legado para a web.

**Consequências positivas:** solução mais moderna e com usabilidade melhor; novo imposto como configuração, não como mudança de estrutura.

**Consequências e riscos:** validação de cálculo apoiada em testes manuais contra planilha do time, sem automação registrada; primeiro uso real meses depois da entrega, adiando o feedback de campo.

**Status:** aceito e entregue; uso real por cerealista iniciado meses depois.
