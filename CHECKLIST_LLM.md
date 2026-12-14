# Checklist de relato de estudos com LLM

Aplicação ao estudo do checklist de Baltes et al., *Guidelines for Empirical Studies in Software Engineering Involving Large Language Models* (Empirical Software Engineering, 2026; checklist em <https://llm-guidelines.org/checklist/>, versão 2026.09).

Cada item traz a situação no estudo e onde ela aparece: seção do artigo (§) ou arquivo deste repositório. Os itens que só valem para certos tipos de estudo (ajuste fino, agentes, recuperação de contexto etc.) aparecem com a razão de não se aplicarem.

Situações: **Cumprido**; **Parcial** (cumprido em parte, com o que falta dito na linha); **Não cumprido** (com o motivo); **Não se aplica** (com o motivo).

## LLMs envolvidos no estudo

| Modelo | Papel | Onde está descrito |
|---|---|---|
| gpt-oss-120b (OpenAI, pesos abertos), pela API da Groq | Objeto do estudo: gerou as sugestões entregues aos revisores na condição assistida | §4.3; `cenarios/C<n>/sugestoes/` |
| Gemini 3.8 Flash (Google) | Gerou sugestões no piloto com o Defects4J; substituído pelo gpt-oss-120b em 10/11/2026 | §4.2, §4.3; `piloto/unidades/saidas/` |
| Claude Opus 5.5 (Anthropic) | Anotador: propôs uma classificação das alegações dos revisores, vista por um dos preparadores antes de classificar. Também foi assistente na escrita dos *scripts*, na revisão do texto e na conferência dos DOIs | §4.6.1, §5.5, Declaração de Uso de IA; `dados/coleta/cego/alegacoes_proposta.csv` |
| Claude Sonnet 5.5 (Anthropic) | Sorteio dos revisores entre os códigos R1 a R4 | §4.1; `dados/sorteio.md` |

Nenhum LLM julgou os apontamentos: a correção foi decidida por dois preparadores humanos contra um oráculo fixado antes da coleta (§2.2, §4.5).

## 1. Declarar o uso (*Declare Usage*)

| Item | Situação | Onde |
|---|---|---|
| Declarar todo uso de LLM: qual modelo, como e onde | Cumprido | §4.1, §4.2, §4.3 e Declaração de Uso de IA; tabela acima |
| Declarar o propósito, as tarefas automatizadas e o benefício esperado | Cumprido | §1 e §4.3 (sugestões da condição A); Declaração de Uso de IA (tarefas do Claude) |

## 2. Versão do modelo (*Model Version*)

| Item | Situação | Onde |
|---|---|---|
| Versão exata, configuração e data de execução | Cumprido para o gpt-oss-120b: `openai/gpt-oss-120b`, 10/11/2026, raciocínio *medium*, limite de 6.800 *tokens*, temperatura e *top-p* nos padrões da API; cada `.json` guarda o modelo devolvido e o `system_fingerprint`. Parcial para o Claude: modelo e período (outubro a dezembro de 2026) declarados, configuração não registrada | §4.3; README, bloco 5; Declaração de Uso de IA |
| Parâmetros padrão e justificativa da escolha do modelo, incluindo os comparados no piloto | Cumprido: troca do Gemini 3.8 Flash pelo gpt-oss-120b por ter pesos abertos, poder ser executado por terceiros e responder em segundos | §4.2, §4.3 |
| *Checksums* e propriedades do modelo; limites de reprodutibilidade de ferramentas comerciais | Parcial: o modelo foi usado pela API, sem acesso aos pesos servidos, então não há *checksum*; registram-se o modelo devolvido e o `system_fingerprint`. O limite de reprodução exata está declarado | §4.6.4; `.json` das respostas |
| Ajuste fino (*fine-tuning*) | Não se aplica: nenhum modelo foi ajustado | — |
| Quantização | Não se aplica: os autores não quantizaram o modelo; o que o provedor serve não é informado pela API | — |

## 3. Desenho (*Design*)

| Item | Situação | Onde |
|---|---|---|
| Arquitetura da ferramenta baseada em LLM | Cumprido: não há ferramenta; o modelo é chamado diretamente, uma requisição por execução | §4.3; `piloto/unidades/gerar_sugestoes.py` |
| Tipo de *prompting* e reuso do *prompt* | Cumprido: duas instruções *zero-shot*, as mesmas para os quatro cenários | §4.3 |
| Declarar uso direto, sem pré nem pós-processamento | Cumprido: só a numeração das linhas antes e o texto final da resposta depois. O *script* repete a chamada se a resposta vier cortada (até três vezes); nas 60 execuções isso não ocorreu (`finish_reason` = `stop` em todas) | §4.3; `gerar_sugestoes.py` |
| Publicar todos os *prompts* com exemplos reais | Cumprido | `cenarios/prompt_sistema.txt`, `cenarios/prompt_generico.txt`, `apendices.md`; entradas em `cenarios/C<n>/C<n>_numerado.txt` |
| Montagem dinâmica do *prompt* | Cumprido: a instrução vai como mensagem de sistema, e o código numerado como mensagem do usuário | `gerar_sugestoes.py` |
| Justificar as escolhas, dizer como o modelo foi hospedado e acessado, e relatar o desenvolvimento dos *prompts* | Cumprido: hospedagem (API da Groq), escolha do modelo e motivo da instrução genérica (o modelo restrito ao Javadoc não produziu falsos positivos nos pilotos) estão no artigo; cada instrução teve um único texto, o publicado, sem versões intermediárias | §4.3; `cenarios/prompt_sistema.txt`, `cenarios/prompt_generico.txt` |
| Publicar o código sob licença aberta | Cumprido: *scripts* sob MIT | `LICENSE` |
| Exemplos no *prompt* (*few-shot*) | Não se aplica: as instruções são *zero-shot* | — |
| Compartilhamento restrito | Não se aplica: *prompts*, código e respostas estão publicados por inteiro | — |
| Arquivos de contexto | Não se aplica ao gpt-oss-120b. Para o Claude, nenhum arquivo de contexto (como `CLAUDE.md`) foi usado; a ferramenta manteve apenas notas automáticas de memória | Declaração de Uso de IA |
| Uso de ferramentas e agentes | Não se aplica: o gpt-oss-120b foi chamado sem ferramentas nem agentes | §4.3 |
| Recuperação ou ampliação de contexto | Não se aplica: cada requisição contém só a instrução e o código | §4.3 |
| *Harness* de avaliação | Cumprido: `cenarios/gerar_lote.sh` chama `gerar_sugestoes.py` para as três configurações; funciona com qualquer modelo servido pela API da Groq | README, bloco 3 |
| Infraestrutura sensível a latência | Não se aplica: as sugestões foram geradas antes da sessão e entregues como texto estático; a latência do modelo não entra nas medidas | §4.3 |
| Combinação de modelos | Não se aplica: um único modelo gerou as sugestões | — |
| *Prompts* longos | Não se aplica: cerca de 1.100 *tokens* de entrada por requisição | `gerar_sugestoes.py` |
| *Prompts* escritos por participantes | Não se aplica: os revisores não interagiram com o modelo | §4.3 |

## 4. Registros das interações (*Traces*)

| Item | Situação | Onde |
|---|---|---|
| Registros completos das interações (*prompts* e respostas) | Cumprido para o gpt-oss-120b: as 60 respostas íntegras da API, com raciocínio, uso de *tokens* e data, e as 3 do piloto com o Gemini. Não cumprido para o Claude: as conversas não são publicadas; publica-se o produto usado no estudo, a proposta de classificação | `cenarios/C<n>/sugestoes/`; `piloto/unidades/saidas/`; `dados/coleta/cego/alegacoes_proposta.csv` |
| Formato nativo descrito | Cumprido: cada `.json` traz a resposta completa da API (formato *chat completions*) e campos de registro descritos no README | README, bloco 5 |
| Formato aberto de rastreamento (OpenTelemetry, OpenInference) | Não cumprido: usou-se o JSON da própria API, suficiente para chamadas isoladas, sem agentes | — |
| Registros de agentes (interação humana, ações, planos) | Não se aplica: nenhum agente foi usado no estudo | — |
| Compartilhamento restrito de registros | Não se aplica: nada foi omitido das respostas do modelo | — |

## 5. Benchmarks e métricas (*Benchmarks & Metrics*)

| Item | Situação | Onde |
|---|---|---|
| Justificar as métricas e discutir sua validade, sobretudo de construto | Cumprido: EDE de Fagan complementada pelo VPP, porque a EDE não penaliza apontamentos incorretos; eficiência líquida descontando a verificação das sugestões | §2.4, §4.5, §4.6.1 |
| Definição operacional do fenômeno e estrutura do conjunto de casos | Cumprido | §2.4, §4.2 (Tabela 2) |
| Conjunto de casos novo: fontes, datas e prevenção de contaminação | Cumprido: cenários escritos em novembro de 2026, depois do corte de conhecimento do modelo (junho de 2024), que não estavam publicados quando o modelo foi executado. Não se usaram *canary strings* | §4.2, §4.6.1 |
| Capacidades confundidas e análise de erro com frequências | Cumprido: frequência de cada tipo de erro do modelo; os 27 falsos positivos da instrução genérica são descritos por tipo, sem contagem por tipo | §5.5; `dados/coleta/modelo_bruto.txt` |
| Justificar a amostragem dos problemas e discutir a generalização | Cumprido: quatro cenários construídos, e não amostrados, que não se generalizam a código maior nem a outros tipos de defeito | §4.5, §4.6.3, §5.8 |
| Justificar o número de repetições | Parcial: cinco execuções por configuração, número limitado pela cota gratuita diária da API; não houve análise de poder nem de convergência | §4.3 |
| Repetir execuções e relatar a distribuição | Cumprido: estabilidade de cada defeito nas cinco execuções | §5.5 (Tabela 6) |
| Distribuição das avaliações por item, com mais de um avaliador | Cumprido: rótulos de cada preparador por alegação e por saída do modelo | `dados/coleta/cego/` |
| Não afirmar mais do que foi verificado | Cumprido | §5.7 |
| Linha de base tradicional ou ingênua | Não cumprido: não se comparou o modelo a uma ferramenta de análise estática nem a uma linha de base ingênua. O foco do estudo é o efeito da lista sobre o revisor, e a linha de base desse efeito é a condição H | §4.1 |
| Estatística inferencial ao comparar modelos | Não se aplica: um único modelo | — |
| Latência nos resultados | Não se aplica: ver o item de latência no bloco 3 | — |

## 6. LLM aberto (*Open LLM*)

| Item | Situação | Onde |
|---|---|---|
| Incluir linha de base de pesos abertos quando o estudo usa modelos comerciais | Não se aplica ao tratamento: o modelo estudado já é de pesos abertos (gpt-oss-120b, Apache 2.0). O Claude, comercial, não gerou dado do tratamento; sua proposta de classificação foi comparada a um avaliador humano, e não a outro modelo | §4.3, §5.5 |
| Linha de base aberta reproduzível a partir do material | Cumprido: *prompts*, *script*, parâmetros e respostas publicados; o texto exato não se reproduz, porque a geração é estocástica | §4.6.4; README, bloco 3 |

## 7. Validação humana (*Human Validation*)

| Item | Situação | Onde |
|---|---|---|
| Definir o construto medido e o instrumento | Cumprido: regra de correspondência e rótulos fixados antes da coleta; planilhas cegas publicadas | §4.5; `dados/coleta/cego/` |
| Validar as saídas do LLM contra humanos, com agregação e concordância | Cumprido: as 60 saídas do gpt-oss-120b foram classificadas por dois preparadores (acordo de 67 em 71, κ = 0,919), com consenso registrado | §5.5; `kappa.py modelo` |
| Quando um LLM faz o papel de humano, justificar e relatar a concordância modelo–humano | Cumprido: a proposta do Claude não substituiu os corretores; comparada ao preparador que não a viu, concordou em 19 de 20 alegações (κ = 0,921) | §4.6.1, §5.5; `kappa.py proposta` |
| Discutir e controlar fatores de confusão | Cumprido: o preparador que viu a proposta repetiu os seus 20 rótulos, e o artigo trata o κ entre corretores como concordância da proposta com um julgamento humano independente | §4.6.1 |
| Quantas propostas do LLM foram aceitas e como foram modificadas | Cumprido: 20 de 20 rótulos aceitos sem modificação pelo preparador que viu a proposta | §5.5 |
| Prever a validação humana desde o início | Cumprido: a classificação dupla e o kappa estavam no protocolo, antes da coleta | §4.5 |
| Perfil dos avaliadores em construtos subjetivos | Parcial: os avaliadores são os dois preparadores, graduandos da mesma disciplina; a classificação segue uma regra de correspondência fixada antes da coleta, e não um julgamento subjetivo | §4.1, §4.5 |

## 8. Limitações (*Limitations*)

| Item | Situação | Onde |
|---|---|---|
| Vazamento de dados e seu impacto | Cumprido: motivou a troca do Defects4J por cenários próprios | §4.2, §4.6.1 |
| Limitações, incluindo não determinismo e generalização | Cumprido | §4.6, §5.7, §5.8 |
| Dizer se a generalização entre modelos ou ao longo do tempo foi avaliada | Cumprido: não foi avaliada; um modelo, executado em uma data | §4.6.3, §5.8 |
| Mitigações | Cumprido: pacote de replicação, validação humana dupla, repetição das execuções e leituras alternativas dos resultados | §4.6, §5.3; este repositório |
| Justificar o uso de LLM frente ao custo | Cumprido: o modelo é o objeto do estudo; as execuções cabem na cota gratuita | §4.3 |
| Dados sensíveis e governança | Cumprido: revisores identificados só por código; o vínculo entre código e pessoa não é publicado | §4.1; README, bloco 4 |
| Compartilhamento restrito: exemplos representativos | Não se aplica: nada foi retido | — |
