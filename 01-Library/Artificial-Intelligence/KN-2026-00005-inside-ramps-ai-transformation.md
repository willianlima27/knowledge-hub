---
id: "KN-2026-00005"
type: "article"
title: "Inside Ramp's AI Transformation"
author: "Gergely Orosz, Jessica Salmon, Ivan Klaric"
source: "The Pragmatic Engineer"
source_type: "newsletter"
source_url: "https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation"
published_at: 2026-12-01
captured_at: 2026-12-28
main_category: "Artificial-Intelligence"
categories: ["Artificial-Intelligence", "Engineering-Management", "DevOps"]
tags: ["ai-nativo", "transformacao-organizacional", "plataforma-de-ia", "gates-de-qualidade", "ferramentas-internas", "engenharia-de-software"]
keywords: ["Ramp", "Inspect", "Laminar", "Ramp Router", "Testo", "Review Buddy", "Stamp Buddy", "build vs. buy", "quality gates", "feature flags", "multiplayer", "end-to-end tests", "VCR", "software factory"]
relevance: "high"
status: "new"
content_status: "incomplete"
processing_method: "manual"
---

# Inside Ramp's AI Transformation

## 1. Resumo executivo

Reportagem de Gergely Orosz, Jessica Salmon e Ivan Klaric sobre como a Ramp, empresa de finanças com cerca de 2.000 pessoas e cerca de 300 em engenharia, se tornou "AI-native" em aproximadamente dois anos. O texto descreve sete decisões: construir a infraestrutura de IA internamente, investir em quality gates antes dos agentes, entender as novas características de desenvolver software, não obrigar o uso de ferramentas, automatizar correções, tornar o desenvolvimento colaborativo por padrão e transformar não engenheiros em criadores. A Ramp vende hoje parte dessa infraestrutura (Ramp Router, Inspect e Glass). O autor alerta para não copiar as práticas sem considerar as restrições do próprio contexto.

## 2. O que é importante entender

- A Ramp construiu sua infraestrutura de IA (roteador de modelos, harness de agentes, runtime gerenciado) em vez de comprar, com a justificativa de manter independência de fornecedor e visibilidade total de custos e traces.
- A vantagem inicial veio de uma aquisição de startup em 2023 (Cohere.io), que trouxe um time de IA com cerca de um ano e meio de experiência prática à frente do mercado.
- Os agentes da "software factory" funcionam sobre uma validação construída antes da IA: análise estática, testes unitários e uma suíte end-to-end de cerca de 3.500 testes.
- Feature flags são o padrão para qualquer mudança em produção, o que torna correções e rollouts graduais reversíveis.
- Engenheiros passam a ser donos de sistemas cujo código não leram em detalhe. O foco se desloca para o que o sistema produz e como validar esse resultado.
- A responsabilidade continua humana: um engenheiro ainda clica no botão de deploy, mesmo quando um agente decidiu que não é preciso revisão humana.
- Parte do que não mudou é alinhamento entre times, foco no cliente e acabamento do produto.

## 3. Principais aprendizados

- Roteamento de modelos com observabilidade gera economia: segundo o texto, a Ramp reduziu a conta de IA em 30% com o roteador, o roteamento inteligente e controles de custo.
- Uma suíte de testes rápida e estável é pré-requisito para agentes. A Ramp chegou a 3.500 testes em cerca de cinco minutos e com cerca de 0,1% de flakiness, gravando e reproduzindo requisições HTTP.
- Testes gerados por IA funcionam como uma camada extra não determinística. Como são descartáveis, não criam manutenção nem falsos positivos na suíte permanente.
- Revisão por IA pode ser um ciclo: o agente que escreve o código responde aos comentários do agente de revisão.
- Rewrites ficaram baratos, o que cria o risco de ignorar casos de borda acumulados no código antigo.
- Sessões de codificação públicas permitem que qualquer colega entre no trabalho de outro, o que muda a colaboração, que deixa de acontecer só na revisão de código.
- O texto também lista o que não funcionou: agentes locais, cada time criando seu próprio harness e vincular o gasto com IA a resultados de negócio. O número de releases ficou estável mesmo com mais gasto em IA, embora os engenheiros tenham aumentado o volume de código em cerca de 6x.

## 4. Conceitos relevantes

| Conceito | Significado |
|---|---|
| Model router | Camada que escolhe provedor e modelo por requisição, com fallback em caso de falha e otimização de custo |
| Harness de agente | Estrutura que executa o agente: sessão, ferramentas, subagentes, sandbox e observabilidade |
| Managed agent harness | Harness gerenciado pela própria empresa (no caso, Laminar), com execução durável de sessões |
| Quality gates | Conjunto de verificações (estáticas, unitárias, end-to-end) que bloqueiam mudanças ruins antes do merge |
| Swiss cheese model | Várias camadas de teste imperfeitas e diferentes, cada uma pegando problemas que as outras não pegam |
| Gravação e replay de HTTP | Técnica inspirada na biblioteca VCR, para tornar testes end-to-end rápidos e pouco instáveis |
| Testo | Agente que cria um plano de teste a partir do diff e executa testes adversariais em staging |
| Feature flag | Chave que liga ou desliga uma funcionalidade, usada para rollout gradual e reversão rápida |
| Multiplayer | Sessão de agente pública, que qualquer colega pode acompanhar ou assumir |

## 5. Aplicações práticas

*Interpretação da IA, a partir do texto. Não são práticas descritas pela fonte.*

- Antes de colocar agentes no fluxo de desenvolvimento, medir a suíte de testes: tempo total, taxa de flakiness e taxa de regressão.
- Registrar o custo de IA por time e por projeto, mesmo sem um roteador próprio, para saber onde o gasto está.
- Usar feature flags em toda mudança de produção, incluindo correções, para poder desligar um problema sem novo deploy.
- Ao reescrever um sistema, listar antes os casos de borda do código atual e o motivo de cada decisão antiga.
- Abrir uma thread no Slack para cada projeto novo e pedir a colegas experiências anteriores, antes de planejar com o agente.
- Definir quem decide o que em reuniões de alinhamento entre times, já que mais produção por pessoa aumenta a necessidade de coordenação.

## 6. Pontos para aprofundamento

*Interpretação da IA.*

- O texto descreve uma empresa com grande equipe de engenharia e de IA aplicada. Avaliar quais práticas cabem em um time menor, com menos experiência em IA.
- Os números (30% de economia, 3.500 testes em cinco minutos, 6x de commits) vêm da própria empresa, sem metodologia detalhada. Não tratá-los como referência comparável sem contexto.
- Entender como funciona a revisão por IA (Review Buddy) e quais métricas mostram se ela reduz defeitos de fato.
- Investigar o custo de manter um harness próprio, comparado ao de adotar uma solução de fornecedor, incluindo a dependência de talentos específicos.
- Estudar o risco de sessões públicas e multiplayer em ambientes regulados, como o financeiro.

## 7. Conteúdo integral

<!-- COLAR AQUI O TEXTO ORIGINAL -->

## 8. Referências

- *Inside Ramp's AI Transformation*, Gergely Orosz, Jessica Salmon e Ivan Klaric, The Pragmatic Engineer, 2026-12-01.
- Citados no texto: entrevista de Satya Nadella no Pragmatic Engineer Podcast, sobre a "camada de inteligência" própria das empresas; biblioteca VCR (Ruby); artigo anterior do Pragmatic Engineer sobre o agente Inspect (agosto de 2026); Ramp Router, Inspect, Glass, Ramplify e Dojos.

## 9. Histórico

- 2026-12-28: capturado e processado em modo manual.
- URL registrada sem o parâmetro de rastreamento `utm_*` do e-mail.
- Data de publicação lida como 01/12/2026 (formato brasileiro, dia/mês), ou seja, 1 de dezembro de 2026.
- Texto recebido incompleto: termina na Decisão #3. Não contém o detalhamento das Decisões #4 a #7 nem a seção "Things that did not work" (o trecho sobre o que não funcionou foi incluído no resumo, a partir da introdução do texto).
- Pendente: colar o texto integral da fonte na seção 7 e mudar `content_status` para `complete`.
