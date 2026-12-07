# Relatório de correção de inconsistências internas do TCC

Arquivos alterados: `tcc2/tcc_2_adapted.tex` (31 alterações, em 29 linhas) e `tcc2/bibliografia.bib` (1 entrada). Nada foi commitado.
Repositório de medições consultado somente para leitura: `SemGrep-MultiAgent` (caminhos abaixo relativos a ele).

Convenções:
- Linha .tex: número na versão original (entre colchetes, o número na versão nova, que muda por causa das duas linhas acrescentadas na lista de siglas).
- Página impressa = índice do PDF menos 1. Nenhuma página mudou de posição; as páginas citadas valem para o PDF antigo e para o novo.
- Resumo da contagem: 21 achados ou subachados corrigidos; 10 não corrigidos por serem falsos positivos (H2 no resumo/abstract, M1, M5c, M5d, M5e, M5f, l.2129 em L8, IEEE/ACM em L9, L10, L11); 1 não corrigido por dado inconclusivo (M9); nenhum recusado por mudar a paginação.


## H1. Obstáculo do CWE-415 (recall/motor versus ruído)

**Status:** corrigido.

**Dado correto e evidência.** Há duas regras diferentes e dois obstáculos diferentes:
- Regras sintetizadas (melhor configuração, D, `yaml`, `graph`): 17 de 23 dobras com recall de pelo menos 50%, só 7 com zero FP e só 4 com ruído de até 0,1 por KLOC; mediana de ruído das dobras com recall alto de 6,7075 alertas/KLOC. Fonte: `results/diagnostico/t1_tabela_criterios.csv`, linha `CWE-415, teste` (com_regra 23, recall_ge_50 17, fp_zero 7, ruido_le_0_1 4, mediana_ruido_recall_ge_50 6.7075); no TCC, Tabela `criteriosporcwe` e l.1890. O obstáculo dessas regras é ruído e FP no Juliet, não o recall.
- Regra precisa escrita à mão (`by-side-effect: only`): recall de 41,9% (114 de 272), limitado à análise dentro de uma função; ruído contornável pela forma da regra (0,043 e 0,015 por KLOC). Fonte: `results/diagnostico/t6_cwe415_resumo.csv` (`only`: 25 dobras, 2 com recall de treino de pelo menos 50%, 5 com zero FP) e Tabela `cwe415only`.
- O limite é misto (l.1706, 1741, 2014, 2089): o gerador não tinha a opção `only`.

**1) Resumo, l.159, p. 2**
- Antes: `(43,3\% a 76,3\% contra 28,7\%); o obstáculo é o motor de \textit{taint}, que analisa uma função por vez.`
- Depois: `(43,3\% a 76,3\% contra 28,7\%), mas as regras sintetizadas reprovam por ruído e falsos positivos, e a regra precisa escrita à mão esbarra no \textit{recall}, limitado pelo motor de \textit{taint}, que analisa uma função por vez.`

**2) Abstract, l.171, p. 3** (mantido paralelo ao resumo)
- Antes: `(43.3\% to 76.3\% versus 28.7\%); the obstacle is the taint engine, which analyzes one function at a time.`
- Depois: `(43.3\% to 76.3\% versus 28.7\%), but the synthesized rules fail on noise and false positives, and the precise hand-written rule is limited in recall by the taint engine, which analyzes one function at a time.`

**3) l.951 [953], p. 36** (a seção citada, `diagnosticoadicional`, mostrava o contrário do que o texto dizia)
- Antes: `o principal obstáculo no CWE-416, embora não no CWE-415, em que o limite é o \textit{recall} (Seção \ref{sec:diagnosticoadicional}).`
- Depois: `o principal obstáculo no CWE-416 e no CWE-415, cuja regra precisa escrita à mão esbarra no \textit{recall} (Seções \ref{sec:diagnosticoadicional} e \ref{sec:cwe415motor}).`

**4) l.1663 [1665], p. 60**
- Antes: `e que o obstáculo é o \textit{recall}, limitado pelo motor de \textit{taint} (item (vi)).`
- Depois: `e que a regra assim escrita esbarra no \textit{recall}, limitado pelo motor de \textit{taint} (item (vi)).`

**5) l.2006 [2008], p. 71**
- Antes: `O ruído também não é o obstáculo: depende da forma da regra`
- Depois: `O ruído também não é intrínseco à ferramenta: depende da forma da regra`

**6) l.2008 [2010], p. 71**
- Antes: `O que mantém o CWE-415 reprovado é o \textit{recall}`
- Depois: `O que mantém a regra precisa reprovada é o \textit{recall}`

**7) l.2075 [2077], p. 74** (também resolve M4)
- Antes: `Os obstáculos parecem concentrados em limites específicos do SemGrep, e não na capacidade do modelo gerador:`
- Depois: `Os obstáculos parecem concentrados em limites específicos do SemGrep, e não só na capacidade do modelo gerador:`
- Evidência: l.2089 ("No CWE-415, o limite é misto ... o gerador não dispunha da opção"), l.2014 e l.1482/1486 (CWE-457: o modelo de 4B não sintetizou o padrão, e só a combinação C foi testada; `logs/crossval/C/CWE-457/*.json`, recall 0 em `template`, `form` e `yaml`).

**8) l.1731 [1733], p. 62** (item (vi), CWE-415: a frase vem depois de l.1727, que fala de todas as regras testadas, inclusive as escritas por modelo; "sua" remete à "regra de \textit{taint} de poucas linhas" da frase anterior; a forma mais longa "dessa regra" deslocava uma palavra entre as p. 62 e 63 e foi descartada)
- Antes: `O que impede a aprovação é o \textit{recall}:`
- Depois: `O que impede sua aprovação é o \textit{recall}:`


## H2. Veredito da hipótese (McNemar, precisão, CWE-415)

**Status:** corrigido no capítulo de conclusão; resumo e abstract mantidos (falso positivo lá).

**Dado correto e evidência.**
- McNemar exato bicaudal recalculado sobre os pares discordantes de l.1844: regra aprovada contra a regra tradicional isolada, 64 contra 16, p = 5,87 x 10^-8; contra o pacote `r/c` inteiro, 64 contra 32, p = 0,0014 (não é menor que 0,001). Contagens de base em `results/diagnostico/t8_regra_tradicional_registro.csv` (CWE416 `fuaf`: 24 de 138 detectados; `pack`: 40 de 138).
- A linha de base do CWE-416 é a regra isolada (l.1753), e é a ela que l.2063 compara (17,4% e 66,7%). O teste de McNemar compara detecções pareadas por caso, isto é, recall; não testa precisão.
- No CWE-415, as médias por semente superam o pacote em recall e em F1 em todas as sementes (F1 de 0,50 a 0,63 contra 0,364, l.1848 e Figura `graficocomparacaotradicional`: 60,1; 50,7; 52,8; 50,0; 62,9), mas não em precisão (41,6% a 59,7% contra 50,0%). A própria l.2063 diz "a mesma superioridade em recall e F1-Score se repetiu".

**1) l.2073 [2075], p. 74**
- Antes: `pois a regra aprovada supera a tradicional em \textit{recall} e precisão ($p < 0{,}001$ no teste de McNemar exato)`
- Depois: `pois a regra aprovada supera a tradicional isolada em \textit{recall} ($p < 0{,}001$ no teste de McNemar exato) e em precisão`

**2) l.2073 [2075], p. 74**
- Antes: `apoiada apenas pelas médias por semente, e apenas quanto a \textit{recall};`
- Depois: `apoiada apenas pelas médias por semente, e apenas quanto a \textit{recall} e F1-Score;`

**Resumo/abstract (l.159, l.171):** falso positivo. Comparam com "a regra equivalente do registro público" (a regra isolada), para a qual p < 0,001 é verdadeiro; não atribuem o teste à precisão de forma explícita. Não alterados.


## H3. "Três categorias que permaneceram sem solução"

**Status:** corrigido.

**Dado correto e evidência.** O CWE-457 também ficou sem solução (l.1653, l.1672, Tabela `resumocwes`). A frase se refere aos três CWEs da investigação final do item (vi), como em l.1727 ("cada um dos três CWEs investigados ao final (CWE-401, CWE-415 e CWE-476)").

**l.2087 [2089], p. 75**
- Antes: `para as três categorias de CWE que permaneceram sem solução após todas as rodadas experimentais (CWE-401, CWE-415 e CWE-476)`
- Depois: `para as três categorias de CWE investigadas ao final, após todas as rodadas experimentais (CWE-401, CWE-415 e CWE-476)`


## M1. "Partições das seis sementes" (l.1902, p. 67)

**Status:** não corrigido: falso positivo.

**Dado correto e evidência.** A decomposição usou seis partições do `git/git`, as das sementes 0 a 5. `results/diagnostico/t2_decomposicao_particao.csv`: coluna `particoes = 6` em todas as linhas; `results/diagnostico/t2_particoes.csv`: `particao_seed` de 0 a 5 (67 linhas cada). `docs/medicoes_diagnostico.md`, seção 2: "partições das sementes 0 a 5". A semente 0 existe nos registros (execuções `findings` do CWE-416, por exemplo `logs/crossval/D/CWE-416/20261005-004132.json`, `seed = 0`). Os valores do texto também conferem: regra 0,985245 (416) e 0,996651 (415); partição 0,00575 (416) e 0,00037 (415), lado de teste.


## M2. Local de publicação de Hou et al.

**Status:** corrigido (no .bib; o texto estava certo).

**Dado correto e evidência.** O PDF do artigo em `tcc/fontes/Generation_Migration_and_Optimization_of_Cross-Language_Static-Analysis_Rules_Based_on_Large_Language_Models.pdf` traz no cabeçalho "2025 25th International Conference on Software Quality, Reliability and Security (QRS)" e o DOI 10.1109/QRS65678.2025.00015. O texto (l.957, "QRS 2025") está correto; a entrada do .bib dizia ICSE.

**bibliografia.bib, l.38 a 39; referência impressa na p. 80**
- Antes: `booktitle = {Proceedings of the 2025 IEEE/ACM International Conference on Software Engineering (ICSE)},`
- Depois: `booktitle = {2025 IEEE 25th International Conference on Software Quality, Reliability and Security (QRS)},`
- Na lista de referências: antes "In: Proceedings of the 2025 IEEE/ACM International Conference on Software Engineering (ICSE)"; depois "In: 2025 IEEE 25th International Conference on Software Quality, Reliability and Security (QRS)". A entrada continua com duas linhas.


## M3. Faixas de FP do CWE-416: médias ou somas

**Status:** corrigido (legenda da Tabela `cwe416evolucao`).

**Dado correto e evidência.** Os valores de FP 84 a 320, 619 a 799 e 12 a 216 são somas das cinco dobras de cada semente (`false_positives_total`), e o recall da mesma tabela é média por semente (`recall_mean`). Exemplos em `logs/crossval/D/CWE-416/`: `20261009-115416.json` (pairs, semente 1): FP por dobra [0, 48, 42, 0, 48], total 138, recall médio 0,776; `20261009-130923.json` (semente 2): total 84; `20261019-173140.json` (semente 4): total 320; `20261019-111544.json` e `20261019-132231.json` (pairs + guard + project_apis): 799 e 619; `20261020-001117.json` e `20261020-010736.json` (pairs + guard): 12 e 216. O eixo da figura ("soma das cinco dobras") estava certo; a legenda da tabela, não. O texto de l.1527 ("84 a 320 ocorrências", no conjunto de teste) é compatível com somas e não foi alterado.

**l.1521 [1523], p. 56**
- Antes: `Faixas das médias por semente (cinco dobras cada).`
- Depois: `Faixas por semente (cinco dobras cada): \textit{recall} médio e FP somados.`


## M4. CWE-457 atribuído ao motor "e não ao modelo"

**Status:** corrigido (pela alteração 7 de H1, em l.2075).

**Dado correto e evidência.** l.1482 e l.1486 dizem que o modelo de 4B (combinação C, a única testada no CWE-457) não sintetizou o padrão. `logs/crossval/C/CWE-457/`: `template` e `form`, recall 0 em todas as dobras; `formsearch`, recall médio de 5,0% (semente 1) e 0% (semente 2). O resumo não afirma "e não do modelo" para o CWE-457 (só para 401 e 476, apoiado em l.1700 e l.1739), e por isso não foi alterado. Em l.2075, "e não na capacidade do modelo gerador" passou a "e não só na capacidade do modelo gerador", o que concilia o texto com l.1482/1486 e com o "limite misto" de l.2089.


## M5. Seção do `field_correct`

**M5a. l.1497 [1499], p. 56. Status:** corrigido.
- Problema: a seção trata das três rodadas (48 execuções), mas o exemplo 63,8% para 20,6% vem da rodada final, item (v).
- Evidência: `logs/crossval/D/CWE-415/20261015-031019.json` (yaml, graph, sem `field_correct`, semente 1, recall 0,638) e `20261019-153710.json` (com `field_correct`, semente 1, recall 0,206, executado em 19/10, item (v) da rodada final, l.1449).
- Antes: `em uma das sementes do formato \texttt{yaml} com \texttt{example\_mode=graph}.`
- Depois: `em uma das sementes do formato \texttt{yaml} com \texttt{example\_mode=graph}, já na rodada final.`

**M5b. l.1501 [1503], p. 56. Status:** corrigido.
- Problema: a conclusão dizia que o mecanismo "tende a reduzir o ruído de regras já próximas de uma solução estrutural correta", mas l.1494 mostra que, na única regra próxima (CWE-416, `form`, combinação D), ele elevou o recall às custas de muito ruído, e l.1497 mostra a redução de FP em regras distantes (CWE-415, `formsearch`, recall de 12,7% e 4,6%).
- Evidência: `logs/crossval/D/CWE-416/20261018-160433.json` e `20261018-161841.json` (com `field_correct`: recall 0,600 e 0,400; FP 614 e 96; 7,25 alertas/KLOC na semente 2) contra `20261018-150341.json` e `20261018-153929.json` (sem: recall 0); `logs/crossval/D/CWE-415/20261018-215543.json` (FP 24, recall 0,127) contra `20261018-225407.json` (FP 0, recall 0,046). `docs/graph_progress.md`, seção "Combo D repeat (2026-10-18)": "it helps a format/CWE pair that was already structurally close to the answer ... and mostly just quiets down the ones that were not".
- Antes: `ele tende a reduzir o ruído de regras já próximas de uma solução estrutural correta, mas`
- Depois: `ele elevou o \textit{recall} de uma regra já próxima de uma solução estrutural correta, ao custo de ruído, e reduziu os falsos positivos de outras, mas`

**M5c. "12,7% e 4,6%" (8,1 pp) contra "a maior variação foi de 4,1 pp" (l.1492). Status:** não corrigido: falso positivo.
- l.1492 trata da combinação C; l.1497 está no parágrafo da combinação D. Dados: C, CWE-415, `formsearch`, semente 2: 0,041 sem e 0,000 com `field_correct` (`logs/crossval/C/CWE-415/20261018-034037.json` e `20261018-040832.json`), a maior variação da combinação C (4,1 pp). D, CWE-415, `formsearch`, semente 1: 0,127 e 0,046 (`logs/crossval/D/CWE-415/20261018-215543.json` e `20261018-225407.json`).

**M5d. l.1657 "reduziu, em alguns arranjos, o reenvio da mesma regra reprovada". Status:** não corrigido: falso positivo.
- Contagem feita nos registros por tentativa (`logs/synthesis/<combo>/<CWE>/<run>.json`, tentativas com a mensagem "exactly the same rule as attempt N", que `src/pipeline/synthesize.py` l.325 emite para regra repetida), execuções de 18 e 19/10: com reescrita completa contra `field_correct`, C/415/form 47 contra 19 de 60; C/415/formsearch 50 contra 18; C/416/form 52 contra 26; C/416/formsearch 49 contra 18; D/415/form 56 contra 37; D/416/form 56 contra 26; D/416/formsearch 38 contra 36; exceção: D/415/yaml/graph 9 de 90 contra 14 de 60. A afirmação "em alguns arranjos" é sustentada (na verdade, na maioria).

**M5e. l.1256 "modelos de menor porte". Status:** não corrigido: falso positivo.
- O reenvio da mesma regra foi observado nos modelos pequenos: `docs/changes.md`, linha 2 da fase 1 ("Corrector resubmitted the same rule ... Small model ignores that nothing changed", combinação A, 3B); `docs/experiments.md` l.147 (combinação C, 4B); e a contagem acima (C/415/form, 47 de 60 tentativas repetidas). O valor de l.1208 (12 de 175 na combinação D) mostra que também ocorre no modelo maior, sem contradizer l.1256.

**M5f. Números de l.1494. Status:** conferidos, sem alteração. Semente 1: FP por dobra [220, 120, 274] (faixa de 120 a 274); semente 2: 7,254 alertas/KLOC (`logs/crossval/D/CWE-416/20261018-160433.json` e `20261018-161841.json`).


## M6. Regra escrita à mão só de desreferências: 52,0% contra 52,2%

**Status:** corrigido (explicitado).

**Dado correto e evidência.** Os dois valores estão certos e medem coisas diferentes. 52,0% é a média do recall de teste das 10 dobras do gerador `fixed_deref`: `logs/crossval/NONE/CWE-416/fixed_deref_20261015-130055_seed1.json` (0,5714; 0,5714; 0,5714; 0,3077; 0,5714) e `fixed_deref_20261015-130410_seed2.json` (0,5714; 0,5714; 0,4444; 0,5714; 0,4444); média 0,5197. 52,2% é o recall sobre o conjunto inteiro, 72 de 138 (`results/diagnostico/t5_aprovadas_equivalentes.csv`, `casos_detectados_de_138 = 72`, `igual_ao_conjunto_do_fixed_deref = True`). A taxa de 0,06 por KLOC é a média das 10 dobras (0,0567).

**l.1702 [1704], p. 61**
- Antes: `(\textit{recall} de 52,0\%, zero falsos positivos no Juliet, 0,06 alertas por KLOC)`
- Depois: `(\textit{recall} médio de teste de 52,0\%, zero falsos positivos no Juliet, 0,06 alertas por KLOC)`


## M7. "Configuração de referência" com dois sentidos

**Status:** corrigido em l.1208.

**Dado correto e evidência.** Em l.1208 a configuração é a de achados do detector (combinação D, `template`, `example_mode=findings`, o padrão), cinco sementes, linha de base da ablação de 09/10: `docs/experiments.md`, seção "Comparisons `nodiag` (5 seeds), `guard`, `apis` and `guardapis`", tabela de métricas secundárias, coluna "baseline (5 seeds)", "12 (6.9%)" de 175 tentativas. Em l.1434, l.1510 e l.1597, "configuração de referência" é D, `template`, `pairs`. Como `findings` é o modo padrão (l.1215), a l.1208 passou a usar "padrão".

**l.1208 [1210], p. 44**
- Antes: `na configuração de referência com achados do detector`
- Depois: `na configuração padrão, com achados do detector`


## M8. "Execução" como unidade de custo

**Status:** corrigido em l.890.

**Dado correto e evidência.** Na Tabela `custotokens` e em l.2021, "execução" é a síntese de uma dobra (cerca de sete chamadas). `results/diagnostico/t7_tokens_por_combo.csv`: D, 409 execuções e 2849 chamadas (cerca de 7 por execução); C, 190 e 1396. As "4 das 261 execuções" aprovadas do CWE-416 são as 4 dobras aprovadas. Em l.890, "execução de validação cruzada" designaria uma semente inteira (cinco dobras), sentido usado em l.1432 e l.1491 ("48 execuções de validação cruzada").

**l.890 [892], p. 33**
- Antes: `por execução de validação cruzada e por regra aprovada`
- Depois: `por execução (síntese de uma dobra) e por regra aprovada`


## M9. Quantização do detector da combinação A

**Status:** não corrigido: dado inconclusivo.

**O que foi encontrado.** `configs/combos/combo_a.toml` define `qwen_coder_3b_q6` (Q6_K, 2,54 GB em `configs/models.toml`) para todos os papéis, inclusive o detector; o mesmo modelo Q6_K aparece como detector em `combo_b.toml` a `combo_d.toml`. Mas os achados do detector reutilizados por todas as combinações vêm dos registros v1 em `logs/dataset/`, gerados com Q4_K_M (`docs/experiments.md` l.197 a 201 e l.300). A coluna da Tabela `combosmodelos` é "Modelo gerador/corretor", e o gerador/corretor da combinação A é de fato Q6_K. Os registros das três execuções da combinação A (outro computador, `docs/experiments.md` l.20 a 28) não dizem se o detector foi executado na hora (Q6_K) ou se os achados v1 (Q4_K_M) foram reutilizados. Sem essa informação, não há base para alterar a tabela nem l.1308.


## M10. "A hipótese foi confirmada apenas em parte"

**Status:** corrigido.

**Dado correto e evidência.** O veredito da conclusão (l.2073) usa "refutada", "não refutada", "não sustentada", "apoiada" e "não testada", nunca "confirmada". "Sustentada apenas em parte" segue esse vocabulário.

**Resumo, l.159, p. 2**
- Antes: `A hipótese foi confirmada apenas em parte.`
- Depois: `A hipótese foi sustentada apenas em parte.`

**Abstract, l.171, p. 3**
- Antes: `The hypothesis was confirmed only in part.`
- Depois: `The hypothesis was supported only in part.`


## Itens LOW

**L1. l.1734 [1736], p. 63, referência do `pattern-not` do CWE-457. Status:** corrigido.
- Evidência: o `pattern-not` (regra em modo de busca que exclui a declaração seguida de atribuição) está descrito em `sec:rodada1`, item (ii), l.1422; `sec:resultadoscwe457` não o descreve.
- Antes: `como fez o \texttt{pattern-not} do CWE-457 (Seção \ref{sec:resultadoscwe457})`
- Depois: `como fez o \texttt{pattern-not} do CWE-457 (Seção \ref{sec:rodada1})` (impresso: Seção 3.4.1 passou a Seção 3.3.2)

**L2. l.1759 [1761], p. 64, critério de agrupamento por caso de teste. Status:** corrigido.
- Evidência: o critério está em l.872 a 874, na subseção `sec:validadedataset` (2.2.4.4); `sec:protocoloavaliacao` não o define.
- Antes: `critério de agrupamento por caso de teste utilizado na avaliação das regras sintetizadas (Seção \ref{sec:protocoloavaliacao})`
- Depois: `critério de agrupamento por caso de teste utilizado na avaliação das regras sintetizadas (Seção \ref{sec:validadedataset})` (impresso: Seção 3.2.6 passou a Seção 2.2.4.4)

**L3. l.1668 [1670], p. 60, fator de cerca de 10 no ruído citando a Tabela 8. Status:** corrigido (referência).
- Evidência: a Tabela `cwe416evolucao` não tem alertas/KLOC; os valores de ruído de `pairs` + `guard` + `project_apis` (25,6 a 47,3) estão no texto de `sec:resultadoscwe416` (l.1591). Fator nos registros: semente 1, 47,252 / 3,928 = 12,0; semente 2, 25,569 / 3,038 = 8,4 (`logs/crossval/D/CWE-416/20261019-111544.json` contra `20261009-115416.json`, e `20261019-132231.json` contra `20261009-130923.json`). O fator de FP "6 a 7" (799/138 = 5,8; 619/84 = 7,4) continua na tabela, que fica dentro da seção citada. Observação: o ruído médio de `pairs` sozinho (3,0 e 3,9) não aparece no texto do TCC; o fator "cerca de 10" está correto pelos dados.
- Antes: `e o ruído no código real por cerca de 10 (Tabela \ref{tab:cwe416evolucao}),`
- Depois: `e o ruído no código real por cerca de 10 (Seção \ref{sec:resultadoscwe416}),`

**L4. l.1277 [1279] p. 48, l.1675 [1677] p. 60, l.1745 [1747] p. 63, escopo citado como Seção 1.4. Status:** corrigido.
- Evidência: o escopo (C, cinco CWEs, SemGrep como motor) está em `sec:problema`, l.415; `sec:justificativa` (l.455 a 460) não define escopo.
- Antes (l.1277): `definida no escopo deste trabalho, o SemGrep (Seção \ref{sec:justificativa})`
- Depois: `definida no escopo deste trabalho, o SemGrep (Seção \ref{sec:problema})`
- Antes (l.1675): `fora do escopo de síntese de regras SemGrep definido neste trabalho (Seção \ref{sec:justificativa})`
- Depois: `fora do escopo de síntese de regras SemGrep definido neste trabalho (Seção \ref{sec:problema})`
- Antes (l.1745): `está fora do escopo de síntese de regras definido para este trabalho (Seção \ref{sec:justificativa})`
- Depois: `está fora do escopo de síntese de regras definido para este trabalho (Seção \ref{sec:problema})`
- Impresso nos três casos: Seção 1.4 passou a Seção 1.2.

**L5. l.1506 [1508], p. 56, "apenas uma configuração havia obtido aprovação". Status:** corrigido.
- Evidência: l.1286 descreve uma regra aprovada pelo gate antes do critério de código real (combinação D, `template`, recall de treino de 54%; `docs/experiments.md` l.295, "The rule was accepted on the train split (recall 54%, 0 FP, threshold 50%)"); l.1437 já qualifica "com o critério de código real".
- Antes: `Antes da rodada final, apenas uma configuração havia obtido aprovação do \textit{gate}:`
- Depois: `Antes da rodada final, apenas uma configuração havia obtido aprovação do \textit{gate} com o critério de código real:`

**L6. l.1346 [1348], p. 50, "gate de negativos do mundo real". Status:** corrigido.
- Evidência: em l.1210 e l.1348 a taxa de alertas em código real é um dos três critérios do único gate; o restante do texto o chama de "critério de código real" (l.1280, l.1286, l.1437, l.2105).
- Antes: `denominada \textit{gate} de negativos do mundo real,`
- Depois: `denominada critério de código real,`

**L7. l.2116 [2118], p. 77, o que o avaliador único classificou. Status:** corrigido.
- Evidência: l.1293 e l.1294: o avaliador classificou os 14 casos não detectados ("na leitura do avaliador"; "a classificação dos casos não detectados foi feita por um único avaliador"). Os 2 alertas do analisador de grafos foram confirmados pelo desaparecimento após a correção (l.1291).
- Antes: `a classificação dos alertas do analisador de grafos foi feita por um único avaliador, o autor.`
- Depois: `a classificação dos casos não detectados foi feita por um único avaliador, o autor.`

**L8. l.2121 [2123], p. 77, "um único analisador ... um único repositório de negativos". Status:** corrigido.
- Evidência: o analisador de grafos de eventos foi avaliado também em tmux, SQLite, vim e PostgreSQL (l.1273). A frase vale para as regras sintetizadas, que só foram medidas no `git/git`.
- Antes: `Os resultados vêm de um único analisador (SemGrep \textit{Community})`
- Depois: `Os resultados das regras vêm de um único analisador (SemGrep \textit{Community})`
- l.2129 ("aqui ele foi medido em um único repositório de negativos") trata do equilíbrio recall/FP do framework e foi mantida (falso positivo).

**L9. Siglas fora da lista. Status:** corrigido para ICML e QRS; IEEE e ACM: falso positivo.
- ICML (l.1014) e QRS (l.957) entram na segunda tabela da lista (p. 7, que continua com uma página).
- Antes: sem as linhas. Depois: `ICML & \textit{International Conference on Machine Learning} \\` (antes de JSON) e `QRS  & \textit{International Conference on Software Quality, Reliability and Security} \\` (antes de RAM); linhas l.237 e l.243 da versão nova.
- IEEE e ACM só aparecem em l.473, em nomes próprios de bases ("IEEE Xplore", "ACM Digital Library"); não foram incluídas. A primeira tabela (p. 6) está cheia.

**L10. l.1737 [1739], p. 63, "(item (v) anterior)". Status:** não corrigido: falso positivo.
- O parêntese se refere ao último método da enumeração, "um programa que compila a lógica do grafo diretamente em uma regra fixa", descrito no item (v) (l.1702). Os outros dois métodos (modelo de 30B com achados do grafo; gerador determinístico) estão nos itens (v) e (vi), mas o parêntese não os cobre.

**L11. Floats nunca referenciados (`fig:funil`, `fig:taintexemplo`, `fig:graficofpconfiguracoes416`, `tab:cwe415only`). Status:** não corrigido (opcional, não aplicado; contado entre os falsos positivos por não ser contradição entre passagens).
- A instrução tornava a inclusão opcional. Não houve tentativa de acrescentar referências, para não arriscar a paginação.


## Outras verificações feitas (sem alteração)

Conferidos contra os registros, sem divergência: l.1484 (CWE-457, 21,4% com 84 FP e 3,6% com 14 FP, médias de 5,0% e 0%; `logs/crossval/C/CWE-457/20261017-024343.json`); l.1506 (77,6% e 73,5%; 97,1%); l.1591 (77,6% para 97,1%; 97,1% para 80,3%); l.1605 (63,8; 64,8; 47,3; 43,3; 76,3); l.1902 (98,5% e 99,7%; 0,04% e 0,6%); Tabela `criteriosporcwe` inteira (`t1_tabela_criterios.csv`); l.1980 (19 variantes x 6 = 114 de 272 = 41,9%); Tabela `custotokens` (`t7_tokens_por_combo.csv`).


## Verificação de paginação

- PDF antigo: `git show HEAD:tcc2/tcc_2_adapted.pdf`, salvo antes de qualquer alteração.
- Linha de base: o .tex original foi recompilado numa cópia (pdflatex, bibtex e quatro passadas de pdflatex) e comparado com o PDF antigo. Resultado: idêntico, exceto a data de acesso da entrada do .bib com `note = {Acessado em: \today}` (bibliografia.bib l.210), na p. 81 impressa: "5 de dezembro de 2026" passou a "6 de dezembro de 2026". Essa diferença vem da data da compilação, não das correções, e aparece também no PDF novo.
- PDF novo: compilado em `tcc2/` com pdflatex, bibtex e mais pdflatex até não haver referências indefinidas (0 no log). Nenhum overfull/underfull box novo: a sequência dos 109 avisos é idêntica à da linha de base quando se ignoram os números de linha (que se deslocam por causa das duas linhas acrescentadas).
- Número de páginas: 83 (antigo) e 83 (novo).
- Comparação: texto de todas as 83 páginas extraído com `rungs -q -sDEVICE=txtwrite` dos dois PDFs; as duas primeiras linhas não vazias (cabeçalho e primeira linha do corpo) e a última linha de cada página foram comparadas nas 83 páginas: a única diferença é na p. 7 (índice 8), em que a primeira linha do corpo passou a ser a nova sigla ICML, que é a própria alteração. Lista de figuras, lista de tabelas e sumário (índices 5, 6, 9, 10 e 11 do PDF): sem nenhuma diferença de texto, inclusive nos números de página.
- As páginas com legenda ou trechos alterados mais longos (p. 56 e p. 71) foram também renderizadas e conferidas visualmente: a legenda da Tabela 8 cabe em uma linha.

## Páginas cujo texto mudou (para reconferir as falas)

Páginas impressas (índice do PDF entre parênteses):
- 2 (3): Resumo (hipótese; frase do CWE-415)
- 3 (4): Abstract (idem)
- 7 (8): Lista de siglas, segunda tabela (ICML, QRS)
- 33 (34): Custo (unidade "execução")
- 36 (37): KNighter, comparação do obstáculo no CWE-415
- 44 (45): teto de seis correções ("configuração padrão")
- 48 (49): referência de escopo (Seção 1.2)
- 50 (51): protocolo ("critério de código real")
- 56 (57): `field_correct` (rodada final; conclusão da seção), início de 3.4.3 e legenda da Tabela 8
- 60 (61): itens (ii), (iii) e (iv) das tentativas sem sucesso
- 61 (62): regra escrita à mão do item (v) ("recall médio de teste")
- 62 (63): item (vi), CWE-415 ("impede sua aprovação")
- 63 (64): item (vi), CWE-476 (Seção 3.3.2) e escopo (Seção 1.2)
- 64 (65): comparação tradicional, referência ao critério (Seção 2.2.4.4)
- 71 (72): conclusão de 3.4.8 (CWE-415 sob `only`)
- 74 (75): veredito da hipótese e parágrafo dos obstáculos
- 75 (76): contribuições, diagnóstico busca/linguagem
- 77 (78): ameaças à validade (construto e externa)
- 80 (81): referência de Hou et al. (QRS)
- 81 (82): só a data de acesso gerada por `\today` (não é efeito das correções)

## Teto de seis correções como ameaça à validade (2026-12-07)

Edição pontual autorizada pelo autor (TCC normalmente congelado).

- **Seção 4.3, Validade interna** (linha 2107 do `.tex`, p. 76 a 77 impressas): ao fim do parágrafo dos limiares do *gate*, acrescentadas duas frases dizendo que o teto de seis correções foi fixado empiricamente, sem comparação entre tetos (remete à Seção 3.2.2, `sec:arquiteturaimplementada`), que duas das quatro dobras aprovadas do CWE-416 só foram aprovadas na quarta e na sexta correção, e que outro teto poderia mudar o número de aprovações e o custo em *tokens*.
- **Seção 4.4, item (iv) dos trabalhos futuros:** sem alteração (ver nota de revisão abaixo).
- **Dado de origem** (repositório SemGrep-MultiAgent, `logs/synthesis/D/CWE-416/`, campos `best_attempt`/`accepted`; o laço de `src/pipeline/synthesize.py` para na primeira tentativa aprovada, então `best_attempt` é a tentativa da aprovação, com 0 = geração):
  - `pairs`, semente 1, dobra 0: `20261009-115416.json` (linhas 12038 e 12039), tentativa 6;
  - `pairs`, semente 1, dobra 3: `20261009-123838.json` (linhas 6883 e 6884), tentativa 2;
  - `pairs` + `guard`, semente 1, dobra 0: `20261019-231958.json` (linhas 8439 e 8440), tentativa 3;
  - `pairs` + `guard`, semente 4, dobra 2: `20261020-023549.json` (linhas 8969 e 8970), tentativa 4.
  - As quatro execuções de validação cruzada correspondentes estão em `logs/crossval/D/CWE-416/20261009-115416.json`, `20261019-231956.json` e `20261020-021413.json`.
- **Paginação:** o total continua 83 páginas. As páginas impressas 1 a 75 não mudaram; o texto foi redistribuído nas p. 76 a 79 (a sobra foi absorvida no fim do Capítulo 4, na p. 79), e a p. 81 só difere pela data de acesso gerada por `\today`. Sem referências indefinidas e sem *Overfull* novo. As citações de página nas falas que apontem para as p. 76 a 79 devem ser reconferidas.

### Revisão independente (2026-12-07)

- Os dados da Seção 4.3 conferem com os logs (aprovações nas correções 6, 2, 3 e 4; teto efetivo de seis correções, laço `range(max_fix_attempts + 1)` que para na primeira aprovada).
- Corrigido na frase nova da Seção 4.3: `\textit{tokens}` havia sido gravado com um caractere de tabulação no lugar de `\t`, e o PDF imprimia "extittokens"; agora imprime "tokens" em itálico.
- Por decisão do autor, a meia frase acrescentada ao item (iv) da Seção 4.4 foi removida; a linha voltou a ser idêntica à de HEAD.
- Recompilado: 83 páginas, sem referências indefinidas, sem *Overfull* novo (os dois existentes, linhas 1068 a 1101 e 1318, são anteriores). Em relação ao PDF anterior às edições, diferem as p. 76 a 79 impressas e a p. 81 (só a data de `\today`).

### Definição de "variante de fluxo" (2026-12-07)

- **Problema:** o termo "variante de fluxo" era usado desde a legenda da figura da Seção 3.2.2 (linha 1164 após a edição) e nas Seções 3.2.4, 4.x e 5 sem definição.
- **Correção (autorizada pelo autor):** um parágrafo acrescentado ao fim da Seção do Juliet Test Suite (`sec:juliet`, linhas 829 e 830, p. 32 impressa) define variante funcional e variante de fluxo e resume os grupos de variantes. Nenhum outro trecho foi alterado.
- **Fontes:** comentário `Flow Variant: NN ...` no cabeçalho de cada arquivo do Juliet (`SemGrep-MultiAgent/datasets/juliet/CWE415_Double_Free/s01`); números de variante e variantes funcionais presentes em `datasets/juliet/*`; extração do número em `src/pipeline/split.py` (`flow_variant`, regex `_(\d+)[a-z]?_(?:bad|good)$`).
- **Observações, sem alteração:** na linha 1984 (antes 1982), os intervalos "41 a 45" e "61 a 68" incluem nominalmente as variantes 43 e 62, que não existem nos casos C usados (as contagens continuam corretas); e a variante 34 (união) está, segundo o cabeçalho do Juliet, dentro da mesma função, embora apareça no grupo das que não cabem em uma função (a frase continua correta porque o grupo inclui "uniões").
- **Paginação:** continua com 83 páginas. O texto passa a diferir a partir da p. 32 impressa; a redistribuição termina na p. 41; as p. 42 a 79 não mudaram; nas p. 80 a 82 (referências) mudam apenas números de página das citações reversas; nas listas de figuras e tabelas mudam os números de página. Sem referências indefinidas e sem *Overfull* novo.

### Revisão do parágrafo sobre variantes (2026-12-07)

- **Corrigido no parágrafo novo (linha 830, p. 32 impressa):** (1) 31, 32 e 34 agora são descritas como de uma única função, mas com acesso ao valor liberado por outro nome (32 usa ponteiros para ponteiros, conforme o código do Juliet), com remissão à Seção 3.4.8, para não contradizer a linha 1984; (2) a 22 é marcada como entre arquivos (cabeçalho: "Sink functions are in a separate file from sources"); (3) 81 e 82 usam métodos virtuais, 83 e 84 construtor e destrutor; (4) as condicionais de 01 a 18 incluem retornos de funções (08, 11, 12); (5) nota de que nem todo CWE tem todas as variantes (416 e 457: só 01 a 18, 63 e 64). A frase longa foi dividida.
- **Para o autor decidir, sem alteração:** linha 1984 chama 01 a 18 e 31 de "variantes que cabem em uma função", mas 32 e 34 também estão em uma função (cabeçalho do Juliet: "within the same function"); linha 2113 define variante funcional só como tipo de dado, enquanto o parágrafo novo inclui a função de alocação (no C do CWE-415 só muda o tipo, mas no CWE-401 há `char_calloc`, `char_malloc` etc.); linha 1339 usa "variante sintática" como sinônimo de variante de fluxo.
- Recompilado: 83 páginas, sem referências indefinidas, sem *Overfull* novo.
