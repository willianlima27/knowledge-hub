---
id: "KN-2026-00006"
type: "article"
title: "RAG, Agentic AI, Monólito vs. Microsserviços, Sessões e JWT, e Memória de Agentes"
author: "ByteByteGo"
source: "ByteByteGo"
source_type: "newsletter"
source_url: "https://substack.com/inbox/post/227864522"
published_at: 2026-12-05
captured_at: 2026-12-28
main_category: "Artificial-Intelligence"
categories: ["Artificial-Intelligence", "Software-Architecture", "Programming"]
tags: ["rag", "graphrag", "agentes-de-ia", "memoria-de-agentes", "microsservicos", "autenticacao", "jwt", "newsletter"]
keywords: ["Classic RAG", "GraphRAG", "Agentic RAG", "embeddings", "vector index", "monolithic architecture", "microservices", "API gateway", "Agentic AI", "cookie", "session", "JWT", "PASETO", "short-term memory", "long-term memory", "context window"]
relevance: "high"
status: "new"
content_status: "incomplete"
processing_method: "manual"
---

# RAG, Agentic AI, Monólito vs. Microsserviços, Sessões e JWT, e Memória de Agentes

## 1. Resumo executivo

Edição da newsletter ByteByteGo com cinco explicações curtas e independentes, com diagramas no original. Três tratam de IA: três variantes de RAG (clássico, GraphRAG e agêntico), o ciclo de um agente de IA (meta, plano, ação, avaliação e revisão) e a diferença entre memória de curto e de longo prazo. As outras duas tratam de arquitetura (monólito contra microsserviços) e de autenticação (cookies, sessões, JWT e PASETO). O texto recebido inclui um anúncio patrocinado do Google Antigravity, que não foi analisado.

## 2. O que é importante entender

- RAG clássico separa a busca da geração: documentos viram chunks com embeddings em um índice vetorial, e o trecho recuperado entra no prompt. A qualidade da resposta depende muito da recuperação.
- GraphRAG troca o índice vetorial por um grafo de entidades e relações, o que ajuda em perguntas que exigem seguir ligações entre fatos.
- Agentic RAG deixa de buscar uma única vez: o agente avalia se a evidência é suficiente e refaz a busca quando não é.
- Um agente de IA recebe um objetivo e trabalha em um ciclo de contexto, plano, ação, coleta de resultados, avaliação e revisão do plano, até concluir ou escalar para um humano.
- A janela de contexto é memória de curto prazo e reinicia a cada chamada. Memória de longo prazo fica fora do modelo (episódica, semântica e procedural) e é injetada na janela por recuperação.
- Em monólitos, qualquer mudança exige novo build e deploy de tudo. Em microsserviços, cada serviço tem deploy e banco próprios, e um API gateway roteia as requisições.
- Sessões guardam o estado no servidor e usam um ID em cookie. JWT guarda as claims assinadas no token, sem consulta a um armazenamento de sessão.
- PASETO é uma alternativa ao JWT com versões e algoritmos fixos, o que reduz erros de configuração e ataques de confusão de algoritmo.

## 3. Principais aprendizados

- Não há uma técnica de RAG que sirva a todos os casos: a escolha depende da complexidade da pergunta e do custo aceitável.
- Agentes precisam de critérios de parada e de um caminho para intervenção humana. Sem eles, o ciclo pode não terminar.
- Monólitos são mais simples de desenvolver e manter. Microsserviços ganham independência de deploy ao custo de mais infraestrutura, como o gateway.
- Sessões e JWT resolvem o mesmo problema (saber quem é o usuário) com trade-offs diferentes: revogação imediata é mais simples com sessões, e a verificação sem estado é mais simples com JWT.
- Memória de longo prazo não substitui a janela de contexto: ela alimenta a janela. Mesmo janelas de 1 milhão de tokens reiniciam a cada chamada.

## 4. Conceitos relevantes

| Conceito | Significado |
|---|---|
| Embedding | Representação vetorial de um trecho de texto, usada para busca por similaridade |
| Vector index | Índice que permite buscar os vetores mais próximos da consulta |
| GraphRAG | Recuperação sobre grafo de entidades e relações, em vez de trechos isolados |
| Agentic RAG | Recuperação iterativa, em que o agente avalia a evidência e refaz a busca |
| Context window | Conjunto de tokens que o modelo processa em uma chamada (memória de curto prazo) |
| Memória episódica, semântica e procedural | Tipos de memória de longo prazo: eventos passados, fatos e preferências, e regras ou fluxos |
| API gateway | Ponto de entrada que roteia requisições para o microsserviço certo |
| Sessão | Estado guardado no servidor, identificado por um ID enviado no cookie |
| JWT | Token assinado com claims (como ID do usuário e expiração), verificado sem consulta ao servidor de sessões |
| PASETO | Formato de token com versões e algoritmos predefinidos, mais restrito que o JWT |

## 5. Aplicações práticas

*Interpretação da IA, a partir do texto. Não são práticas descritas pela fonte.*

- Antes de adotar GraphRAG ou Agentic RAG, medir se o RAG clássico falha nas perguntas reais. Os dois custam mais em latência, dados e manutenção.
- Definir um número máximo de iterações e critérios de suficiência para um agente de busca, evitando loops.
- Separar a memória de longo prazo por tipo (episódica, semântica, procedural) e definir o que é gravado ao fim de cada sessão.
- Ao propor a divisão de um monólito, começar pelo módulo com deploy mais frequente e mais independente.
- Para novos sistemas, avaliar se a revogação imediata de acesso exige sessões no servidor ou se um JWT de vida curta basta.
- Se usar JWT, fixar o algoritmo na verificação e considerar PASETO em projetos novos.

## 6. Pontos para aprofundamento

*Interpretação da IA.*

- Comparar custo e qualidade de GraphRAG e Agentic RAG com um conjunto real de perguntas, antes de decidir.
- Estudar formas de avaliar se um agente de IA parou pelo motivo certo (objetivo atingido ou bloqueio).
- Ver como sistemas reais fazem a extração e a atualização da memória de longo prazo, incluindo o problema de informação desatualizada ou errada.
- Ler sobre revogação de tokens JWT e sobre o trade-off entre validade curta e refresh tokens.
- Avaliar quando microsserviços compensam, considerando o tamanho do time e a frequência de deploy.

## 7. Conteúdo integral

<!-- COLAR AQUI O TEXTO ORIGINAL -->

## 8. Referências

- Newsletter ByteByteGo, edição publicada em 2026-12-05. O título desta nota foi composto a partir dos temas, pois o título original não foi informado.
- Termos citados no texto: Classic RAG, GraphRAG, Agentic RAG, Monolithic vs. Microservices Architecture, Agentic AI, Cookies/Sessions/JWT/PASETO, Short-Term vs Long-Term Memory in AI Agents.

## 9. Histórico

- 2026-12-28: capturado e processado em modo manual.
- Data de publicação lida como 05/12/2026 (formato brasileiro, dia/mês), ou seja, 5 de dezembro de 2026.
- URL registrada sem os parâmetros de rastreamento e de redirecionamento.
- Título não informado no pedido. O título desta nota foi composto pelos temas e deve ser conferido contra a edição original.
- Anúncio patrocinado (Google Antigravity) presente no texto recebido. Não foi analisado nem incluído nas seções de análise.
- Texto recebido em formato de resumo por tópicos, sem títulos de seção explícitos. Conferir ao colar o texto integral na seção 7.
- Pendente: colar o texto integral da fonte na seção 7 e mudar `content_status` para `complete`.
