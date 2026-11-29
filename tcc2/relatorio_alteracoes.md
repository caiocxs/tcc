# Relatório de alterações: TCC, slides e roteiro de falas

Data: 2026-11-24. Nada foi commitado.

## 0. Como ler

- **TCC (`tcc_2_adapted.tex`)**: texto novo ou reescrito está em vermelho (`\novo{...}`, 66 trechos) e texto apagado está riscado (`\antigo{...}`, 44 trechos). É a convenção que já estava definida no preâmbulo (linhas 45-48). Para voltar tudo ao preto, basta trocar a definição de `\novo` por `\newcommand{\novo}[1]{#1}`.
- **Slides e falas**: sem cor. Tudo o que mudou está listado nas seções 3 e 4.
- **Como cheguei aqui**: seis leitores em paralelo (quatro sobre o TCC por trechos, um sobre slides e falas, um sobre o repositório do SemGrep), mais minha verificação direta em:
  - 141 resumos de validação cruzada em `logs/crossval`;
  - o código (`crossval.py`, `synthesize.py`, `split.py`, `gate.py`);
  - os PDFs das fontes (KNighter, Hou et al., RepoAudit).

## 1. Resumo em cinco linhas

1. O CWE-415 estava tratado como "aprovado" em vários pontos. Agora: **CWE-416 é o único com dobras aprovadas pelo *gate*** (2 de 5 sementes, de forma instável); o **CWE-415 só supera a regra tradicional em *recall* e F1** e nunca foi aprovado.
2. O *recall* de 89,2-100% do CWE-416 é a **média das cinco dobras por semente**. A dobra que de fato passou no *gate* teve **57,14%**.
3. Vários números do TCC não batiam com os logs ou com as fontes (CWE-457, `pairs` no CWE-415, KNighter, etc.). Foram corrigidos.
4. O protocolo omitia que o `git/git` é dividido em treino e teste por semente, e que o `diagnose` existe. Ambos foram descritos.
5. Slides e roteiro foram alinhados ao TCC, com uma seção nova de trabalhos relacionados e medições extras de diagnóstico como trabalho futuro.

## 2. TCC: o que foi adicionado ou alterado

### 2.1 CWE-415, aprovação e hipótese

| Onde | Mudança |
|---|---|
| Resumo e Abstract | O CWE-415 não aparece mais como aprovado: "apenas o CWE-416 teve dobras aprovadas (2 de 5 sementes); o CWE-415 nunca foi aprovado". Corrigida a causa por CWE: CWE-401/415/476 são limite da linguagem de padrões; CWE-457 é limitação do motor *taint*. Recall passa a ser "médio por semente". "Históricos de *commits* reais" e "aplicação prática em projetos de código aberto" viram "avaliação de falsos positivos em código real (`git/git`)". |
| 1.3.2 (Objetivo 1) | Acrescentado que limites análogos da linguagem de padrões foram documentados para CWE-401/415/476, e não só o CWE-457. |
| 1.3.2 ("nove em cada dez") | "Ao menos nove em cada dez" era falso (mínimo 89,2%). Agora: média das cinco dobras, 89,2-100%; a dobra aprovada detectou 57,14%. |
| 1.3.3 (Hipótese) | Removido resíduo de rascunho ("evidência mais direta do que a disponível na primeira redação"). Qualificado: somente o CWE-416 foi aprovado; no CWE-415 a superioridade se restringe a *recall* e F1. |
| 3.4.5 item (ii) | "Nunca atingiu simultaneamente recall e taxa de alerta" passa a "nunca satisfez simultaneamente os **três** critérios do *gate*" (há dobra do CWE-415 com recall 1,0 e 0,008 alertas/KLOC, mas com 120 FP no Juliet). |
| 3.4.6 | Novo parágrafo de ressalva: a comparação mede só taxa de detecção; o recall sintetizado é média das dobras; o CWE-415 nunca foi aprovado. |
| Conclusão 4.1 | Resposta: "sim" para o CWE-416; "apenas em parte" para o CWE-415; "não demonstrada" para as outras três. Hipótese: não refutada no CWE-416 e, só quanto a recall e F1, no CWE-415. |
| Conclusão 4.3 (limitações) | Mesmo qualificador para o CWE-415. |

### 2.2 Recall médio por semente contra dobra aprovada

- **Tabelas 4 e 5 (legendas)** e **3.4.3 (parágrafo novo)**: a dobra aprovada de cada uma das duas sementes teve 57,14% de recall e 0,03-0,04 alertas/KLOC, medidos na parte de teste do repositório.
- **3.4.3 (explicação da aprovação)**: o que decidiu a aprovação foi a taxa de alerta ≤0,1/KLOC, e não a contagem de FP. Exemplo verificado: a semente 2 de `pairs` tem menos FP (84) que a semente 1 (138) e zero aprovação.
- **3.4.3 (efeito do `guard`)**: suavizado. O total de dobras aprovadas é o mesmo nas duas configurações (2 e 2); o ganho é de uma para duas sementes, e não deve ser lido como efeito estabelecido.

### 2.3 Números corrigidos contra os logs

| Local | Antes | Agora (verificado) |
|---|---|---|
| `pairs` no CWE-415 | "formato `yaml`, recall zerado" | formato **`form`** (não existe execução `yaml`+`pairs` do CWE-415) |
| CWE-457 (texto e Tabela 4) | 18,75% de recall, 288 FP, 0,22-0,48 alertas/KLOC | no teste: 21,4% (84 FP) e 3,6% (14 FP) por dobra; média por semente 5,0% e 0%; alertas 0-0,07/KLOC. Tabela 4: 0%-5,0%. 18,75% e 288 eram métricas de treino |
| CWE-457 (execuções) | "20 execuções" | 7 execuções concluídas, de 8 previstas |
| `field_correct` no CWE-416 (`form`) | "20 a 70 vezes o limite" | semente 1: 120-274 FP no Juliet e 0,02-0,07 alertas/KLOC (abaixo do limite); semente 2: ~72× o limite |
| `field_correct` no Combo C | "nenhuma diferença mensurável" | "diferença material"; a maior variação foi de 4,1 pontos percentuais |
| `field_correct` no CWE-415 | "mantendo recall semelhante" | recall de 12,7% para 4,6% (`formsearch`); o 63,8% para 20,6% é `yaml` com `example_mode=graph` |
| Variação entre sementes | "0% a 60%" (`form`+`field_correct`) | 0% a 54,3% (`form`+`pairs`, sem `field_correct`) |
| CWE-401 | "pior resultado entre os quatro CWEs" | comparável ao do CWE-476 em formato livre (23,9%) |
| Contagem de execuções | "120" | "mais de cem"; "única configuração aprovada" passa a "**de geração por LLM**" (a regra compilada passou 10/10 dobras); "jamais obteve" passa a "chegou a obter" |
| Tabela 4 | cabeçalho "Dobras aprovadas" | "Aprovação (sementes)"; Combo G explicado na legenda |
| Tabela 3 (legenda) | sem menção | Combo G é uma sondagem isolada com modelo remoto por API |

### 2.4 Método e protocolo (conferido no código)

- **3.2.7**: novo parágrafo. O `git/git` é dividido em 70% treino e 30% teste por *hash* do caminho + semente. A taxa de alerta que **aprova** é medida no treino; os valores reportados nas tabelas são do teste. "Estratificado" virou "agrupado" por variante.
- **3.2.3**: descrito o `diagnose`, um diagnóstico estrutural determinístico dentro do *gate*, sem LLM. Ele conta alertas na própria linha da fonte e detecta `pattern-not` inútil, que é o mesmo defeito atribuído ao modo `graph`.
- **3.2.1**: a coleta de históricos de *commits* integrava o desenho original e **não foi implementada**.

### 2.5 Trabalhos correlatos (conferido nos PDFs das fontes)

- **KNighter**: o "37 plausíveis, 92 bugs, 32,2% FP" misturava números. Correto: 90 relatórios, 61 verdadeiros (32,2% de FP); 92 bugs é o total no kernel (77 confirmados, 57 corrigidos, 30 CVEs). Limitações citam *buffer overflow* e ***use-after-free*** (o TCC dizia *uninitialized variable*). São 9 **funções utilitárias**, e não "sub-checkers".
- **Hou et al.**: removido "custo computacional pelos diversos agentes" (não está na fonte); a Tabela 2 passa a listar as limitações reais (dependência do LLM, amostra de verificação limitada, intervenção humana de 10-30 min por iteração).
- **RepoAudit**: a referência ao "agente de validação do pipeline proposto" aponta agora para o Agente #3 original e para o *gate* implementado.
- **Tabela 2, coluna "Este trabalho"**: foco (exemplos do Juliet), métricas (recall, precisão/F1, FP no Juliet, alertas/KLOC; custo removido porque não foi medido) e limitação (preenchida).

### 2.6 Trabalhos futuros: item (vii)

Ampliar as medições de diagnóstico para compreender o problema e as diferenças entre os casos (seção 5 deste relatório).

## 3. Slides: o que mudou

- **Nova seção "Trabalhos relacionados"** (2 slides): resumo dos três trabalhos e tabela comparativa com a linha "Este trabalho".
- **Arquitetura implementada**: dividida em dois slides (tópicos e diagrama ampliado).
- **Síntese por CWE**: dividida em "leitura" e "tabela". Bullets corrigidos ("alguma dobra aprovada, de forma instável"); CWE-457 passa a 0-5,0%.
- **CWE-416 supera a tradicional**: só o CWE-416 na tabela, com linha à parte para o CWE-415 marcada "nunca aprovado". Texto corrigido (cinco em cada seis casos).
- **CWE-416 evolução**: nota do asterisco (rodada de 2 sementes).
- **CWE-415 lição**: acrescentados "duas primeiras sementes" e a lição de que a variação entre sementes pode exceder o efeito de qualquer mecanismo.
- **Nossas combinações**: linha do **Combo F** (Phi-4-mini) e "3 bilhões" (estava "3 milhões").
- **Modo `graph`**: removido "Limite da linguagem YAML"; a "Causa" agora é a do TCC (não instrui o modelo a excluir a linha de liberação).
- **O que não funcionou**: duas frases quebradas reescritas (CWE-457 e CWE-401).
- **Conclusão**: não refutada no CWE-416; Objetivo 2 com o motivo; próximos passos incluem medições de diagnóstico.
- **Ferramenta SemGrep**: nota de rodapé com CWE-416/415 (únicos com regra no `r/c`).
- **Comentários do `.tex`**: orçamento de tempo recalculado (~22 min, contra o alvo de ~20).

## 4. Roteiro de falas: o que mudou

- Falas novas para os slides novos (trabalhos relacionados, arquitetura em dois, síntese em dois, combo F, lição do CWE-415, medições de diagnóstico, CWE-416 e 415 na comparação).
- Citações do TCC atualizadas para o texto novo (KNighter, Seção 4.1, item (vii)).
- **Páginas "No TCC" e das citações recalculadas contra o PDF final (84 páginas)**. A página impressa é igual ao índice contado a partir de zero no texto extraído. Figuras e tabelas renumeradas (Figura 13/14/15; Tabela 8 para o diagnóstico final).
- "15 minutos" virou "20 minutos"; a nota do apêndice agora diz que os slides de apêndice foram removidos do `.tex`.

## 5. Pontos extras: medições adicionais de diagnóstico

Propostas pelo leitor do repositório e enquadradas como **medições para compreender o problema e diferenciar os casos**, e não como correção de gargalo.

| # | Pergunta que responde | Instrumento novo | Dados já existem? | Esforço |
|---|---|---|---|---|
| 1 | Por que o CWE-415 chega a 76% de recall e nunca passa, e o 416 passa? | Por tentativa e dobra: qual critério falha e a distância ao limite; fronteira recall × alertas/KLOC por dobra | Sim (`attempts[].report` em `logs/synthesis`) | Baixo |
| 2 | Quanto da aprovação é ajuste ao `git/git` de treino? | `negative_rate` do treino contra o do teste, por dobra | Sim; separar o efeito da semente exige reexecutar | Baixo (alto para separar) |
| 3 | Quanto da variância é semente, dobra, configuração ou CWE? | Modelo misto sobre `folds[]`; correlação recall × ruído por dobra | Sim (`logs/crossval`) | Baixo |
| 4 | LLM, determinístico, grafo e regra tradicional erram os mesmos casos? | Matriz caso × abordagem por variante de fluxo do Juliet | Parcial (`detected_cases`/`missed_cases` no LLM); grafo e `r/c` pedem reexecução barata | Médio |
| 5 | O que separa os alertas de regra aprovada e reprovada no `git/git`? | Taxonomia causal (linha de `free`, laço, macro, parâmetro de saída...) com o extrator como oráculo e rotulagem manual amostral | Parcial (`negative_matches`); hoje há uma só revisão: 0 reais em 51 alertas | Médio |
| 6 | Qual o custo por regra aprovada e a repetição do corretor por formato/combo/CWE? | Registro de *tokens* em `llm.py` e `secondary_metrics.py` além do CWE-416 | Parcial (tempo e tamanho de *prompt* existem; *tokens* não) | Baixo (médio para *tokens*) |

## 6. Inconsistências encontradas e NÃO alteradas (decisão sua)

1. **"Estatisticamente superiores"** na pergunta de pesquisa, no objetivo geral e na hipótese: não há teste estatístico no TCC. Sugestão: "consistentemente superiores (em todas as sementes)", ou aplicar um teste.
2. **Seção teórica "Validação no mundo real" e "Custo"**: descrevem SFDR e custo em *tokens*/tempo, métricas que não aparecem nos resultados.
3. **Capítulo 3 (abertura e Seção 3.1)**: promete "cronograma" e "prazos" que não existem, e cita o Linux Kernel na fase 4 enquanto o *gate* usa o `git/git`.
4. **Modelos remotos**: há logs dos combos G, H e I (Groq, Gemini, OpenRouter), descritos só em parte (G). O TCC não menciona modelo remoto, o que pesa no Objetivo 3 (execução local). O **Combo A** consta na Tabela 3 sem nenhum log; o B tem um.
5. **Repetição do corretor**: o TCC diz "em boa parte das execuções... até cinco das seis"; `docs/experiments.md` registra 6,9% das tentativas (12/175) na configuração de cinco sementes, e o papel `history` sem efeito.
6. **Slide "O problema"**: cita "Yahoo, Stack Overflow e Receita Federal do Canadá", sem lastro no TCC (o texto cita só Durumeric).
7. **Slide da Conclusão** diz "alcançados"; o TCC diz "plenamente alcançados".
8. **Valores da regra tradicional** (17,4%, 66,7%, 28,7%, 0,364; 300 e 760 arquivos): não existem em `logs/` nem em `docs/`; só o TCC os tem, então não pude verificá-los.
9. **Pequenos**: "Clang Static Analyser" (o nome é *Analyzer*); sigla CFG usada para duas coisas; "Software e Quality" na referência do Hou; `cwe415` citado para mitigação do CWE-416; "(TEMPORARIO)" na legenda da Figura 2.

## 7. Erros meus durante o processo

- Troquei as páginas do roteiro usando um deslocamento errado (página impressa = índice menos 1). O correto é página impressa = índice contado a partir de zero. Corrigido e refeito contra o PDF final.
- Um número que eu mesmo tinha escrito (0,03-0,04 alertas/KLOC) era medido na parte de teste do repositório, enquanto a aprovação usa a parte de treino. Agora está dito.
- Afirmei antes que o `git/git` rodava inteiro como filtro fixo; o código mostra a divisão treino/teste por semente.
- O slide e a fala de trabalhos relacionados que escrevi herdaram os números misturados do KNighter. Corrigidos.

## 8. Verificações feitas

- **TCC**: compila em 84 páginas, sem erros e sem referências indefinidas. Restam apenas os dois avisos de largura que já existiam (Tabela 2 e Tabela 3).
- **Slides**: 26 páginas, sem estouro de altura nem largura.
- **Limite**: confirmei só pelo texto extraído do PDF; não consegui ver os slides renderizados como imagem. Vale abrir os slides alterados e o PDF do TCC para conferir o aspecto do vermelho e do riscado.

## 9. Segunda rodada (24/11, tarde)

Pedido: trocar tudo o que foi sugerido, exceto o "(TEMPORARIO)" da legenda da Figura 2; citar a fonte em todos os slides; e achar a fonte das empresas afetadas pelo Heartbleed. Marcação no TCC como antes: novo em vermelho, apagado riscado.

### 9.1 TCC

| Onde | Mudança |
|---|---|
| Pergunta de pesquisa, objetivo geral, hipótese e Conclusão 4.1 | "estatisticamente superiores" virou "consistentemente superiores" (não há teste estatístico no trabalho). |
| Tabela 4, linha do CWE-401 | Passa a mostrar o melhor resultado **local** (combo D, `yaml`, `graph`, 25,2-25,7%, 0 de 2). O 79,47% do Combo G (modelo remoto, 420 FP no Juliet) ficou só na legenda. |
| Tabela 3 (legenda) | Combos G, H e I explicados como sondagens com modelos remotos (Groq, Gemini, OpenRouter) fora das combinações locais; o Combo A não tem execuções registradas e o B tem uma execução isolada. |
| 3.2.3 (repetição do corretor) | "Em boa parte das execuções" virou "em parte": 12 das 175 tentativas (6,9%) na configuração `pairs` de cinco sementes (`docs/experiments.md`). |
| "Validação no mundo real" e "Custo" (teoria) | Frase nova: só alertas/KLOC foram medidos; SFDR não foi calculado e o custo em *tokens* não foi medido. |
| Abertura do Capítulo 3 e fases da metodologia | Saíram o "cronograma" e os "prazos" prometidos; a fase (1) avisa que o banco de *commits* não foi implementado; a fase (4) cita o `git/git` em vez do Linux Kernel. |
| Typos | "Analyser" virou "Analyzer" (4 ocorrências); "Software e Quality" virou "Software Quality". |
| 1.1 (Heartbleed) | Frase nova com as organizações expostas: Yahoo (Wilhelm, TechCrunch, 8/4/2014) e a Receita do Canadá, com ~900 números de seguro social extraídos (Williams, Computerworld, 14/4/2014). Duas entradas novas em `bibliografia.bib`. |

Não alterei: o "(TEMPORARIO)" (você vai trocar a figura); a sigla CFG, porque a tabela de abreviaturas já documenta o duplo uso; e o `\cite{cwe415}` na mitigação do CWE-416, que está correto (o texto diz "o conceito visto em CWE-415").

### 9.2 Fonte do Heartbleed (item 7 do relatório anterior)

- **Yahoo:** confirmado como exposto por Wilhelm (TechCrunch, 2014) e por Troy Hunt (2014).
- **Receita do Canadá:** confirmada como vítima, com ~900 números de seguro social extraídos, por Williams (Computerworld, 14/4/2014).
- **Stack Overflow:** **não achei nenhuma fonte** que o cite como vulnerável (Troy Hunt só diz que usam HAProxy para SSL). Saiu do slide e do TCC. Se você tiver uma fonte, é só indicar.

### 9.3 Slides

- **Linha "Fonte:" em 22 slides** (todos os de conteúdo): autor-ano para a literatura e "TCC, Seção X" para o que é nosso. O slide "Exemplo de regra SemGrep" já tinha a dele.
- **Citação inline nos bullets** dos slides que usam literatura externa: "O problema" (Durumeric, Wilhelm, Williams, Thomas, Chromium, Hou), "Ferramenta: SemGrep" (Hou), "Ferramenta: Juliet" (NSA CAS) e "Trabalhos relacionados" (Yang, Hou, Guo).
- Mudanças de conteúdo: "O problema" sem o Stack Overflow; "plenamente alcançados" na Conclusão (que ficou com 6 bullets); "consistentemente superiores" na pergunta e na hipótese; CWE-401 da tabela como no TCC.
- Ajustes de espaço para caber a fonte (itens da Conclusão mais curtos, bullets de "o que este trabalho muda" em uma linha). Os slides compilam sem estouro, e conferi no PDF que as 22 linhas de fonte e as 15 citações aparecem íntegras e sem sobreposição.

### 9.4 Roteiro de falas

- "Estatisticamente" virou "consistentemente" nas citações e nas falas; fala do CWE-401 e do slide "O problema" atualizadas (com as fontes citadas).
- Páginas recalculadas contra o PDF final (85 páginas), inclusive o `20-18` que tinha ficado errado na citação da hipótese.

### 9.5 Pendente

- **Valores da regra tradicional** (17,4%, 66,7%, 28,7%, 0,364): aguardam a tarefa 4 da sessão de medições.
- **Subseção "Por que o *gate* reprova"** e o item (vii) de trabalhos futuros: aguardam o relatório da sessão de medições.
- Nada desta rodada foi commitado.

## 10. Terceira rodada: medições de diagnóstico no TCC (24/11, noite)

A sessão de medições (repositório do SemGrep) terminou. O relatório dela está em `docs/medicoes_diagnostico.md` (no repositório do SemGrep), e as versões finais estão na árvore de trabalho de lá, sem commit. Conferi por conta própria os números centrais (critérios por CWE, os 88 arquivos C++ das variantes 81 a 84 do CWE-415, as quatro regras aprovadas com o mesmo conjunto de 72 casos e o η² por nível); todos batem.

### 10.1 O que entrou no TCC (em vermelho)

- **Nova Seção 3.4.7**, "Diagnóstico adicional: por que o *gate* reprova e de onde vem a variação" (p. 77 a 79), com a Tabela 10 (critérios do *gate* por CWE) e a Tabela 11 (variância por nível):
  - o recall não é o gargalo no CWE-416; falha em conjugar zero FP (8 de 25 dobras) e ruído ≤ 0,1/KLOC (2 de 25);
  - no CWE-415, 44 dos 272 casos (16%) são C++ gravado como `.c`, e o recall máximo de qualquer regra de C é 83,8%;
  - o ruído é propriedade da regra (98,5% a 99,7% da variância), e as quatro dobras aprovadas valem 0,050 a 0,058 alertas/KLOC no repositório inteiro;
  - **as quatro dobras aprovadas do CWE-416 detectam exatamente os mesmos 72 dos 138 casos**, os mesmos de uma regra escrita à mão, e o `guard` não aumentou as aprovações;
  - a configuração explica 53% do recall e 64% do ruído; a semente, de 4% a 9,5%.
- **Frase de ponteiro na Seção 3.4.3** para a nova subseção.
- **Item (vii) de trabalhos futuros** reduzido ao que ainda não foi medido (classificar os alertas, custo em *tokens*, separar o efeito da semente com reexecução).

### 10.2 Afirmações suavizadas (revise: contradizem uma frase anterior do trabalho)

As medições mostram que a semente explica pouco da variância (4% a 5%), muito menos do que a configuração (53%). Por isso suavizei, com o texto antigo riscado:
- **Seção 3.4.4** ("lição metodológica"): de "maior do que o efeito de qualquer mecanismo experimental avaliado" para "comparável ao efeito de mecanismos experimentais isolados", com a ressalva sobre a configuração.
- **Seção 4.2, contribuição (3)**: passa a "em casos específicos", com a mesma ressalva.
- **Slide do CWE-415 e fala correspondente**: a mesma suavização.
Se preferir manter as frases originais, é só reverter esses três pontos; a nova subseção continua valendo.

### 10.3 Apêndice de falas

Nova entrada de consulta, "Diagnóstico adicional: por que o gate reprova (Seção 3.4.7)", para o caso de a banca perguntar por que cada CWE não passou. O slide do "Próximos passos" e a fala da Conclusão foram ajustados (o que já foi medido saiu da lista).

### 10.4 O que a sessão achou e eu NÃO coloquei no TCC (precisa da sua decisão)

1. **Os valores da regra tradicional não são reproduzíveis.** Com as cópias salvas dos pacotes oficiais (`p/security-audit`, `p/cwe-top-25`, `p/default`, `p/c`), a regra tradicional dá **0%** no CWE-416 (0 de 138 casos) e **4,4%** no CWE-415 (12 de 272, precisão 100%), contra 17,4% e 28,7% no TCC. A regra `function-use-after-free` não está em nenhuma cópia salva, e o `docs/experiments.md` do repositório já registrava 0% e 7,7% no recorte de teste da semente 0. A conclusão qualitativa (recall baixo da regra tradicional) se mantém, mas a Tabela 9 e o Resumo citam números que eu não consegui verificar. Para fechar, é preciso rodar o `r/c` atual do registro (o script aceita o YAML com `--rc-config`). Não alterei a Tabela 9.
2. **Contagens do *gate* ±10%:** a nova subseção já registra a ressalva.
3. **A frase "só o CWE-416 teve dobras aprovadas"** continua correta para o LLM, mas a sessão mostrou que o gerador determinístico `fixed_deref` (sem LLM) é aprovado em 10 de 10 dobras (ajustado ao treino da dobra 0, portanto não é um resultado retido). Está dito na nova subseção.

## 11. Quarta rodada: o modo *taint* e os dois tipos de limite (25/11)

### 11.1 TCC (em vermelho / riscado)

- **Nova Seção 2.2.1.7, "Modo *taint* do SemGrep"** (p. 31-33): papéis de fonte, sumidouro e desinfetante; `by-side-effect` e `focus-metavariable`; a regra aprovada do CWE-416 em forma simplificada, com o percurso do alerta e do desinfetante; os limites documentados do motor na edição *Community*; e a distinção pedida entre **limite da linguagem de padrões** (é possível *escrever* a condição?) e **limite do motor de *taint*** (o motor consegue *calcular* a condição escrita?), com o teste da regra escrita à mão.
- **Seção 2.2.1.6 corrigida:** a frase que atribuía o rastreamento de fluxo de dados às metavariáveis e reticências foi riscada ("e rastrear fluxo de dados"; "o que permite Data Flow") e passou a apontar para a nova seção.
- **Ponteiros:** na Seção 3.2.4 (primeiro uso de *taint* no capítulo 3) e na Seção 3.4.1, onde o fato do CWE-457 agora aparece como **comportamento observado que a documentação não descreve**, reproduzido na versão 1.178.0.
- **Três referências novas** em `bibliografia.bib`: `semgrep2026taint`, `semgrep2026taintavancado`, `semgrep2026dataflow` (documentação oficial, acesso em 25 nov. 2026).
- O TCC passou de 88 para 90 páginas; compila sem erro, sem referência indefinida; os dois *overfull* restantes são os de sempre (Tabelas 2 e 3).

### 11.2 O que foi conferido na documentação do SemGrep, e o que a documentação não diz

Confirmado (docs.semgrep.dev, páginas *Taint analysis overview*, *Advanced taint analysis techniques* e *Dataflow analysis engine overview*): os três papéis; `by-side-effect` exige `focus-metavariable`; a análise da edição *Community* é intraprocedural e toda chamada é opaca (interprocedural e entre arquivos são da edição *Pro*); **sem sensibilidade a caminho** (todos os caminhos potenciais, mesmo inviáveis); sem análise de ponteiros nem de formas; elementos de vetores não rastreados e contaminação por variável, não por objeto; construções sem suporte ignoradas em silêncio; metavariáveis da fonte e do sumidouro **não** são unificadas (só com `taint_unify_mvars`).

**Não encontrei na documentação** (por isso não está no TCC como fato documentado): que a análise seja "sensível ao fluxo" (o termo não aparece); como as condições de um `if` ou testes de nulo são tratadas; se uma declaração sem valor pode ser fonte. Este último foi testado por mim (versão 1.178.0): o padrão `$T $P;` casa as três declarações sem valor em modo de busca, mas em modo *taint* não há nenhum achado, nem com `by-side-effect: true` nem com `only`.

**Correção a uma explicação minha anterior:** eu havia dito que o mesmo ponteiro precisa aparecer na fonte e no sumidouro "pela metavariável". Pela documentação, o vínculo é a contaminação da própria variável, não a unificação do `$P`. O texto do TCC já está certo.

### 11.3 Slides

- **Novo slide 6**, "Modo *taint*: como o SemGrep rastreia um dado" (cinco conceitos com citação inline e dois mini-exemplos em C).
- **Novo slide 25**, "Dois tipos de limite do SemGrep" (tabela linguagem × motor e o teste da regra escrita à mão).
- Bullet do slide da ferramenta corrigido (dizia só "*sink*"; agora fonte e sumidouro).
- Slide "O que não funcionou" retitulado para "limites do SemGrep, não da busca", porque o CWE-457 é limite do motor e os demais não.
- 26 para 28 slides, sem *overfull*, 24 linhas de fonte íntegras. A apresentação ganha cerca de 1 min 45 s (a meta era 20 min).

### 11.4 Falas

Duas entradas novas, alinhadas aos slides; o trecho "a metavariável é assim que ele enxerga fluxo de dados" foi corrigido; a fala do slide "O que não funcionou" deixou de dizer que a causa é "a mesma nos três casos". **Todas as referências de página foram recalculadas** contra o PDF de 90 páginas (55 em linhas de seção e as citações literais), com conferência manual das que o localizador automático não acha.

### 11.5 Achado que contradizia o TCC: CWE-415 (resolvido, ver 11.6)

A documentação descreve `by-side-effect: only`, que **não contamina a própria ocorrência casada pela fonte**. Testei uma regra *taint* de `free` seguido de `free` no subconjunto rotulado do Juliet (272 casos de CWE-415), com o mesmo runner do *gate*:

| Fonte | Recall | Precisão | Falsos positivos |
|---|---|---|---|
| `by-side-effect: true` (estilo atual) | 83,8% (228/272) | 41,8% | 636 |
| `by-side-effect: only` | 41,9% (114/272) | 95,0% | 6 |

Em um arquivo sintético, a versão `only` marcou exatamente as três liberações duplas reais (sequência, ramo e laço) e nenhuma das corretas (inclusive `free` após `p = NULL` e ramos disjuntos).

Por variante de fluxo do Juliet, a regra `only` acerta **100% das 19 variantes dentro de uma função** (01 a 18 e 31) e **0%** das variantes 21, 22, 32, 34 (globais, ponteiro para ponteiro, uniões), 41 a 45, 51 a 54 e 61 a 68 (entre funções e arquivos) e 81 a 84 (C++ gravado como `.c`). Os 6 falsos positivos estão todos na variante 17 (laço `for`). A perda de recall coincide com limites **documentados do motor** (análise de uma função só, sem análise de ponteiros) mais o teto do C++.

**Consequência:** a Seção 3.4.5, item (vi), diz que o CWE-415 é limite da linguagem porque "nenhum operador" distingue "esta ocorrência" de "uma ocorrência posterior da mesma forma" e porque o motor "casa a ocorrência contra si mesma". O Resumo, o slide "O que não funcionou" e a fala repetem isso. Com a versão exigida pelo projeto (1.174 ou superior; testado na 1.178.0) essa explicação não se sustenta. Isso **não aprova** o CWE-415 (recall 41,9% abaixo do piso de 50%, e 6 FP contra zero exigido), mas muda a classificação: seria limite do motor (intraprocedural e ponteiros) somado ao C++, não da linguagem. *(Atualização: o ruído foi medido e os trechos foram reescritos; ver 11.6.)*

Observação relacionada: a documentação lista sumidouros `at-exit` (só na edição *Pro*), que talvez expressem a condição do CWE-401. Não testei, porque exige a edição *Pro*.

Arquivos do teste (fora dos repositórios): `C:\Users\carme\AppData\Local\Temp\claude\ea9db18b76ceecd6\25a4b821-6862-406f-9804-6dd14ce96b43\scratchpad\taint_test\` (`t415.c`, `t457.c`, `r_true.yaml`, `r_only.yaml`, `r457.yaml`, `juliet415.py`).

### 11.6 Rodada seguinte: ruído no `git/git` medido e CWE-415 reescrito (25/11)

**Medição 6** (repositório do SemGrep, `scripts/analysis/07_cwe415_by_side_effect.py`, regras em `results/diagnostico/t6_regras/`, saídas `t6_cwe415_*.csv`, texto em `docs/medicoes_diagnostico.md` seção 6; **não commitado**):

- **`git/git`:** 644 arquivos, 399.562 linhas, sem avisos de *timeout*. Regra `only`: **266 alertas, 0,666 por KLOC** (treino 0,485 a 0,721; teste 0,538 a 1,115 nas sementes 1 a 5). Regra `true`: 2.564 alertas, 6,42 por KLOC, da mesma ordem da mediana de 6,7 das regras sintetizadas.
- **Gate nas 25 dobras (lado do treino):** com `only`, recall ≥ 50% em 2, zero FP em 5, ruído ≤ 0,1 por KLOC em **0**, os três em **0**.
- **Leitura de 30 alertas sorteados:** nenhum é liberação dupla (12 liberam o campo e depois o objeto; 15 liberam um elemento por iteração de um laço; 3 reatribuem o ponteiro por parâmetro de saída de função). Classificação minha, e amostra, não taxa.
- **O gerador não podia achar `only`:** `prompts/semgrep_docs.md` só descreve `by-side-effect: true`, e a gramática do formato `form` (`src/pipeline/form.py`) força `true` na fonte e no desinfetante.

**Conclusão:** o CWE-415 continua reprovado, mas o motivo passa a ser o **motor** da edição *Community* (uma função só, sem sensibilidade a caminho nem a índice) somado a uma lacuna do contexto do gerador, e não a expressividade da linguagem.

**O que mudou no TCC (vermelho e riscado):** Resumo e *Abstract* (o CWE-415 passa ao motor); Seção 1.3.2 (retrospectiva do objetivo 1); tabela comparativa de limitações; Seção 2.2.1.7 (opção `only` e o CWE-415 como exemplo de limite do motor); Seção 3.4.5, item (vi) (título, parágrafo de abertura, item do CWE-415 e frase final); **nova Seção 3.4.8** com a Tabela 12; Conclusão (4.1); Contribuições (dois parágrafos); trabalhos futuros, item (vi) (novo: refazer a síntese com `only` no texto de documentação e na gramática do gerador, e avaliar a edição *Pro*). O TCC tem 92 páginas.

**Slides e falas:** slide "Não funcionou: limites do SemGrep, não da busca" (título e bullet do CWE-415), slide 25 (CWE-415 na coluna do motor), tabela dos trabalhos relacionados (linguagem: 401 e 476; motor: 415 e 457). Falas: citações trocadas, bullets do CWE-415, entrada de consulta nova (Seção 3.4.8) e **todas as referências de página recalculadas** de novo.

**O que não mudou:** "o CWE-415 nunca foi aprovado pelo *gate*" (continua verdadeiro); o recall de 43,3% a 76,3% e o F1 das regras sintetizadas; o teto de 83,8% por causa do C++.

**Decisões suas:**
1. A regra `only` foi escrita depois de conhecidos os resultados anteriores, sem ajuste no `git/git`; o TCC diz isso, mas avalie se a ressalva basta.
2. Refazer a síntese do CWE-415 com `only` no contexto do gerador (modelos de 30 bilhões locais, RAM livre) e testar a edição *Pro* (licença) são trabalho futuro; não fiz nenhum dos dois.
3. A documentação lista sumidouros `at-exit` (só *Pro*), que talvez expressem a condição do CWE-401; não testei, e o item (vi) de trabalhos futuros ainda trata o CWE-401 como limite da linguagem.

### 11.7 Separadores " -- " removidos (25/11)

A pedido seu, todo " -- " usado para separar trechos no TCC foi reescrito, no texto original e no novo: 64 trocas, cada uma com o ` --` riscado e a pontuação nova em vermelho (vírgula, dois-pontos, ponto e vírgula ou parênteses, conforme a frase). Ficam só a linha da capa "SENAC -- Serviço Nacional de Aprendizagem Comercial", os comentários do código, o `--` do TikZ, os intervalos numéricos (`43,3\%--76,3\%`) e os três já riscados antes. Nos slides e nas falas os separadores também saíram (capa, bullets e notas de rodapé). O TCC continua com 92 páginas, sem erro nem referência indefinida, e as referências de página das falas não mudaram.

### 11.8 Correção: o ruído do CWE-415 não é limite do motor (27/11)

Ao conferir o embasamento, testei regras escritas de outro jeito: restringir fonte e sumidouro a identificadores simples leva o `git/git` de 0,67 para **0,043 alerta/KLOC**; tratando também reatribuições e passagem por endereço, **0,015**, sem mudar nada no Juliet. O ruído era da forma da regra. As duas variantes foram escritas depois de ler os alertas do `git/git` (ajustadas a ele, não validadas em outro repositório). O que continua impedindo a aprovação é o *recall* (máximo de 41,9%, só dentro de uma função) e o falso positivo da variante 17 (laço que roda uma vez); mesmo sem ruído, 0 de 25 dobras passam.

Corrigido no TCC: Seção 2.2.1.7 (CWE-415 agora "não acompanha o fluxo entre funções"; o critério da regra escrita à mão passa a ser apresentado como critério do autor, não conclusivo); 3.4.5 (parágrafo de abertura do item vi e item do CWE-415); 3.4.8 (Tabela 12 com duas linhas novas, parágrafo novo sobre as variantes, conclusão reescrita); Conclusão 4.1; Contribuições 4.2; trabalhos futuros (validar a regra em outros repositórios). Slides: bullet do CWE-415, coluna do motor e critério da regra à mão. Falas: as mesmas correções, citações trocadas e páginas recalculadas (o TCC tem 94 páginas).

## 12. Quinta rodada: SFDR retirado (27/11)

**Pedido:** verificar se Li et al. citam uma fonte para o SFDR; se não citarem, retirar a seção inteira e cancelar a medição.

**O que a fonte diz:** o artigo tem duas versões, e **nenhuma das duas cita fonte para o SFDR**; nas duas ele é apresentado como métrica própria, sem atribuir o conceito de *false discovery rate* a outro trabalho.
- **v1 (27 jan. 2026):** dois autores leem até 10 alertas por ferramenta e projeto, e o SFDR é "#FPs amostrados / #amostrados" (Seção III-D, Tabela V, 385 alertas lidos). A descrição que estava no TCC correspondia a esta versão.
- **v2 (25 set. 2026):** o SFDR passa a usar rótulos do Codex sobre até 300 alertas por ferramenta e projeto (Tabela VII); a amostra manual de 10 fica só para a taxonomia de falsos positivos. A única referência por perto é Cochran (1977), para a estimativa por amostragem.

Correção minha: na primeira resposta desta rodada eu disse que a descrição do TCC não correspondia ao artigo. Isso valia só para a v2; li a v2 primeiro porque o endereço sem versão redireciona para ela.

**Bibliografia:** a entrada `li2026llmbased` em `bibliografia.bib` apontava para `arxiv.org/pdf/2601.19239`, que hoje abre a v2. Passou a apontar para a v1 (`abs/2601.19239v1`, nota "Versão 1, de 27 jan. 2026"). Ela não é citada no `tcc_2_adapted.tex`, então não aparece nas referências deste PDF; a mudança vale para `tcc.tex` e `tcc_feedback.tex`, que a citam.

**Alterado em `tcc_2_adapted.tex`:**

| Onde | Mudança |
|---|---|
| 2.2.5 (abertura das métricas) | "Validação no mundo real" riscada da lista de métodos de avaliação. |
| 2.2.5.5 "Validação no mundo real" | Subseção inteira retirada (definição do SFDR, equação e a frase nova da segunda rodada). Ficou comentada no `.tex` com a marca `% REMOVIDO (2026-11-27)`, porque `\sout` não risca título nem equação. "Custo" passa a ser a 2.2.5.5. |
| Lista de abreviaturas | Linha do SFDR comentada. |

A taxa de alertas por KLOC continua definida no protocolo de avaliação (3.2.6) e no *gate*; nada fora da subseção citava o SFDR. Slides e falas não mencionavam o SFDR e não foram alterados. A medição de SFDR proposta antes (ler amostras de alertas das regras aprovadas no vim) foi cancelada.

**Verificação:** o TCC compila em 92 páginas (93 antes), sem erro e sem referência indefinida. Tudo a partir da antiga página 46 subiu uma página (por exemplo, 3.2.6 de 63 para 62, 4.3 de 88 para 87).

**Decisões suas:**
**Depois, a seu pedido:**
1. **Páginas do roteiro de falas.** Meu diagnóstico anterior estava errado: os cabeçalhos "No TCC" usavam a página do visualizador de PDF (impressa + 1). Enquanto eu trabalhava, a sessão "TCC" recompilou o PDF e recalculou os cabeçalhos para as páginas impressas do PDF atual. Conferi todos contra os títulos no corpo do PDF: estão certos. Das 78 citações literais, 8 estavam erradas e foram corrigidas: Hou et al. (duas ocorrências, 51 para 50), objetivos específicos (19 para 18), Tabela 3 (63 para 62), 3.3.3 (66 para 65), analisador de grafos (59-60 para 60-61, a frase atravessa a página), Tabela 4 (66 para 65) e as quatro dobras aprovadas (79 para 80).
2. **Repositório do SemGrep.** Os docs estavam certos para a v1. Acrescentei a versão e a mudança da v2 em `docs/graph_progress.md` e `docs/related_work.md`, e corrigi duas células da Tabela V da v1 que tinham vindo de uma extração com colunas embaralhadas: KNighter no ImageMagick tem 3 relatórios, os 3 falsos (não 0), e CodeQL no vim tem 0 (não 1). Nada commitado.
