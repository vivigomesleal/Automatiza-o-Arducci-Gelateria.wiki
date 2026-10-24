<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🍦 Gestão Integrada de Gelaterias</span></h1><h3><span>Documentação do Projeto | Sistemas para Internet</span></h3><blockquote><p><strong><span>Uma solução integrada para modernizar processos, centralizar informações e otimizar a gestão de gelaterias.</span></strong></p></blockquote><div><hr></div><h2><span>📌 Sobre o Projeto</span></h2><p><span>O projeto </span><strong><span>Gestão Integrada de Gelaterias</span></strong><span> consiste no desenvolvimento de uma solução de software voltada à automação e integração dos principais processos operacionais de uma gelateria.</span></p><p><span>Inicialmente direcionada à automação do atendimento, a proposta evoluiu para contemplar uma gestão mais abrangente, conectando pedidos, produtos, estoque, vendas e usuários em um único ambiente.</span></p><p><span>O objetivo é reduzir a dependência de processos manuais, melhorar a organização das informações e proporcionar maior eficiência operacional.</span></p>
Informação | Descrição
-- | --
Projeto | Gestão Integrada de Gelaterias
Disciplina | Tópicos Especiais em Sistemas para Internet II
Área | Desenvolvimento de Sistemas para Internet
Proposta | Gestão e automação de processos
Abordagem | Desenvolvimento incremental e centrado no usuário
Status | Em desenvolvimento

<h3><span>💡 Justificativa</span></h3><p><span>A necessidade identificada vai além de digitalizar o atendimento. É necessário integrar os processos para que as informações registradas em uma etapa possam apoiar as demais atividades da operação.</span></p><blockquote><p><strong><span>O problema não está apenas no atendimento, mas na falta de integração das informações.</span></strong></p></blockquote><p><span>A partir desse diagnóstico, o projeto propõe uma solução que conecte as rotinas operacionais e contribua para uma gestão mais organizada, rastreável e eficiente.</span></p><div><hr></div><h2><span>⚠️ 2. Problema Identificado</span></h2><h3><span>Fluxo operacional atual</span></h3><p><span>O processo identificado apresenta uma sequência de etapas que depende de registros físicos e da comunicação entre os responsáveis pelo atendimento, caixa e produção.</span></p><pre><code><span>flowchart LR
    A[Cliente] --&gt; B[Realização do pedido]
    B --&gt; C[Ficha em papel]
    C --&gt; D[Caixa]
    D --&gt; E[Produção]
    D --&gt; F[Entrega]
    E --&gt; F
    classDef manual fill:#fff0d6,stroke:#d97706,color:#713f12
    class C,D manual</span></code></pre><p><em><span>Representação simplificada do fluxo atual.</span></em></p><h3><span>Principais limitações</span></h3><ul><li><p><span>Dependência de fichas físicas para registrar ou transmitir informações.</span></p></li><li><p><span>Possibilidade de inconsistências entre o pedido registrado e o atendimento realizado.</span></p></li><li><p><span>Dificuldade de acompanhar o andamento dos pedidos.</span></p></li><li><p><span>Falta de centralização dos dados operacionais.</span></p></li><li><p><span>Limitações no controle integrado de produtos, estoque e vendas.</span></p></li></ul><h3><span>Proposta de evolução</span></h3><p><span>A solução busca substituir etapas isoladas por um fluxo digital</span></p></body></html><!--EndFragment-->
</body>
</html># 🍦 Gestão Integrada de Gelaterias
### Documentação do Projeto | Sistemas para Internet

> **Uma solução integrada para modernizar processos, centralizar informações e otimizar a gestão de gelaterias.**

---

## 📌 Sobre o Projeto

O projeto **Gestão Integrada de Gelaterias** consiste no desenvolvimento de uma solução de software voltada à automação e integração dos principais processos operacionais de uma gelateria.

Inicialmente direcionada à automação do atendimento, a proposta evoluiu para contemplar uma gestão mais abrangente, conectando pedidos, produtos, estoque, vendas e usuários em um único ambiente.

O objetivo é reduzir a dependência de processos manuais, melhorar a organização das informações e proporcionar maior eficiência operacional.

| Informação | Descrição |
|:--|:--|
| **Projeto** | Gestão Integrada de Gelaterias |
| **Disciplina** | Tópicos Especiais em Sistemas para Internet II |
| **Área** | Desenvolvimento de Sistemas para Internet |
| **Proposta** | Gestão e automação de processos |
| **Abordagem** | Desenvolvimento incremental e centrado no usuário |
| **Status** | Em desenvolvimento |

---

## 🧭 Navegação

- [[1. Contexto e Justificativa](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-1-contexto-e-justificativa)](#-1-contexto-e-justificativa)
- [[2. Problema Identificado](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-2-problema-identificado)](#-2-problema-identificado)
- [[3. Requisitos e Funcionalidades](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-3-requisitos-e-funcionalidades)](#-3-requisitos-e-funcionalidades)
- [[4. Arquitetura e Tecnologias](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-4-arquitetura-e-tecnologias)](#-4-arquitetura-e-tecnologias)
- [[5. Experiência do Usuário — UX/UI](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-5-experi%C3%AAncia-do-usu%C3%A1rio--uxui)](#-5-experiência-do-usuário--uxui)
- [[6. Metodologia de Pesquisa](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-6-metodologia-de-pesquisa)](#-6-metodologia-de-pesquisa)
- [[7. Etapas do Desenvolvimento](https://chatgpt.com/c/6adbe91d-0ce4-83e9-b89e-9ecf34dfec58#-7-etapas-do-desenvolvimento)](#-7-etapas-do-desenvolvimento)

---

## 🔎 1. Contexto e Justificativa

A rotina operacional de uma gelateria envolve atividades interdependentes, como registrar pedidos, organizar a produção, controlar a disponibilidade de produtos, acompanhar o estoque e gerenciar as vendas.

Quando essas atividades são executadas por meio de controles manuais e informações descentralizadas, surgem dificuldades que comprometem a produtividade e a confiabilidade dos registros.

A análise do cenário atual identificou três pontos críticos:

| Desafio | Impacto operacional |
|:--|:--|
| **Atendimento manual** | Maior dependência de intervenção humana e possibilidade de falhas no registro dos pedidos. |
| **Filas e fichas físicas** | Atrasos no atendimento e risco de perda ou extravio de informações. |
| **Dados descentralizados** | Dificuldade para consultar históricos, acompanhar movimentações e consolidar informações gerenciais. |

### 💡 Justificativa

A necessidade identificada vai além de digitalizar o atendimento. É necessário integrar os processos para que as informações registradas em uma etapa possam apoiar as demais atividades da operação.

> **O problema não está apenas no atendimento, mas na falta de integração das informações.**

A partir desse diagnóstico, o projeto propõe uma solução que conecte as rotinas operacionais e contribua para uma gestão mais organizada, rastreável e eficiente.

---

## ⚠️ 2. Problema Identificado

### Fluxo operacional atual

O processo identificado apresenta uma sequência de etapas que depende de registros físicos e da comunicação entre os responsáveis pelo atendimento, caixa e produção.

```mermaid
flowchart LR
    A[Cliente] --> B[Realização do pedido]
    B --> C[Ficha em papel]
    C --> D[Caixa]
    D --> E[Produção]
    D --> F[Entrega]
    E --> F
    classDef manual fill:#fff0d6,stroke:#d97706,color:#713f12
    class C,D manual
```

*Representação simplificada do fluxo atual.*

### Principais limitações

- Dependência de fichas físicas para registrar ou transmitir informações.
- Possibilidade de inconsistências entre o pedido registrado e o atendimento realizado.
- Dificuldade de acompanhar o andamento dos pedidos.
- Falta de centralização dos dados operacionais.
- Limitações no controle integrado de produtos, estoque e vendas.

### Proposta de evolução

A solução busca substituir etapas isoladas por um fluxo digital