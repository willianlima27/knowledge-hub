co---
id: "KN-2026-00009"
type: "article"
title: "Como a Spotify reduziu em 90% os tokens do Claude delegando leitura e escrita a um modelo mais barato"
author: "ByteByteGo"
source: "ByteByteGo"
source_type: "newsletter"
source_url: "https://substack.com/inbox/post/224773882"
published_at: 2026-12-09
captured_at: 2026-12-28
main_category: "Artificial-Intelligence"
categories: ["Artificial-Intelligence", "Programming", "Software-Architecture"]
tags: ["agentes-de-ia", "claude-code", "tokens", "roteamento-de-modelos", "spotify", "backstage", "ferramentas-de-desenvolvimento", "newsletter"]
keywords: ["Spotify", "Portal", "Backstage", "AiKA", "modes", "bulk-reader", "code-writer", "Shunt", "PreToolUse", "hooks", "skills", "roteamento de modelos", "agentic loop", "context window", "Gemini 2.5 Flash", "MCP", "tokens de entrada e saída"]
relevance: "high"
status: "new"
content_status: "incomplete"
processing_method: "manual"
---

# Como a Spotify reduziu em 90% os tokens do Claude delegando leitura e escrita a um modelo mais barato

## 1. Resumo executivo

Segundo a fonte, um agente de programação pode gastar milhares de tokens só lendo arquivos antes de alterar uma linha de código, e outros milhares gerando testes ou configurações que seguem exemplos existentes. A Spotify manteve o Claude como agente principal e enviou tarefas de leitura e escrita em massa a um modelo mais barato, por meio do Portal, uma plataforma de desenvolvedor construída sobre o Backstage. O texto afirma que isso reduziu em cerca de 90% os tokens do Claude nos cenários de leitura em massa. A implementação usa dois "modes" (um leitor e um escritor), scripts locais, hooks e skills, empacotados em um plugin chamado Shunt. O próprio texto aponta limites: o resumo não substitui o código-fonte para edições, e a delegação não serve para depuração, decisões de arquitetura nem código crítico para segurança.

## 2. O que é importante entender

- Em um agente de código, o consumo de tokens depende do caminho que o modelo percorre pelo repositório, não da dificuldade da tarefa. Uma pergunta curta pode gerar uma entrada grande.
- Tokens de entrada representam o material dado ao modelo; tokens de saída, o que ele gera. Gerar centenas de linhas repetitivas custa tokens de saída mesmo quando a tarefa é simples.
- A Spotify separou decisões exigentes (como investigar um bug de concorrência intermitente) de tarefas limitadas de leitura ou escrita em volume (como extrair nomes de métodos de acesso ao banco em vários arquivos).
- Um "mode" é uma configuração nomeada de agente: instruções, modelo, comportamento e, opcionalmente, ferramentas. Não treina um modelo novo.
- O Portal define dois modes, ambos com temperatura 0,2: o bulk-reader, para análise focada de arquivos fornecidos, e o code-writer, para gerar código de forma previsível.
- O bulk-reader recebe uma pergunta e caminhos de arquivos. Um script local lê os arquivos, empacota o conteúdo em tags XML por arquivo e devolve ao Claude apenas a resposta do worker. O conteúdo bruto não entra no contexto principal.
- O worker é instruído a devolver achados concisos e estruturados que respondam só à pergunta. A compressão é seletiva e pode perder informação; para editar, o Claude lê o trecho original.
- O code-writer recebe uma especificação e um arquivo de referência, que mostra estilo, imports, fixtures e organização do projeto. Ele devolve código sem prosa e pode gravar o resultado direto no disco, sem que o conteúdo passe pelo Claude.
- A primeira versão colocava regras de roteamento no CLAUDE.md, mas o Claude podia ignorá-las. A versão posterior usa o plugin Shunt, com hooks, scripts e skills.
- Um hook PreToolUse bloqueia leituras completas de arquivos acima de um limite configurável (padrão de 350 linhas) e direciona o Claude ao bulk-reader. Leituras com offset ou limit passam. Um segundo hook cobre comandos de shell comuns que leriam arquivos grandes.
- Segundo a fonte, em um monorepo Java de cerca de 162 mil linhas, um arquivo grande usou 33.684 tokens do Claude sem o Shunt e 5.737 com ele. Arquivo-fonte mais teste passaram de 75.990 para 4.148. A média de economia em leitura em massa ficou em torno de 90%.
- A economia para o Claude não é a economia total: o worker ainda processa a entrada inteira. Preço de entrada e saída, chamadas repetidas e cache determinam o custo real.
- A fonte aponta três limites: resumos com números de linha pouco confiáveis; análise rasa que perde bugs sutis de thread safety; e latência extra a cada viagem pelo Portal, o que pode tornar pequenos arquivos mais lentos.

## 3. Principais aprendizados

- Roteamento de modelos pode acontecer dentro de uma mesma sessão: a tarefa de leitura pode ir para um modelo barato, enquanto a análise e a edição ficam com o modelo principal.
- Separar a entrada que chega ao agente principal da entrada que o worker processa é a principal alavanca de economia de contexto.
- Uma instrução em arquivo de projeto não é uma garantia de comportamento. Hooks dão controle determinístico sobre chamadas de ferramenta.
- Resumos servem para localizar, não para editar. O código original continua necessário como evidência antes de qualquer alteração.
- Código gerado pode compilar e ainda testar o comportamento errado. A verificação continua obrigatória.
- Medir só os tokens do agente principal conta apenas parte da história. O custo total inclui o worker e as chamadas adicionais.

## 4. Conceitos relevantes

| Conceito | Significado |
|---|---|
| Loop agêntico | Ciclo de coletar informação, agir e verificar resultados, repetido pelo agente |
| Janela de contexto | Conjunto de instruções, histórico, arquivos e saídas de comando disponíveis para uma resposta |
| Roteamento de modelos | Decisão de qual modelo executa cada tipo de tarefa |
| Mode (AiKA, Portal) | Configuração nomeada de agente, com instruções, modelo, comportamento e ferramentas opcionais |
| Bulk-reader | Mode para análise focada de muitos arquivos, devolvendo uma resposta compacta |
| Code-writer | Mode para gerar código seguindo um arquivo de referência e uma especificação |
| Hook PreToolUse | Ponto de extensão do Claude Code que inspeciona uma chamada de ferramenta antes de executá-la e pode bloqueá-la com um motivo |
| Skill (Claude Code) | Pacote de instruções para um fluxo específico, carregado quando invocado |
| Shunt | Plugin que reúne hooks, scripts e skills para a delegação |

## 5. Aplicações práticas

*Interpretação da IA, a partir do texto. Não são práticas descritas pela fonte.*

- Antes de delegar, definir uma pergunta fechada e verificável (quais métodos escrevem no banco, quais campos um arquivo valida). Perguntas abertas tendem a gerar resumos genéricos.
- Usar um limite de tamanho por hook só se for medido: o texto mostra que contar linhas é uma aproximação, porque tokens por linha variam bastante em código gerado ou denso.
- Para geração de testes ou configurações repetitivas, fornecer um arquivo de referência do próprio projeto e validar o resultado com testes e revisão.
- Medir o custo total por tarefa (entrada, saída, chamadas extras, latência) em vez de medir só os tokens do agente principal, antes de adotar a delegação.
- Manter fora da delegação depuração, decisões de arquitetura e código crítico para segurança, como o próprio fluxo da Spotify faz.
- Preferir regras aplicadas por hook ou script a instruções em arquivos de projeto, quando o comportamento precisa ser garantido.

## 6. Pontos para aprofundamento

*Interpretação da IA.*

- Ler o repositório do plugin Shunt e a documentação de hooks do Claude Code para confirmar o comportamento de PreToolUse e os detalhes de configuração.
- Medir em um projeto próprio a relação entre tokens poupados e tokens gastos pelo worker, incluindo cache e preços de entrada e saída.
- Avaliar se um modelo barato perde bugs que o modelo principal encontra, usando um conjunto de tarefas com respostas conhecidas.
- Estudar como o roteamento de modelos se combina com critérios de escalonamento, como o caso de revisão por modelo mais caro quando o worker falha.
- Comparar o modelo de "modes" do Portal com configurações equivalentes em outras plataformas, para entender o que é específico da Spotify.

## 7. Conteúdo integral

<!-- COLAR AQUI O TEXTO ORIGINAL -->

## 8. Referências

- Newsletter ByteByteGo, edição publicada em 2026-12-09 (data lida como dia/mês, 9 de dezembro de 2026). O título desta nota foi composto pelos temas, pois o título original não foi informado.
- Referências citadas no texto, sem detalhes bibliográficos: plugin Shunt e repositório de avaliação (Spotify); documentação de hooks do Claude Code (PreToolUse); Portal by Spotify, plataforma baseada no Backstage.

## 9. Histórico

- 2026-12-28: capturado e processado em modo manual.
- Data lida como 09/12/2026 (formato brasileiro, dia/mês), ou seja, 9 de dezembro de 2026. Conferir na fonte.
- Título não informado no pedido. O título desta nota foi composto pelos temas e deve ser conferido contra a edição original.
- URL salva sem os parâmetros de rastreamento. É um link da caixa de entrada do Substack e pode exigir login.
- Bloco patrocinado sobre memória com Redis presente no texto recebido. Não foi analisado nem incluído nas seções de análise.
- Modelo de worker citado como Gemini 2.5 Flash nos exemplos da fonte.
- Os números de economia vêm do repositório do plugin, citado pela fonte, e não foram verificados aqui.
- Pendente: colar o texto integral da fonte na seção 7 e mudar `content_status` para `complete`.
