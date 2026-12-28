---
id: "KN-2026-00008"
type: "article"
title: "Fábricas de software: da década de 1960 aos agentes de IA em 2026"
author: "Gergely Orosz"
source: "The Pragmatic Engineer"
source_type: "newsletter"
source_url: "https://substack.com/inbox/post/228436086"
published_at: 2026-12-08
captured_at: 2026-12-28
main_category: "Artificial-Intelligence"
categories: ["Artificial-Intelligence", "DevOps", "Engineering-Management"]
tags: ["fabrica-de-software", "agentes-de-ia", "engenharia-de-loops", "ci-cd", "revisao-de-codigo", "historia-da-engenharia-de-software", "newsletter"]
keywords: ["software factory", "Bob Bemer", "Douglas McIlroy", "componentes de software produzidos em massa", "Hitachi", "SDC", "LAPD", "Ralph Wiggum loop", "engenharia de loops", "fábrica escura", "ciclo oculto", "Gas Town", "Factory", "Warp", "verificação formal", "Ramp", "OpenAI"]
relevance: "high"
status: "new"
content_status: "incomplete"
processing_method: "manual"
---

# Fábricas de software: da década de 1960 aos agentes de IA em 2026

## 1. Resumo executivo

Segundo a fonte, "fábrica de software" foi o termo mais usado na engenharia de software em 2026, embora exista desde 1968. O texto percorre três fases: as tentativas históricas de produzir software de forma previsível (Hitachi, SDC, IBM, Fujitsu e Toshiba, até a década de 1990); a fase dos loops de agentes de IA no início de 2026 (o "ciclo de Ralph" e a "engenharia de loops"); e as "fábricas de software" de empresas como OpenAI, Ramp, Stripe e Uber a partir de meados de 2026, além de fornecedores que passaram a vender versões configuráveis. O autor pergunta se empresas precisam de uma fábrica ou apenas de boa engenharia.

O material recebido termina na seção 4 e não inclui as seções finais que o próprio sumário anuncia: um caso de alta produtividade com análise estática e métodos formais, a proposta de "ciclos ocultos" e a pergunta sobre ignorar a ideia de fábrica. Esses pontos aparecem aqui só como constam do sumário.

## 2. O que é importante entender

- O termo "software factory" foi cunhado por Bob Bemer em 1968, no artigo "A economia da produção de software". Para ele, era um ambiente de programação com medidas de produtividade e qualidade, para reduzir a variabilidade dos programadores.
- No mesmo ano, Douglas McIlroy propôs produzir componentes de software em massa, como na construção civil. A ideia encontrou resistência por causa de reutilização e da falta de camadas de abstração.
- Segundo a fonte, a Hitachi obteve bons resultados com padronização e treinamento, e não com automação: em 1974, 7% dos projetos estavam atrasados, contra 74% em 1970. Depois de investir em ferramentas, a taxa ficou entre 13% e 19% entre 1976 e 1985.
- Segundo a fonte, a SDC construiu uma fábrica com cerca de 200 programadores (1976–1978). O décimo projeto, do LAPD, expandiu o escopo e tornou a fábrica inútil, e a empresa voltou a equipes dedicadas.
- Segundo Cusumano, citado na fonte, todas as empresas que tentaram introduzir conceitos de fábrica encontraram problemas.
- Em 2020, testes automatizados, CI e CD já eram comuns. A fonte nota que, segundo a própria memória do autor, ninguém chamava isso de "fábrica de software" naquela época.
- O ciclo de Ralph foi popularizado por Geoffrey Huntley em meados de 2025. Em essência, é um loop que reinicia o agente com contexto limpo até o objetivo de cada item do plano ser atingido. A "engenharia de loops" foi popular por alguns meses em 2026 e logo perdeu relevância, porque as ferramentas passaram a fazer esse trabalho em um comando.
- Dex Horthy descreveu a "fábrica escura" (*dark factory*), em que o processo é totalmente automatizado. Ele relatou que sua tentativa funcionou por alguns meses, até a base de código ficar tão complexa que bugs não podiam mais ser corrigidos, e a descartou.
- Ciclos ocultos são loops automatizados dentro do processo, sem humano, como um agente de revisão que devolve um problema ao agente de construção.
- Na visão da fonte, a versão atual das fábricas inclui ferramentas de codificação em nuvem, revisão de código por IA, automação de deploy, monitoramento de produção e assistentes de plantão.
- O aumento de código gerado por agentes torna a revisão humana insuficiente, o que reaviva o interesse em verificação formal.
- Fornecedores como Factory e Warp vendem fábricas configuráveis, que exigem personalização antes do uso.

## 3. Principais aprendizados

- O conceito de fábrica de software não é novo. Tentativas anteriores falharam quando o foco ficou na automação e na estrutura, e funcionaram melhor quando o foco ficou nas práticas de engenharia e no treinamento.
- Padronização e feedback frequente dos usuários aparecem nos dois ciclos da história (1970 e 2018), e a fonte os considera mais importantes que a automação em si.
- A complexidade do código é um limite prático. Uma fábrica que gera código mais rápido que a capacidade de compreendê-lo pode travar, como ocorreu com Horthy.
- Segundo a fonte, a regra "lixo entra, lixo sai" continua valendo: terceirizar o pensamento sobre especificações e requisitos produz resultados de baixa qualidade.
- Controle de versão e CI/CD fazem parte de qualquer fábrica, o que faz os fornecedores dessas ferramentas entrarem no mercado.
- Um termo pode ganhar popularidade e desaparecer rapidamente, como "engenharia de loops". Isso sugere cautela com rótulos de mercado.

## 4. Conceitos relevantes

| Conceito | Significado |
|---|---|
| Software factory (fábrica de software) | Ambiente com ferramentas, padrões e medidas para produzir software de forma previsível e econômica |
| Componentes de software produzidos em massa | Proposta de McIlroy (1968) de criar módulos reutilizáveis para vender e montar programas |
| Ciclo de Ralph (Ralph loop) | Loop que reinicia um agente com contexto limpo até cada item do plano ser concluído |
| Engenharia de loops | Prática de projetar esses loops de agentes; popular em 2026 e logo superada pelas ferramentas |
| Fábrica escura (dark factory) | Fábrica de software sem intervenção humana, segundo a analogia de Dex Horthy |
| Ciclo oculto | Loop automatizado dentro do processo, sem ciclo humano, como revisão seguida de correção pelo agente |
| Verificação formal | Prova matemática de propriedades de um programa, usada para checar a saída de agentes |

## 5. Aplicações práticas

*Interpretação da IA, a partir do texto. Não são práticas descritas pela fonte.*

- Antes de montar uma "fábrica", identificar quais etapas repetidas já podem ser automatizadas com ciclos ocultos (por exemplo, correção de bugs com revisão automatizada), mantendo humanos nas decisões de especificação e revisão de risco.
- Medir a complexidade do código e a capacidade de revisão humana como limites do ritmo de geração por agentes, em vez de só medir volume de código gerado.
- Avaliar ferramentas de fábrica pronta como ponto de partida, sabendo que cada uma exige personalização e pode impor opiniões do fornecedor.
- Se a equipe usa CI/CD, testes e análise estática bem configurados, verificar primeiro se eles cobrem o que o agente gera antes de adicionar novas camadas.

## 6. Pontos para aprofundamento

*Interpretação da IA.*

- Ler os textos originais de Bemer (1968) e de Cusumano sobre fábricas de software, para comparar as condições históricas com as atuais.
- Ler o relato de Lauren Tan (10.000 pull requests por mês) e as seções finais do artigo, que não estão no material recebido.
- Estudar verificação formal aplicada à saída de agentes, e até onde ela é viável em código comum.
- Comparar as fábricas publicadas por OpenAI e Ramp com os próprios processos, identificando o que é ferramenta e o que é prática de engenharia.

## 7. Conteúdo integral

<!-- COLAR AQUI O TEXTO ORIGINAL -->

## 8. Referências

- Gergely Orosz, "Fábricas de software" (edição do The Pragmatic Engineer, 2026-12-08). O título desta nota foi composto pelos temas, pois o título original não foi informado.
- Referências citadas no texto, sem detalhes bibliográficos no material recebido: artigo de Bob Bemer (1968), "A economia da produção de software"; artigo de Douglas McIlroy (OTAN, 1968), "Componentes de software produzidos em massa"; "Conceitos e Práticas de Fábrica no Desenvolvimento de Software", de Michael A. Cusumano; relatório do Departamento de Defesa dos EUA (2018); "Ralph Wiggum como engenheiro de software", de Geoffrey Huntley (2025); artigos sobre a fábrica de software da OpenAI e da Ramp; artigo sobre por que fábricas de software falham.

## 9. Histórico

- 2026-12-28: capturado e processado em modo manual.
- Data lida como 08/12/2026 (formato brasileiro, dia/mês), ou seja, 8 de dezembro de 2026. Conferir na fonte.
- O texto recebido está em português, e a fonte original provavelmente está em inglês. Conferir a tradução ao colar o original.
- Título não informado no pedido. O título desta nota foi composto pelos temas e deve ser conferido contra a edição original.
- URL salva sem os parâmetros de rastreamento. É um link da caixa de entrada do Substack e pode exigir login.
- Material incompleto: o texto termina na seção "4. Os fornecedores começam a vender fábricas de software", no meio da seção. Faltam as seções finais anunciadas no sumário (relato de Lauren Tan, ciclos ocultos, ignorar a ideia de fábrica).
- Grafia do sobrenome de Bemer varia no texto ("Bemer" e "Bremer"). Esta nota usa "Bemer".
- Pendente: colar o texto integral da fonte na seção 7 e mudar `content_status` para `complete`.
