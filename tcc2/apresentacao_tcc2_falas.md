# Roteiro de falas: defesa do TCC2 (limite de 30 minutos; alvo de fala: cerca de 27 minutos)

Tempos entre parênteses são estimativas por slide. Lidas a 130 palavras por minuto, as falas somam cerca de 19 minutos; no ritmo de apresentação, mais lento, e com as transições entre os 22 slides, a estimativa fica entre 25 e 27 minutos, dentro do limite de 30. Cronometre um ensaio completo para confirmar.

## Capa (~15s)
**No TCC:** folha de rosto (título, autor, orientador, coorientador).
**No slide:** título completo do TCC, nome, instituição, orientador/coorientador, "São Paulo, 2026".

**Fala sugerida:**
"Boa tarde. Meu nome é Caio Xavier da Silva, e esta é a defesa do meu Trabalho de Conclusão de Curso: análise estática generativa com LLMs, otimizando a detecção de vulnerabilidades no SemGrep via uma abordagem multi-agente."

## Roteiro da apresentação (~10s)
**No TCC:** corresponde ao Sumário do documento.
**No slide:** `\tableofcontents`, com as seis seções da apresentação.

**Fala sugerida:**
"Vou passar pelo problema, pelas ferramentas, pelos trabalhos relacionados, pelos objetivos e pelo método, e chego aos resultados, que é onde fica a maior parte do tempo, antes da conclusão."

---

## 1. Problema e motivação

### Slide: O problema (~1,3 min)
**No TCC:** Capítulo 1, abertura (p. 11-12), e Seção 1.1 "Contextualização do problema" (p. 13-15).
> "Em 2014, a ausência de uma única verificação de tamanho em uma rotina de manipulação de memória da biblioteca OpenSSL[...] deu origem à vulnerabilidade conhecida como *Heartbleed* (CVE-2014-0160)." (Cap. 1, p. 11)
> "Estima-se que, no momento da divulgação, entre 24% e 55% dos servidores HTTPS do milhão de *sites* mais acessados do mundo estavam vulneráveis." (Cap. 1, p. 11)
> "Pesquisas revelam que menos de 5% das lógicas de detecção utilizadas na indústria são criadas por usuários comuns." (Tabela 1, p. 12)

**Fala sugerida:**
- Para dimensionar o problema: em 2014, a falta de uma única checagem de tamanho no OpenSSL deu origem ao Heartbleed.
- Qualquer pessoa, de fora, conseguia ler pedaços da memória do servidor: senhas, dados pessoais e até as chaves criptográficas.
- Entre 24% e 55% dos servidores HTTPS mais acessados do mundo ficaram vulneráveis, entre eles o Yahoo e a Receita Federal do Canadá.
- E isso não é exceção: cerca de 70% das vulnerabilidades críticas da Microsoft e do Chromium são erros de segurança de memória.
- A análise estática pega esse tipo de erro sem executar o código, mas depende de regras escritas à mão, e menos de 5% das lógicas de detecção da indústria são escritas por usuários comuns, porque exige muita especialização.
- A alternativa óbvia seria entregar o código inteiro a um LLM, mas isso custa dezenas de milhões de tokens, dias de processamento e traz risco de alucinação.
- A ideia do trabalho fica no meio: usar o LLM para escrever a regra uma vez, e deixar a ferramenta tradicional executá-la.

---

## 2. Ferramentas utilizadas

### Slide: Ferramenta: SemGrep (~1 min)
**No TCC:** Seção 2.2.1.6 "Análise estática baseada em regras" (p. 21-23) e Seção 1.1 (p. 15).
> "O SemGrep disponibiliza um *ruleset* oficial [...]; neste trabalho, a expressão *ruleset* tradicional designa as regras desse conjunto para a linguagem C, publicadas no registro público do SemGrep como o pacote `r/c`." (Seção 1.1, p. 15)
> "SemGrep converte código em uma árvore de sintaxe abstrata universal (UAST), aplicando um *pattern-matching* uniforme em mais de 30 linguagens." (Seção 2.2.1.6, p. 21)

**Fala sugerida:**
- O SemGrep é um analisador estático de código aberto: a regra é escrita em YAML, e o padrão imita a própria sintaxe da linguagem.
- Por baixo, ele converte o código numa árvore de sintaxe universal, o que permite o mesmo motor em mais de 30 linguagens.
- Dois recursos são centrais: a metavariável, que captura um valor e exige que ele se repita igual, e as reticências, que pulam qualquer trecho irrelevante.
- Além da busca por padrões, ele tem o modo taint, que explico no próximo slide.
- E o SemGrep tem um conjunto público de regras para C, o pacote `r/c`: é ele que eu chamo de regra tradicional. Das cinco CWEs do escopo, só a 416 e a 415 têm regra direta nesse pacote.

### Slide: Exemplo de regra SemGrep (~20s)
**No TCC:** Seção 1.1, Figura 2 (p. 15).

**Fala sugerida:**
- Este é o formato de uma regra. É esse tipo de regra, só que em C e para os erros de memória, que o framework gera automaticamente.

### Slide: Modo *taint*: como o SemGrep rastreia um dado (~1 min)
**No TCC:** Seção 2.2.1.7 "Modo *taint* e limites do SemGrep" (p. 23-25).
> "A regra nomeia três papéis: as **fontes** (`pattern-sources`), onde o dado passa a ser considerado contaminado; os **sumidouros** (`pattern-sinks`), onde o uso de um dado contaminado é perigoso; e, opcionalmente, os **desinfetantes** (`pattern-sanitizers`), onde a contaminação termina" (Seção 2.2.1.7, p. 23)
> "A opção `by-side-effect` resolve isso. Quando a fonte casa, a variável indicada por `focus-metavariable` passa a ser considerada contaminada daquele ponto do código em diante [...]" (Seção 2.2.1.7, p. 23)

**No slide:** à esquerda, fonte, sumidouro, desinfetante, propagação e `by-side-effect`; à direita, dois exemplos em C, um com alerta e outro sem.

**Fala sugerida:**
- Uma regra de taint tem três papéis: a fonte, onde o dado fica "contaminado"; o sumidouro, onde usar esse dado é perigoso e o alerta sai; e o desinfetante, onde a contaminação termina.
- Em C, o evento costuma ser um efeito colateral: `free(p)` não produz valor, mas muda o estado de `p`. A opção `by-side-effect` faz a própria variável ficar contaminada dali em diante.
- No exemplo: `free(p)` é a fonte e `p->campo` é o sumidouro, então sai alerta. Se no meio houver `p = NULL`, o desinfetante encerra o rastreamento.
- Essa é exatamente a forma da regra aprovada do CWE-416. Guardem essa opção, porque ela volta no CWE-415.

### Slide: Ferramenta: Juliet Test Suite (~35s)
**No TCC:** Seção 2.2.4.1 "Juliet Test Suite" (p. 31-32).
> "Esse conjunto foi utilizado para avaliar as regras produzidas para todos os CWEs selecionados neste trabalho." (Seção 2.2.4.1, p. 31)

**Fala sugerida:**
- O Juliet é uma coleção pública do NIST com milhares de casos sintéticos, cada um rotulado com a sua CWE e com duas versões: a vulnerável e a corrigida.
- Ele é a fonte de treino e teste da validação cruzada, é a exigência de zero falsos positivos do Gate, e também alimenta um dos modos de exemplo, o `pairs`.

### Slide: Pergunta de pesquisa (~35s)
**No TCC:** Seção 1.2 "Formulação do problema" (p. 16).
> "Um *framework* multi-agente baseado em LLMs é capaz de sintetizar regras para o SemGrep que detectem vulnerabilidades em código C com *recall* e precisão consistentemente superiores aos do *ruleset* tradicional da ferramenta?" (Seção 1.2, p. 16)

**Fala sugerida:**
- A pergunta central é esta: um framework com LLMs consegue gerar regras para o SemGrep com recall e precisão consistentemente superiores às regras tradicionais?
- O escopo é a linguagem C, o SemGrep como motor, e cinco CWEs de memória: vazamento, liberação dupla, uso após liberação, variável não inicializada e ponteiro nulo.

---

## 3. Trabalhos relacionados

### Slide: Trabalhos relacionados (~1,2 min)
**No TCC:** Seção 2.3 "Trabalhos correlatos" (p. 33-41) e Tabela 2 (p. 41).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (2.3.1, p. 35)
> "o RepoAudit consulta o modelo a cada auditoria, de modo que o custo se repete a cada execução [...], enquanto este trabalho utiliza a LLM apenas para gerar regras, que depois são executadas pelo SemGrep sem custo de inferência." (2.3.3, p. 40)

**Fala sugerida:**
- Três trabalhos recentes atacam o mesmo problema, cada um dando um papel diferente ao LLM.
- O KNighter gera verificadores para o Clang a partir de commits de correção: achou 92 bugs novos no Linux, mas 32% dos relatórios eram falsos positivos.
- Hou e colegas geram regras para o próprio SemGrep e superaram o KNighter em regras válidas, 41 contra 37, mas com intervenção humana a cada iteração.
- O RepoAudit é um agente que audita o repositório inteiro, com 78% de precisão, só que consulta o LLM a cada auditoria, então o custo se repete.
- A diferença deste trabalho: o LLM atua só para gerar a regra, com exemplos do Juliet, e depois quem executa é o SemGrep, sem custo de inferência.

---

## 4. Objetivos e método

### Slide: Objetivos e hipótese (~45s)
**No TCC:** Seção 1.3 "Objetivos e hipótese" (p. 16-17).
> "A hipótese desta pesquisa é a de que a geração automatizada de regras [...] produzirá taxas de detecção [...] consistentemente superiores e com maior identificação de *corner-cases* quando comparada aos conjuntos de regras predefinidas." (1.3.3, p. 17)

**Fala sugerida:**
- O objetivo geral era um framework com recall e precisão superiores ao ruleset tradicional em pelo menos cinco CWEs.
- Os específicos: delimitar os limites semânticos da abordagem, medir o ganho em recall, precisão e F1, e ver se modelos pequenos, em hardware local, dão conta.
- A hipótese tem duas partes: taxas consistentemente superiores, e mais corner-cases identificados. Vou voltar a essas duas partes no fim.

### Slide: Arquitetura implementada e protocolo (~1,6 min)
**No TCC:** Seção 3.2.2 "Arquitetura efetivamente implementada" (p. 42-45), Seção 2.2.4.4 (métricas, p. 32-33) e Seção 3.2.6 "Protocolo de avaliação" (p. 50-51).
> "Uma regra é considerada **aprovada** quando satisfaz, no conjunto de treinamento, os três critérios do *gate* definidos na Seção 3.2.6" (3.2.2, p. 44)
> "Esse critério não verifica se o alerta aponta a linha exata do defeito, o que favorece regras amplas [...] Por isso, neste trabalho, o *recall* só é tomado como evidência quando acompanhado de zero falso positivo no Juliet e de ruído baixo em código real" (2.2.4.4)

**Fala sugerida:**
- O sistema tem dois papéis de LLM, o gerador e o corretor, e no meio um componente determinístico, o Gate, que valida a sintaxe, roda o SemGrep de verdade e mede.
- O critério de aprovação é rigoroso de propósito, e é decidido no treino: recall de pelo menos 50%, zero falsos positivos no Juliet e no máximo 0,1 alerta por mil linhas no git/git, um projeto real que assumo correto. Essa taxa de alertas é o que chamo de ruído.
- Um detalhe importante sobre o recall: seguindo a forma usual de avaliar no Juliet, um alerta em qualquer linha da função vulnerável conta como acerto, não só na linha exata do defeito. Isso favorece regras amplas. Por isso o recall sozinho não diz nada: ele só vale junto com zero falsos positivos e ruído baixo.
- Se a regra é reprovada, o corretor recebe o relatório do Gate e tenta de novo, até seis vezes. O corretor tendia a repetir a mesma regra, o que motivou o `field_correct`, que corrige só o campo apontado.
- A avaliação é por validação cruzada em cinco dobras, separadas por variante de fluxo do Juliet. Cada dobra é uma síntese completa, com o seu próprio Gate, e cada configuração foi repetida com até cinco sementes.

### Slide: Arquitetura implementada: fluxo (~25s)
**No TCC:** Seção 3.2.2, Figura 9 (p. 44).

**Fala sugerida:**
- Em resumo visual: o gerador escreve a regra, o Gate avalia, se aprovada ela vai para o conjunto final, e se reprovada o corretor gera uma nova versão, que volta para o Gate.

---

## 5. Resultados

*(É o bloco mais longo. Fale devagar nos números do slide de comparação.)*

### Slide: Configurações avaliadas (~1,4 min)
**No TCC:** Seção 3.2.3 "Formatos de saída das regras" (p. 45-47), Seção 3.2.5 "Combinações de modelos avaliadas" (p. 49-50) e Tabela 4 (p. 50); modos de exemplo na Seção 3.2.2 (p. 42-45).
> "a combinação D [...] demonstrou-se necessária para a obtenção dos melhores resultados [...]; a combinação C, baseada em um modelo de 4 bilhões de parâmetros, não foi capaz de reproduzir os ganhos obtidos pelo mecanismo `field_correct`." (3.2.5, p. 49)

**Fala sugerida:**
- Antes dos números, três eixos que mudam de uma configuração para outra.
- O formato de saída é quanto de liberdade o gerador tem: de YAML livre até o formsearch, em que a saída é presa por uma gramática formal.
- A combinação de modelo é qual LLM gera e corrige. As duas que importam são a C, um modelo de 4 bilhões de parâmetros, e a D, um modelo de 30 bilhões do tipo mistura de especialistas, em que só uns 3 bilhões trabalham por token. As outras foram exploratórias, e o detector inicial é sempre o mesmo modelo pequeno.
- E o modo de exemplos é o que o gerador vê antes de escrever: o relatório textual do detector, que é o padrão; os pares vulnerável e corrigido do Juliet; ou os achados de um analisador de grafos que construí, sem LLM.
- O modo `pairs` é o da única configuração aprovada. Então, quando eu disser "combo D, template, pairs", é o modelo de 30 bilhões, formato template, aprendendo com pares.

### Slide: Modo de exemplos: `graph` (~45s)
**No TCC:** Seção 3.2.4 "O analisador de grafos de eventos" (p. 47-49) e Seção 3.4.5, item (v), com a Tabela 9 (p. 60-61).
> "Substituir os achados do detector pelos achados do analisador de grafos como exemplo (`example_mode=graph`) tornou a regra do CWE-416 mais abrangente, não mais silenciosa" (3.4.5, item v, p. 60)

**Fala sugerida:**
- O analisador de grafos aponta as duas linhas exatas do defeito, a liberação e o uso. Parecia o exemplo ideal.
- Usando os achados dele, o recall do CWE-416 subiu de 72% para 92%, mas a precisão caiu de 89% para 70%, e o ruído quase dobrou.
- O achado diz onde está o defeito, mas não ensina o modelo a excluir a própria linha da liberação. A regra ficou mais abrangente, não mais silenciosa.

### Slide: Mecanismos do corretor: `guard` e `project_apis` (~25s)
**No TCC:** Seção 3.2.2 (p. 45).

**Fala sugerida:**
- Dois mecanismos do corretor: o `guard` nunca deixa uma correção trocar a melhor regra por uma pior, e o `project_apis` coloca no prompt os nomes das funções de memória do projeto. O efeito dos dois aparece daqui a dois slides.

### Slide: Síntese dos resultados por CWE (~1,2 min)
**No TCC:** Seção 3.4, Tabela 7 (p. 54).
> "A Tabela [7] sintetiza o melhor resultado obtido para cada categoria de vulnerabilidade avaliada ao longo do trabalho." (3.4, p. 54)

**Fala sugerida:**
- Este é o resultado geral: só o CWE-416 teve regra aprovada pelo Gate, em duas das cinco sementes.
- O CWE-415 tem recall relevante, de 43% a 76%, mas nunca passou. O 401 e o 476 ficaram em torno de 25%, e o 457 em até 5%.
- Cuidado com a coluna de recall: é a média das cinco dobras de cada semente, incluindo as reprovadas. A dobra que de fato passou no Gate teve 57%, porque as de recall mais alto eram justamente as que geravam ruído.
- E o asterisco: com ou sem o `guard`, foram duas dobras aprovadas, com a mesma regra. Ou seja, o `guard` não mostrou efeito.

### Slide: CWE-416: evolução até a melhor configuração (~1,2 min)
**No TCC:** Seção 3.4.3 (p. 56-58), Tabela 8 (p. 56) e Figura 10 (p. 57); item (iii) da Seção 3.4.5 (p. 60).
> "Somar `guard` e `project_apis` a `example_mode=pairs` multiplicou os falsos positivos no Juliet por 6 a 7 e o ruído no código real por cerca de 10 [...], e uma rodada dedicada isolou o `project_apis` como causa." (3.4.5, item iii, p. 60)

**Fala sugerida:**
- A configuração `pairs` já tinha recall alto, mas de 84 a 320 falsos positivos.
- Somei os dois mecanismos que pareciam bons isoladamente, e o resultado foi o contrário: os falsos positivos foram para a faixa de 600 a 800.
- Uma rodada dedicada isolou a causa: era o `project_apis`. Mais informação no prompt confundiu o modelo.
- Mantendo só o `guard`, os falsos positivos caíram para 12 a 216, e duas sementes tiveram alguma dobra aprovada. Mas, no total de dobras aprovadas, empatou com a configuração sem ele.
- E a dobra aprovada teve 57% de recall com 0,03 alerta por mil linhas: passou por ser a mais silenciosa, não a mais abrangente.

### Slide: CWE-415: a lição metodológica das repetições (~1,2 min)
**No TCC:** Seção 3.4.4 (p. 58-59) e Figura 11 (p. 58).
> "um resultado obtido com poucas repetições pode enganar [...] A causa dessa variação, porém, não é a semente em si [...] o que varia muito é a dobra individual, que testa poucas variantes de fluxo cada uma, e o próprio caminho da geração." (3.4.4)

**Fala sugerida:**
- No CWE-415, as duas primeiras sementes deram 63,8% e 64,8%. Pareciam estáveis.
- Com cinco sementes, apareceram 47%, 43% e 76%: uma amplitude de 33 pontos na mesma configuração.
- A lição é metodológica: com poucas repetições, um resultado engana, e a variação pode ser do tamanho do efeito de um mecanismo.
- A causa, olhando as 478 dobras, não é a semente em si: é cada dobra, que testa poucas variantes, e o caminho que a geração toma. Reexecutei as sementes aprovadas do 416 com os mesmos parâmetros: continuaram com alguma dobra aprovada, mas não as mesmas dobras.
- E o 415 nunca foi aprovado porque recall alto e ruído baixo nunca aconteceram juntos.

### Slide: CWE-416: regra aprovada contra a tradicional (~2,3 min, slide mais importante)
**No TCC:** Seção 3.4.6 "Comparação com um analisador estático tradicional" (p. 64-66), Tabela 11 (p. 65) e Figura 12 (p. 65).
> "A comparação que corresponde ao que o *framework* efetivamente entrega é a da regra aprovada: avaliada sobre o mesmo conjunto que a regra tradicional, ela detecta 52,2% dos casos do CWE-416 (72 de 138) sem nenhum falso positivo, com F1 de 0,69 contra 0,276." (3.4.6)

**No slide:** tabela com três linhas (tradicional; média por semente; regra aprovada) e quatro tópicos (McNemar; 4 de 50 e regra escrita à mão; médias incluem reprovadas; CWE-415).

**Fala sugerida:**
- Este é o resultado central.
- A regra tradicional do SemGrep para uso após liberação, baixada do registro público, tem recall de 17,4%: deixa passar cerca de cinco em cada seis casos.
- A linha que importa é a última: a regra que o Gate aprovou, rodada no mesmo conjunto, pega 52,2% dos casos sem nenhum falso positivo. Supera a tradicional em recall e em precisão, e o F1 vai de 0,28 para 0,69.
- Testei se essa diferença é real com um teste pareado de McNemar sobre os 138 casos: p menor que 0,001.
- Agora, dois pontos de honestidade. Primeiro, o processo chegou a essa regra em só 4 de 50 dobras. Segundo, ela detecta exatamente os mesmos 72 casos que uma regra de desreferência que eu escrevo à mão em poucas linhas. O valor está em o sistema chegar sozinho a ela, não em ir além de um especialista.
- A linha do meio, de 89% a 100%, é a média das dobras, e inclui regras que o Gate reprovou: não é o que o sistema entrega.
- No CWE-415, sem regra aprovada, as médias superam o pacote tradicional inteiro em recall, 43% a 76% contra 28,7%.
*(Pausa curta. É o número que a banca vai lembrar: 52% sem falso positivo, contra 17%.)*

### Slide: Por que os outros CWEs não passaram (~2,3 min)
**No TCC:** Seção 2.2.1.7 (p. 23-25), Seção 3.4.1 (p. 55), Seção 3.4.5, itens (iv) a (vi) (p. 59-63), e Seção 3.4.8 (p. 69-72).
> "**CWE-415** [...] a condição é expressável: a fonte e o sumidouro são o mesmo padrão sintático (`free($P)`), e a opção `by-side-effect: only` faz a fonte não contaminar a própria ocorrência [...]." (3.4.5, item vi, p. 62)
> "O fato de essas causas se manterem idênticas através de métodos tão distintos quanto um modelo de 30 bilhões de parâmetros [...] um gerador determinístico por síntese de padrões e um programa que compila a lógica do grafo diretamente em uma regra fixa [...] é o principal indício deste trabalho de que o limite não está na busca, mas no destino dela [...] é um argumento apoiado em tentativas que falharam, e não uma prova" (3.4.5, item vi)

**Fala sugerida:**
- Investiguei por que os outros quatro não passaram, e separo dois tipos de limite do SemGrep: o da linguagem, se dá para escrever a condição, e o do motor, se ele consegue calcular o que foi escrito.
- No CWE-457, o motor taint não parte de uma variável declarada sem valor, e uma regra de busca escrita à mão chega a uns 31%.
- O CWE-415 é o caso mais interessante. A liberação dupla dá para escrever: com a opção `by-side-effect: only`, que vimos no começo, a primeira liberação não contamina a si mesma. Medi essa regra: precisão de 95%, mas recall de 41,9%, porque o motor só enxerga uma função por vez. E o gerador nunca teve como achar essa opção, porque a documentação que eu dava a ele só mostrava a outra.
- No CWE-401, o vazamento é uma condição sobre todos os caminhos até a saída da função, e não uma relação entre dois pontos. No CWE-476, é a ausência de um teste de nulo ao longo de um caminho.
- Três métodos bem diferentes falharam pela mesma causa: o LLM de 30 bilhões, um gerador determinístico sem LLM, e uma regra compilada direto do analisador de grafos. A única coisa em comum é que todos terminam numa regra SemGrep.
- Isso é um argumento, não uma prova. Eu mesmo já tinha atribuído o CWE-415 à linguagem, e depois achei a opção que escrevia a condição.

### Slide: Custo e ameaças à validade (~1,5 min)
**No TCC:** Seção 3.4.9 "Custo em *tokens* e tempo" e Tabela 15 (p. 72); Seção 4.3 "Ameaças à validade" (p. 76-77); Seção 3.2.4 (16 *commits*, p. 48-49).
> "Como a combinação D aprovou 4 das 261 execuções do CWE-416, cada regra aprovada custou cerca de 1,2 milhão de *tokens* e [...] cerca de 6,5 horas de processamento na máquina local." (3.4.9)
> "As configurações tratadas como as melhores de cada CWE foram escolhidas depois de examinar os resultados [...] sem um conjunto de validação separado" (4.3)

**Fala sugerida:**
- Quanto custa: cada execução de síntese usa de 15 a 20 mil tokens, quase tudo de entrada, porque cada correção reenvia a documentação e a regra anterior. Uma regra aprovada saiu por cerca de 1,2 milhão de tokens e umas 6,5 horas na minha máquina. Mas esse custo é pago uma vez: depois, a regra roda no SemGrep sem LLM.
- E as ameaças à validade que eu mesmo levanto:
    - Escolhi a melhor configuração depois de ver os resultados; as sementes rodadas depois da escolha confirmam só em parte.
    - O recall é por função, não pela linha exata do defeito.
    - Tudo foi medido no Juliet e em um único repositório de negativos. Em 16 commits reais de correção do git/git, as regras não apontaram as correções melhor do que o acaso.
    - E o que se reproduz é "a semente tem alguma dobra aprovada", não "esta dobra é aprovada".

---

## 6. Conclusão

### Slide: Conclusão (~1,8 min)
**No TCC:** Seção 4.1 "Retomada do problema e dos objetivos" (p. 73-74), Seção 4.2 "Contribuições para a Computação" (p. 74-76) e Seção 4.4 "Limitações e trabalhos futuros" (p. 78).
> "O valor demonstrado é, portanto, o de chegar automaticamente, a partir de exemplos e sem intervenção humana, a uma regra que um especialista escreve em poucas linhas, e não o de produzir uma regra além do alcance de um especialista" (4.1)
> "Contribui-se ainda com um diagnóstico que distingue [...] um limite de **busca** de um limite de **linguagem-alvo**." (4.2, p. 75)

**No slide:** hipótese parcialmente confirmada; não refutada no CWE-416; *corner-cases* não testados; objetivos parcialmente alcançados; contribuição; próximos passos.

**Fala sugerida:**
- Voltando à hipótese: ela não se confirma na forma ampla, porque só um dos cinco CWEs passou.
- No CWE-416, ela não é refutada: a regra aprovada supera a tradicional em recall e precisão, no Juliet, com significância estatística. Mas é preciso dizer o que foi aprovado: uma regra equivalente à que um especialista escreve à mão. O ganho é chegar a ela de forma automática.
- A parte dos corner-cases eu não consegui testar, e digo isso no texto.
- Os três objetivos específicos foram alcançados em parte: encontrei limites da ferramenta, e não corner-cases superados; a comparação só foi possível em dois CWEs; e o modelo de 4 bilhões roda tudo, mas as aprovações vieram do de 30 bilhões.
- A contribuição principal é distinguir um limite de busca de um limite da linguagem-alvo, o que serve a quem tentar gerar regras para qualquer ferramenta baseada em padrões, e mostrar que poucas repetições enganam.
- Os próximos passos: validar em outros repositórios de negativos, classificar os alertas do git/git, e testar motores sensíveis a caminho, como CodeQL e Joern, para os CWEs que o SemGrep não alcançou.
- Obrigado.

### Slide: Obrigado! (~10s)
**No TCC:** não se aplica.
**No slide:** contato e o endereço do repositório com o código, os dados e as medições.
*(Sem fala adicional. Pausa e espera a primeira pergunta.)*

---

## Apêndice, só usar se a banca perguntar (sem tempo fixo)

Estas entradas não são slides da apresentação principal: servem só como consulta rápida para a arguição. Não precisa decorar um discurso, só saber onde cada número está.

### Trabalhos correlatos
*(O resumo agora está no corpo da apresentação, seção 3; esta é a versão de consulta, com as citações do TCC.)*
**No TCC:** Seção 2.3 "Trabalhos correlatos" (p. 33-42): 2.3.1 KNighter (p. 34-36), 2.3.2 Hou et al. (p. 36-38), 2.3.3 RepoAudit (p. 38-40), 2.3.4 "Síntese comparativa" + Tabela 2 (p. 41).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (2.3.1, p. 35)
> "[...] criaram 41 regras válidas comparadas com as 37 geradas por [...]" (2.3.2, p. 38)
> "O agente [RepoAudit] [...] totalizando 40 verdadeiros positivos e 11 falsos positivos, uma precisão de 78,43%." (2.3.3, p. 39)

**Fala sugerida:**
"Se a banca perguntar como isso se compara com a literatura: o KNighter foi pioneiro, gerando checkers para o Clang a partir de commits, mas 32% dos relatórios de bug dos checkers plausíveis eram falsos positivos. O Hou et al. também sintetiza regras SemGrep e superou o KNighter em número de regras válidas. O RepoAudit é o mais sofisticado, um agente com memória, mas ele reconsulta o LLM a cada auditoria, o que tem custo recorrente. A diferença central do meu trabalho é que o LLM só atua na geração da regra; a execução final no SemGrep não tem custo de inferência nenhum."

### Diagnóstico adicional: por que o gate reprova (Seção 3.4.7)
**No TCC:** Seção 3.4.7 "Diagnóstico adicional: por que o *gate* reprova e de onde vem a variação" (p. 66-69) + Tabela 12 (p. 67) e Tabela 13 (p. 69).
> "Fora do CWE-416, nenhuma dobra satisfaz os três critérios, e cada CWE falha por um motivo distinto." (3.4.7, p. 67)
> "As quatro dobras aprovadas [...] detectam exatamente os mesmos 72 dos 138 casos do Juliet (52,2%) [...]." (3.4.7, p. 58)

**Fala sugerida:** *(só para consulta, se a banca perguntar "por que não passou?")*
- CWE-416: o recall não é o problema (25 de 25 dobras com recall ≥ 50%); o que falha é conjugar zero FP (8 de 25) com ruído ≤ 0,1 alerta/KLOC (2 de 25). As duas dobras que passam são as aprovadas, com o menor recall (57%).
- CWE-415: recall alto em 17 de 23 dobras, mas com ruído mediano de 6,7 alertas/KLOC (67 vezes o limite). A única dobra com recall alto e ruído baixo tem 120 FP no Juliet. E 44 dos 272 casos (16%) são C++ gravado como `.c`: o teto de qualquer regra de C é 83,8%.
- CWE-476: a regra silenciosa não detecta nada; a que detecta tem ruído de pelo menos 110 alertas/KLOC. CWE-401: sete de oito dobras silenciosas, duas com recall de 61 a 65%, mas com 102 a 113 FP. CWE-457: nenhuma dobra chega a 50% de recall.
- O ruído é da regra, não da partição do git/git (98,5 a 99,7% da variância). As quatro dobras aprovadas valem 0,050 a 0,058 alertas/KLOC no repositório inteiro, e o limite vale em 100% de 2000 partições aleatórias de treino.
- As quatro aprovadas são, em comportamento, a mesma regra: os mesmos 72 de 138 casos, os mesmos de uma regra escrita à mão. O `guard` não aumentou as aprovações (o `pairs` sozinho também tem 2 de 25).
- Variância: a configuração explica 53% do recall e 64% do ruído; a semente, de 4 a 5%. A lição das sementes vale para casos específicos, não como regra geral.

### CWE-415 sob `by-side-effect: only` (Seção 3.4.8)
**No TCC:** Seção 3.4.8 "O CWE-415 sob a opção *by-side-effect: only*" (p. 69-72) + Tabela 14 (p. 70).
> "O que mantém o CWE-415 reprovado é o *recall*, de 41,9% (114 dos 272 casos) no conjunto, porque a regra só acompanha o fluxo dentro de uma função" (3.4.8, p. 71)
> "A leitura manual de 30 alertas sorteados entre os 266 não encontrou nenhuma liberação dupla." (3.4.8, p. 70)
> "o texto de documentação fornecido ao modelo descreve apenas `by-side-effect: true`, e a gramática do formato `form` força essa opção na fonte e no desinfetante." (3.4.8, p. 71)

**Fala sugerida:** *(só para consulta, se a banca perguntar "o limite do 415 é mesmo da linguagem?")*
- A explicação inicial era que fonte e sumidouro são o mesmo `free` e o motor casava a ocorrência contra si mesma. A documentação do SemGrep tem a opção `by-side-effect: only`, que evita isso.
- Medi uma regra com `only` e a mesma regra com `true`, que é o estilo das regras geradas. A de `true` marca todos os `free`: recall 83,8%, precisão 41,8%, 636 falsos positivos e 6,42 alertas/KLOC no git/git, da mesma ordem dos 6,7 das regras sintetizadas. A de `only` tem recall 41,9%, precisão 95,0% e 6 falsos positivos.
- Os 41,9% são o que alcança uma regra que só enxerga uma função: 100% das 19 variantes do Juliet que cabem em uma função, e 0% das que cruzam funções ou arquivos, usam ponteiros para ponteiros ou uniões, e dos 44 casos de C++.
- No git/git, a regra com `only` deu 266 alertas, 0,67/KLOC. Mas o ruído é da forma da regra: restrita a identificadores simples, 0,043/KLOC; tratando também reatribuições e passagem por endereço, 0,015/KLOC, sem mudar nada no Juliet. Essas duas versões foram escritas depois de ler os alertas do git, então estão ajustadas a ele.
- Mesmo sem ruído, nenhuma das 25 dobras passa: as duas com recall ≥ 50% têm no treino o falso positivo da variante 17 (um laço que roda uma vez só), e as cinco sem falso positivo têm recall de 33% a 43%.
- Dos 30 alertas sorteados, nenhum é liberação dupla: 12 liberam um campo e depois o objeto, 15 liberam um elemento por iteração de um laço, 3 reatribuem o ponteiro por parâmetro de saída.
- Conclusão: o CWE-415 é limite do motor da edição Community (uma função só, o que segura o recall), não da linguagem; o ruído era da forma da regra. E o gerador não podia achar a opção: o texto de documentação e a gramática do formato `form` só conhecem `by-side-effect: true`.
- Ressalvas: as regras foram escritas depois de conhecidos os resultados, e as duas versões com pouco ruído foram ajustadas lendo os alertas do git/git. Não testei a edição Pro nem refiz a síntese do CWE-415 com a opção no contexto do gerador; ficam como trabalho futuro.

### O analisador de grafos de eventos
**No TCC:** Seção 3.2.4 "O analisador de grafos de eventos: um componente complementar e determinístico" (p. 47-49).
> "o analisador atingiu 134 dos 138 casos de CWE-416 do Juliet Test Suite, sem nenhum falso positivo, e manteve-se abaixo do limite de 0,1 alertas por KLOC em parte dos projetos de código real nunca utilizados em seu desenvolvimento (*tmux* e *SQLite*), embora tenha falhado em outros (no *vim*, uma única função de liberação inferida incorretamente respondeu por 179 dos 234 alertas emitidos [...])." (3.2.4, p. 47)

**Fala sugerida:**
"Esse é um componente que construí à parte, sem nenhum LLM, só para testar se uma abordagem totalmente determinística chegaria ao mesmo critério de qualidade. Ele constrói um grafo de eventos de memória por função e faz busca de alcançabilidade. Sozinho, ele acertou 134 dos 138 casos de CWE-416 do Juliet, sem nenhum falso positivo, e passou no critério de ruído real em projetos como tmux e SQLite, mas falhou no vim, porque inferiu errado uma função de liberação, e no PostgreSQL. Também usei os achados dele como exemplo para o gerador, mas isso é outra história, está no texto."
- Se perguntarem se ele acha bugs reais: em 16 commits de correção do git/git, ele apontou 2, os dois certos e sem nenhum outro alerta nesses arquivos. Duas regras sintetizadas do CWE-416 apontaram 5 de 16 cada uma, mas isso não é melhor que o acaso, porque 36% das linhas com free() desses arquivos já têm um alerta de cada regra por perto. Recall em bugs reais é baixo nas duas abordagens.

### Formatos de regra e combinações de modelo
**No TCC:** Seção 3.2.3 "Formatos de saída das regras" (p. 45-47) + Seção 3.2.5 "Combinações de modelos avaliadas" (p. 49-50) + Tabela 4 (p. 50) + Seção 3.4.2 "Mecanismo `field_correct`: um ganho real, porém inconsistente" (p. 55-56), para o detalhe do `field_correct`.
> "cinco formatos distintos de saída foram implementados [...]: `yaml` [...] `spec` [...] `template` [...] `form` [...] `formsearch`." (3.2.3, p. 45)
> "a combinação D [...] demonstrou-se necessária para a obtenção dos melhores resultados [...]; a combinação C, baseada em um modelo de 4 bilhões de parâmetros, não foi capaz de reproduzir os ganhos obtidos pelo mecanismo `field_correct`." (3.2.5, p. 49)

**Fala sugerida:**
"Testei cinco formatos de saída, do mais livre (YAML puro) ao mais restrito (formsearch, com gramática formal). E testei seis combinações de modelo, de 3 bilhões a 30 bilhões de parâmetros. O ponto principal: um modelo de 4 bilhões roda localmente e funciona, mas só o modelo de 30 bilhões conseguiu aproveitar o mecanismo de correção mais refinado, o field_correct."

### Contribuições (Design Science Research)
**No TCC:** Seção 4.2 "Contribuições para a Computação" (p. 74-76), itens (1)-(4).
> "(1) **Constructo**: a caracterização, em formatos de saída de regra progressivamente mais restritos [...]. (2) **Método**: o mecanismo de correção por campo [...]. (3) **Modelo**: a demonstração empírica [...] de que a variação entre repetições da mesma configuração pode ser comparável, em casos específicos, ao efeito de mecanismos experimentais isolados, e de que essa variação vem das dobras [...] e do caminho da geração, não da semente em si [...]. (4) **Instanciação**: o *pipeline* completo e executável." (4.2, p. 75)

**Fala sugerida:**
"Organizei as contribuições nos quatro tipos de artefato do DSR: um constructo (a caracterização dos cinco formatos de regra), um método (a caracterização do field_correct como ganho condicional), um modelo (a evidência de que a variação entre sementes pode superar qualquer efeito experimental) e uma instanciação (o pipeline completo, que roda em hardware de consumo)."

### Combinações de modelo em detalhe
**No TCC:** Seção 3.2.5 e Tabela 4 (p. 49-50).

**Fala sugerida:** *(se a banca perguntar pelas combinações A a F)*
- Essa é a tabela completa das combinações.

- Todas usam o mesmo modelo pequeno, de 3 bilhões, para a detecção inicial; o que varia entre elas é só o modelo que gera e corrige a regra.

- Manter o modelo pequeno para a detecção inicial mantém o custo baixo para a análise total de projeto e apenas determina uma área de possíveis bugs.

- Diminuindo o trabalho para modelos mais pesados, atuando nos poucos achados encontrados.

- Vai de um modelo de 3 bilhões sozinho, no Combo A, até o Combo D.

- O Combo D tem 30 bilhões de parâmetros no total, mas é do tipo *Mixture-of-Experts*: a cada token, só uma fração pequena desses parâmetros entra em ação, cerca de 3 bilhões.

- Isso dá a capacidade de um modelo grande com o custo de processamento de um pequeno. O que ainda pesa é a memória então rodamos esse combo com *offload* parcial pra GPU.

- O Combo E é o mesmo modelo do D, mas sem trocar de modelo entre os papéis de gerador e corretor.

- O Combo F troca a família: é o Phi-4-mini, de 3,8 bilhões de parâmetros, em todos os papéis, serve para testar se os resultados dependem só da família Qwen.

- O Combo D foi necessário para os melhores resultados, o Combo C, de 4 bilhões, não conseguiu aproveitar o mecanismo de correção mais refinado, o field_correct.

### Modos de exemplo `findings` e `pairs` em detalhe
**No TCC:** Seção 3.2.2 (p. 42-45) e Seção 3.3.4 (p. 54).

**Fala sugerida:** *(se a banca perguntar pela diferença entre os modos)*
- O modo de exemplos define o que eu mostro para o gerador antes de pedir a regra, tem quatro valores: findings, pairs, graph e none.

- findings é o padrão: o gerador recebe o relatório textual de um detector inicial, um modelo menor, de 3 bilhões de parâmetros, descrevendo em linguagem natural onde ele acha que está o defeito.

- Foi o modo usado nas primeiras rodadas, antes de eu testar qualquer alternativa.

- O problema é que essa descrição é só texto, não aponta as linhas exatas do código envolvidas.

- Em pairs, o gerador recebe, lado a lado, o próprio par de código do Juliet: a versão vulnerável e a versão corrigida do mesmo trecho.

- É o parâmetro da única configuração que conseguimos aprovar pelo Gate em validação cruzada com o critério de código real. (Uma regra anterior chegou a ser aprovada numa divisão única, antes de o critério de código real existir.)

- A vantagem sobre o findings é mostrar para o modelo não só onde está o defeito, mas o que diferencia o código com bug do código seguro.

### Dois tipos de limite do SemGrep em detalhe
**No TCC:** Seção 2.2.1.7 (p. 23-25).

**Fala sugerida:** *(se a banca perguntar o que significa limite da linguagem e limite do motor)*
- "Limite do SemGrep" quer dizer duas coisas diferentes, e vale separar.
- O **limite da linguagem** pergunta: dá para *escrever* a condição? A linguagem descreve formas de código e relações entre pontos nomeados.
    - Se a vulnerabilidade é uma ausência (por exemplo, "em nenhum caminho foi liberado" ou "em nenhum caminho houve teste de nulo"), não encontrei forma nem par de pontos que a descreva, nem com modelo nem escrevendo à mão.
    - É o caso do CWE-401 e do CWE-476.
- O **limite do motor** pergunta outra coisa: a regra *foi escrita*, mas o motor consegue *calcular* o que ela diz?
    - Os limites documentados do motor: a análise fica restrita a uma função, não tem sensibilidade a caminho e não tem análise de ponteiros.
    - E há comportamentos que a documentação não descreve, como o do CWE-457: a mesma declaração de variável que o modo de busca encontra não inicia o rastreamento em modo *taint*.
    - O CWE-415 também cai aqui: a condição pode ser escrita, mas o motor não acompanha o fluxo entre funções, e isso segura o recall.
- As saídas são diferentes. No limite do motor dá para trocar o modo (busca no lugar de *taint*) ou a edição do analisador. No limite da linguagem, só trocando de formalismo: CodeQL, Joern, ou as consultas do grafo de eventos.
- A fronteira nem sempre é nítida: sem sensibilidade a caminho, uma condição sobre caminhos fica inexprimível na prática.

### Os três métodos que falharam pela mesma causa
**No TCC:** Seção 3.4.5, item (vi) (p. 61-63).

**Fala sugerida:** *(se a banca perguntar por que o problema não é do modelo)*
- O que sustenta essa conclusão é que três métodos completamente diferentes falharam pela mesma causa.
    - A primeira é o modelo de 30 bilhões, orientado pelos achados do grafo, usa LLM e passa pelo ciclo gerador-corretor normal, com busca.
    - A segunda é o gerador determinístico, o `method_synthesis`, sem LLM nenhum. Ele testa combinações de padrões de código tiradas dos próprios achados do grafo, e vai guardando só o que cobre mais casos sem dar falso positivo. É busca por tentativa e erro, não rede neural.
    - A terceira é uma regra compilada direto da lógica do grafo, sem LLM e sem busca nenhuma, só traduzo mecanicamente o que o analisador de grafos já sabe pra sintaxe do SemGrep.

- Por que isso descarta o modelo e o método?
    - Se o problema fosse do modelo, as abordagens 2 e 3, que não usam LLM, deveriam escapar.
    - Se o problema fosse do método de busca, a abordagem 3, que não faz busca nenhuma, deveria escapar.

- Nenhuma escapou. As três erram pela mesma causa, específica de cada CWE. 

- A única coisa que elas têm em comum é que todas precisam terminar numa regra SemGrep, e é aí, na linguagem de padrões em si, que tudo indica que mora o limite, não na busca que leva até ela.
    - É um argumento, não uma prova: o próprio CWE-415 eu tinha atribuído à linguagem, e depois achei uma opção do SemGrep que escrevia a condição.

---

### CWE-415: números da regra com `by-side-effect: only`
**No TCC:** Seção 3.4.8 (p. 69-72).

**Fala sugerida:**
- No CWE-415, o limite é do motor, não da linguagem, e isso eu só confirmei depois, com uma medição adicional.
    - A liberação dupla *pode* ser escrita: o SemGrep tem a opção `by-side-effect: only`, que faz a fonte não contaminar a própria ocorrência. Com ela, uma regra de poucas linhas distingue a primeira liberação da segunda.
    - Medi essa regra: no Juliet, 95% de precisão, mas recall de 41,9%, porque ela só enxerga o que acontece dentro de uma função. No código real do git, essa versão deu 0,67 alerta por KLOC, mas restringindo a regra a identificadores simples e tratando reatribuições cai para 0,015, bem abaixo do limite. O ruído era da regra, não do motor.
    - O que sobra é o recall: a edição Community não vê além de uma função, e por isso a regra fica em 41,9%, abaixo do piso de 50%.
