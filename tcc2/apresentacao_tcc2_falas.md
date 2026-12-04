# Roteiro de falas — Defesa TCC2 (alvo: ~20 minutos)
## Capa (~15s)
**No TCC:** folha de rosto (título, autor, orientador, coorientador).
**No slide:** título completo do TCC, nome, instituição, orientador/coorientador, "São Paulo, 2026".

**Fala sugerida:**
"Boa tarde. Meu nome é Caio Xavier da Silva, e esta é a defesa do meu Trabalho de Conclusão de Curso: análise estática generativa com LLMs, otimizando a detecção de vulnerabilidades no SemGrep via uma abordagem multi-agente."

## Roteiro da apresentação (~15s)
**No TCC:** corresponde ao Sumário do documento (os quatro capítulos: Introdução, Revisão Bibliográfica, Desenvolvimento, Conclusão).
**No slide:** `\tableofcontents` — lista as seis seções da apresentação: Problema e motivação / Ferramentas utilizadas / Trabalhos relacionados / Objetivos e método / Resultados / Conclusão.

**Fala sugerida:**
"Vou seguir seis blocos: o problema e a motivação, uma breve apresentação das ferramentas que uso, os trabalhos relacionados, os objetivos e o método, os resultados — que é onde vou passar a maior parte do tempo — e a conclusão."

---

## 1. Problema e motivação

### Slide: O problema (~1,5 min)
**No TCC:** Capítulo 1 — Introdução, abertura do capítulo, antes da Seção 1.1 (p. 13-16); e Seção 1.1 "Contextualização do problema" (p. 13-16).
> "Em 2014, a ausência de uma única verificação de tamanho em uma rotina de manipulação de memória da biblioteca OpenSSL[...] deu origem à vulnerabilidade conhecida como *Heartbleed* (CVE-2014-0160)." (Cap. 1, p. 11)
> "A falha permitia que qualquer pessoa lesse trechos da memória dos servidores afetados, expondo senhas, dados pessoais e chaves criptográficas." (Cap. 1, p. 11)
> "Estima-se que, no momento da divulgação, entre 24% e 55% dos servidores HTTPS do milhão de *sites* mais acessados do mundo estavam vulneráveis." (Cap. 1, p. 11)
> "A Microsoft relata que cerca de 70% das vulnerabilidades[...] são problemas de segurança de memória[...] cerca de 70% eram problemas de segurança de memória, e metade destas, do tipo uso de memória após a sua liberação." (Cap. 1, p. 11)
> "Pesquisas revelam que menos de 5% das lógicas de detecção utilizadas na indústria são criadas por usuários comuns." (Tabela 1 — *Limitações da análise estática tradicional*, p. 12, linha "Esforço Humano")
> "Estudos empíricos confirmam que essa abordagem pode consumir dezenas de milhões de *tokens* e exigir dias de processamento contínuo [...] Essa sobrecarga de contexto exacerba o risco de alucinações." (Seção 1.1, p. 14)

**Fala sugerida:**
- Para dimensionar o problema

- Em 2014, uma vulnerabilidade do CVE do OpenSSL deu origem ao Heartbleed.

- Na prática, essa falha permitia que qualquer pessoa, de fora, lesse pedaços da memória do servidor afetado como: senhas, dados pessoais e até as chaves criptográficas usadas para proteger a comunicação.

- Entre as organizações expostas estavam o Yahoo e a Receita Federal do Canadá; esta última confirmou publicamente o roubo dos números de seguro social de cerca de 900 contribuintes através dessa falha. (Fontes: Wilhelm, TechCrunch, 8/abr/2014, para o Yahoo; Williams, Computerworld, 14/abr/2014, para a Receita do Canadá.)

- Cerca de 70% das vulnerabilidades críticas da Microsoft, e uma proporção parecida no Chromium, são erros de segurança de memória.

- Conclusão:
    - O problema é que a análise estática tradicional depende de regras escritas à mão, e menos de 5% das lógicas de detecção usadas na indústria são criadas por usuários comuns, porque exige conhecimento muito especializado. 

- Uma alternativa seria jogar o código inteiro para um LLM.
    - Custo de dezenas de milhões de tokens, dias de processamento, e traz risco de alucinação.

---

## 2. Ferramentas utilizadas

### Slide: Ferramenta: SemGrep (~1 min)
**No TCC:** Seção 1.1 "Contextualização do problema" (p. 13-16) — introdução breve, no fechamento da seção; e Seção 2.2.1.6 "Análise estática baseada em regras" (p. 21-23, referencial teórico) — definição técnica completa.
> "O SemGrep é uma ferramenta de código aberto na qual o usuário descreve, em arquivos no formato YAML, regras cujos padrões imitam a própria sintaxe da linguagem analisada." (Seção 1.1, p. 15)
> "O SemGrep disponibiliza um *ruleset* oficial [...]; neste trabalho, a expressão *ruleset* tradicional designa as regras desse conjunto para a linguagem C, publicadas no registro público do SemGrep como o pacote `r/c`." (Seção 1.1, p. 15)
> "Formalmente, SemGrep é uma ferramenta de análise estática que suporta estruturas complexas e verificações básicas de fluxo de dados no código, permitindo inspeções sem execução [...] para identificar vulnerabilidades de segurança." (Seção 2.2.1.6, p. 21)
> "SemGrep converte código em uma árvore de sintaxe abstrata universal (UAST), aplicando um *pattern-matching* uniforme em mais de 30 linguagens." (Seção 2.2.1.6, p. 21)
> "Metavariáveis [...] são atribuídas quando SemGrep identifica um padrão que se encaixa [...] se a metavariável é reutilizada na mesma regra, o SemGrep exigirá que o valor capturado seja exatamente o mesmo, [...] o que relaciona duas partes do mesmo padrão." (Seção 2.2.1.6, p. 21)
> "Ellipsis/Curinga (...), representando qualquer sequência de coisas [...] tornando SemGrep uma ferramenta abstraída." (Seção 2.2.1.6, p. 22)

**Fala sugerida:**
- O SemGrep é um analisador estático de código aberto. 
    - A regra é escrita em YAML, e o padrão dela imita a própria sintaxe da linguagem analisada.
    - Diferente do CodeQL, por exemplo, que trata o código como um banco de dados relacional, com sua própria linguagem.

- Por trás dos panos, ele converte o código numa árvore de sintaxe universal, o que permite rodar o mesmo motor de busca em mais de 30 linguagens diferentes.

- Dois recursos são centrais: a metavariável, que captura um valor e exige que, se reaparecer na regra, seja exatamente o mesmo — é assim que ele relaciona duas partes do mesmo padrão.
- E as reticências, que deixam ignorar qualquer trecho irrelevante no meio do padrão.

- A ferramenta contém, além da busca por padrões, um modo *taint*, que rastreia um dado de uma fonte até um sumidouro em vez de casar um padrão isolado. Explico em seguida, em um slide próprio.

- E uma última coisa importante: o SemGrep tem um conjunto de regras público, de várias CWEs de diversas linguagens, mantido pela comunidade, é esse conjunto que será nossa "regras tradicionais".
    - Das cinco CWEs do nosso escopo, só duas têm regra tradicional direta nesse pacote: a 416, uso após liberação, e a 415, liberação dupla.

### Slide: Exemplo de regra SemGrep (~30s)
**No TCC:** Seção 1.1 "Contextualização do problema" (p. 13-16), Figura 2 "*Exemplo de regra criada para detectar uma senha embutida no argumento da função em Python*".
> "O SemGrep é uma ferramenta de código aberto na qual o usuário descreve, em arquivos no formato YAML, regras cujos padrões imitam a própria sintaxe da linguagem analisada, como ilustra a Figura [3]." (Seção 1.1, p. 15)
> Legenda da figura: "Fonte: Adaptado para português com finalidade de melhorar compreensão (Hou et al., 2025)."

**Fala sugerida:**
- É exatamente esse tipo de regra, só que em C e para os CWEs de memória, que o nosso framework gera automaticamente.

### Slide: Modo *taint*: como o SemGrep rastreia um dado (~45s)
**No TCC:** Seção 2.2.1.7 "Modo *taint* e limites do SemGrep" (p. 23-25). Fonte externa: documentação oficial do SemGrep (Semgrep, 2026a; 2026b; 2026c).
> "A regra nomeia três papéis: as **fontes** (`pattern-sources`), onde o dado passa a ser considerado contaminado; os **sumidouros** (`pattern-sinks`), onde o uso de um dado contaminado é perigoso; e, opcionalmente, os **desinfetantes** (`pattern-sanitizers`), onde a contaminação termina" (Seção 2.2.1.7, p. 23)
> "A opção `by-side-effect` resolve isso. Quando a fonte casa, a variável indicada por `focus-metavariable` passa a ser considerada contaminada daquele ponto do código em diante [...]" (Seção 2.2.1.7, p. 23)
> "se entre as duas linhas houver `p = NULL`, o desinfetante encerra o rastreamento e nada é reportado." (Seção 2.2.1.7, p. 24)

**No slide:** coluna da esquerda com os cinco conceitos (fonte, sumidouro, desinfetante, propagação, `by-side-effect`), com citação inline da documentação; coluna da direita com dois mini-exemplos em C: um com alerta e outro sem alerta por causa do `p = NULL`.

**Fala sugerida:**
- Antes de falar do que não funcionou, preciso explicar como o modo *taint* do SemGrep funciona, porque ele aparece nos resultados.
- Uma regra de *taint* tem três papéis:
    - A **fonte** é onde o dado passa a ser "contaminado".
    - O **sumidouro** é onde usar esse dado é perigoso, e é ali que o alerta sai.
    - E o **desinfetante** é onde a contaminação termina.
- A contaminação se propaga sozinha por atribuições, operadores e chamadas de função.
- Em C, o evento muitas vezes é um efeito colateral: `free(p)` não produz um valor que dê para seguir, mas muda o estado de `p`. A opção `by-side-effect` resolve isso: a própria variável `p` fica contaminada dali em diante.
- No exemplo da direita: `free(p)` é a fonte; depois, `p->campo` é o sumidouro, e o alerta sai. Se no meio houver `p = NULL`, o desinfetante encerra o rastreamento e não há alerta.
- Na prática, é essa a forma da regra aprovada do CWE-416: fonte no `free`, sumidouros nos usos do ponteiro, desinfetantes nas reatribuições.

### Slide: Ferramenta: Juliet Test Suite (~45s)
**No TCC:** Seção 2.2.4.1 "Juliet Test Suite" (p. 31-32).
> "O *Juliet Test Suite* é uma coleção de programas escritos em C/C++ e Java, contendo casos de teste sintéticos, que foram desenvolvidas como exemplos de vulnerabilidades." (Seção 2.2.4.1, p. 31)
> "A versão mais recente 1.3 para C/C++ possui mais de 64 mil casos de teste espalhados em mais de 100 mil arquivos." (Seção 2.2.4.1, p. 31)
> "Esse conjunto foi utilizado para avaliar as regras produzidas para todos os CWEs selecionados neste trabalho." (Seção 2.2.4.1, p. 32)

**Fala sugerida:**
- O Juliet Test Suite é uma coleção pública do NIST.
    - Possui milhares de casos de teste sintéticos em C, C++ e Java, cada um já rotulado com a CWE que representa.

- O ponto importante é que cada caso vem em par: uma versão vulnerável e uma versão corrigida do mesmo código.

- É a fonte de treino e teste da validação cruzada.

- Sendo também o piso de qualidade do Gate.
    - A regra só é aprovada se tiver zero falsos positivos nesse conjunto.

- Esse conjunto também foi utilizado para um dos modos de exemplo do gerador: o modo `pairs`.


### Slide: Pergunta de pesquisa (~1,5 min)
**No TCC:** Seção 1.2 "Formulação do problema" (p. 16).
> "Um *framework* multi-agente baseado em LLMs é capaz de sintetizar regras para o SemGrep que detectem vulnerabilidades em código C com *recall* e precisão consistentemente superiores aos do *ruleset* tradicional da ferramenta?" (citação direta, Seção 1.2, p. 16)
> "O escopo restringe-se à linguagem C, a cinco categorias de CWE [...] e ao SemGrep como motor de execução das regras." (Seção 1.2, p. 18) — a lista e definição das cinco CWEs está na Seção 2.2.2.2 "*Common Weakness Enumeration*" (p. 32, referencial teórico, fora do escopo dos 20 min).

**Fala sugerida:**
- Concluindo para a pergunta central do trabalho:
    - [Slide]
    - Com recall e precisão consistentemente superiores ao ruleset tradicional.

- Com o seguinte escopo e CWEs;
---

## 3. Trabalhos relacionados

*(Seção curta, incluída a pedido do autor: situa o trabalho na literatura antes dos objetivos. O detalhe de cada artigo fica na versão de consulta, no apêndice deste roteiro.)*

### Slide: Trabalhos relacionados (~1 min)
**No TCC:** Seção 2.3 "Trabalhos correlatos" (p. 33-42): 2.3.1 KNighter (p. 34-36), 2.3.2 Hou et al. (p. 36-38), 2.3.3 RepoAudit (p. 38-40).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (2.3.1, p. 35)
> "[...] criaram 41 regras válidas comparadas com as 37 geradas por [...]" (2.3.2, p. 38)
> "O agente [RepoAudit] [...] totalizando 40 verdadeiros positivos e 11 falsos positivos, uma precisão de 78,43%." (2.3.3, p. 39)

**Fala sugerida:**
- Três trabalhos recentes atacam o mesmo problema — as limitações da análise estática tradicional — e cada um dá um papel diferente ao LLM.

- O KNighter foi o pioneiro: a partir de commits de correção, o LLM sintetiza checkers para o Clang Static Analyzer.
    - Dos relatórios dos 37 checkers plausíveis, 32% eram falsos positivos; no total, foram 92 bugs novos no kernel do Linux.

- O Hou e colegas também sintetizam regras, mas para o SemGrep — o mesmo motor que eu uso.
    - Além de gerar, eles migram e otimizam regras entre linguagens, e superaram o KNighter em regras válidas: 41 contra 37.

- O RepoAudit é o mais sofisticado: um agente que audita o repositório inteiro, com memória e validadores.
    - Chega a 78% de precisão, mas consulta o LLM a cada auditoria — são cerca de 2,54 dólares por projeto, e esse custo se repete toda vez.

### Slide: Trabalhos relacionados: o que este trabalho muda (~45s)
**No TCC:** Seção 2.3.4 "Síntese comparativa" + Tabela 2 (p. 41); os parágrafos "Para o presente trabalho" de cada subseção (2.3.1 a 2.3.3) sustentam o contraste.
> "KNighter utiliza somente *commits* para seu treinamento [...] este trabalho recorre ao *dataset* de [Juliet]." (2.3.1, p. 36)
> "o RepoAudit consulta o modelo a cada auditoria, de modo que o custo se repete a cada execução [...], enquanto este trabalho utiliza a LLM apenas para gerar regras, que depois são executadas pelo SemGrep sem custo de inferência." (2.3.3, p. 40)

**Fala sugerida:**
- Na tabela, o que importa é o papel do LLM e a limitação que cada trabalho declara.
    - O KNighter fica preso ao ecossistema C/C++ e erra em lógica de estado complexa.
    - O Hou e colegas dependem da capacidade do LLM, têm uma amostra de verificação limitada e exigem intervenção humana a cada iteração.
    - E o RepoAudit tem custo a cada auditoria e alcance limitado a cadeias de quatro funções.

- No meu trabalho, o LLM gera e corrige a regra, usando exemplos do Juliet em vez de histórico de commits — o KNighter só aprende de commits, o que limita o que ele consegue detectar.

- E a diferença frente ao RepoAudit: aqui o LLM só atua na hora de gerar a regra; depois, quem executa é o SemGrep, sem custo de inferência.

- A minha limitação aparece na última linha, e é o que vou mostrar nos resultados: o SemGrep tem limites que me impediram de resolver quatro dos cinco CWEs: no 401 e no 476, tudo indica que a linguagem de regras não expressa a condição (é o que as tentativas mostram, não uma prova), e o motor de *taint* limita o 415 e o 457.

---

## 4. Objetivos e método

### Slide: Objetivos e hipótese (~1 min)
**No TCC:** Seção 1.3 "Objetivos e hipótese" (p. 16-17): Subseção 1.3.1 "Objetivo geral" (p. 16-17), Subseção 1.3.2 "Objetivos específicos" (p. 17), Subseção 1.3.3 "Hipótese ou critério de validação" (p. 17).
> "O objetivo geral deste trabalho é demonstrar que um *framework* de síntese automatizada de regras [...] apresenta precisão e *recall* consistentemente superiores às abordagens estáticas tradicionais [...] em, no mínimo, cinco categorias de [CWE]." (1.3.1, p. 16)
> "(1) Determinar os limites de detecção semântica [...]; (2) Avaliar o ganho quantitativo de desempenho [...]; (3) Determinar a viabilidade técnica [...] utilizando modelos de linguagem de menor escala." (1.3.2, p. 17)
> "A hipótese desta pesquisa é a de que a geração automatizada de regras [...] produzirá taxas de detecção [...] consistentemente superiores [...] quando comparada aos conjuntos de regras predefinidos." (1.3.3, p. 17)

**Fala sugerida:**
- Nosso objetivo geral:
    - [Slide]

- Com nossos objetivos específicos como:
    - [Slide]

- A hipótese sendo que o modelo automatizado detecta vulnerabilidades com taxas consistentemente superiores às abordagens tradicionais. 

### Slide: Arquitetura implementada (~1 min) — slide em tópicos
**No TCC:** Seção 3.2.2 "Arquitetura efetivamente implementada" (p. 42-45) e Seção 3.2.6 "Protocolo de avaliação" (p. 50-51).
> "o sistema implementado estrutura-se em dois papéis centrais executados por modelos de linguagem (gerador e corretor) e um componente determinístico, o *gate* de avaliação" (3.2.2, p. 42)
> "Uma regra é considerada **aprovada** quando satisfaz, no conjunto de treinamento, os três critérios do *gate* definidos na Seção 3.2.6" (3.2.2, p. 45)
> "A avaliação de cada regra sintetizada segue um protocolo de validação cruzada por dobras [...] com $k=5$ [...] cada configuração experimental foi repetida com múltiplas sementes [...] nas configurações consideradas mais relevantes, estendidas a cinco." (3.2.6, p. 50)
> "O teto de seis tentativas é um ajuste empírico, não o resultado de uma comparação dedicada entre diferentes valores de teto [...] Mesmo dentro desse novo orçamento, o mesmo comportamento de repetição persistiu em parte das execuções registradas [...]: em algumas configurações, o corretor reenviou a regra da tentativa anterior em até cinco das seis correções disponíveis." (3.2.2, p. 60, trecho adicionado nesta revisão)
> "em vez de reescrever a regra inteira a cada tentativa de correção, o corretor responde apenas com o novo valor de um único campo [...], escolhido ciclicamente a cada tentativa, enquanto o restante da regra permanece inalterado." (3.2.4 "Formatos de saída das regras", p. 46)

**Fala sugerida:**
- A arquitetura implementada é mais simplificada do que a antiga: dois papéis de LLM, o Gerador e o Corretor, e um componente determinístico no meio, o Gate.

- O Gate é o centro de tudo:
    - Ele valida a sintaxe, roda o SemGrep de verdade, e mede recall, precisão e falsos positivos.

- Nosso critério de aprovação é rigoroso de propósito:
    - Recall de pelo menos 50%, zero falsos positivos no Juliet Test Suite, e no máximo 0,1 alertas por mil linhas de código rodando sobre código real assumido como correto.

- Se a regra é reprovada, o Corretor gera uma nova versão a partir do relatório de erro do Gate — e esse ciclo se repete até seis vezes.
    - Esse teto de seis não veio de uma otimização formal.
    - Começamos com três — era o limite do desenho original — e vimos nas primeiras execuções o corretor travar, repetindo a mesma regra errada já na 3ª ou 4ª tentativa.
    - Mesmo dobrando, em boa parte das execuções, ele continuou repetindo a regra anterior em até 5 das 6 tentativas disponíveis.
    - Foi exatamente esse travamento que levou à criação do `field_correct`: em vez de pedir para o corretor reescrever a regra inteira de novo, ele corrige apenas o campo que o Gate apontou como errado.

- E toda configuração relevante foi avaliada por validação cruzada, com até cinco sementes de particionamento diferentes.
    - Semente é o número que define o sorteio de como o Juliet Test Suite é dividido nas 5 partes (folds) da validação cruzada.
    - Trocar a semente refaz esse sorteio do zero; numa mesma semente, as 5 dobras só se revezam sendo teste, sem novo sorteio.

### Slide: Arquitetura implementada: fluxo (~0,5 min) — slide só com o diagrama
**No TCC:** Seção 3.2.2 "Arquitetura efetivamente implementada" (p. 42-45).

**Fala sugerida:**
- Visualmente, o fluxo é este:
    - O Gerador recebe exemplos de código vulnerável e seguro e escreve uma regra candidata.
    - Essa regra passa pelo Gate, que é determinístico.

- Se a regra é aprovada, ela vai para o conjunto final.
- Se não, o Gate devolve o relatório de erro para o Corretor, que é outro papel de LLM, e ele gera uma nova versão, que volta para o Gate.

---

## 5. Resultados

*(Este é o bloco mais longo — é aqui que está a evidência do trabalho. Fale devagar, deixe os números "assentarem".)*

### Slide: Antes dos números: formato e combinação de modelo (~30s)
**No TCC:** Seção 3.2.3 "Formatos de saída das regras" (p. 45-47) + Seção 3.2.5 "Combinações de modelos avaliadas" (p. 49-50).
> "cinco formatos distintos de saída foram implementados e avaliados para a regra candidata, cada um restringindo de forma diferente a liberdade do modelo gerador." (3.2.3, p. 45)
> "a combinação D [...] demonstrou-se necessária para a obtenção dos melhores resultados [...]; a combinação C, baseada em um modelo de 4 bilhões de parâmetros, não foi capaz de reproduzir os ganhos obtidos pelo mecanismo `field_correct`." (3.2.5, p. 49)

**Fala sugerida:**
- Formato de saída é o quanto de liberdade eu dou para o modelo escrever a regra.
    - Indo de YAML livre até formsearch, que é todo travado por uma gramática formal.

- Combo é a combinação de modelo: qual LLM eu usei como gerador e corretor. 

### Slide: Nossas combinações de modelo (~40s)
**No TCC:** Seção 3.2.5 "Combinações de modelos avaliadas" (p. 49-50) + Tabela 4 "*Combinações de modelos de linguagem avaliadas*" (p. 50).
> "Todas as combinações utilizam o mesmo modelo de 3 bilhões de parâmetros (Qwen2.5-Coder-3B) na etapa de detecção inicial de vulnerabilidades, variando o modelo responsável pela geração e correção das regras." (3.2.5, p. 49)
> "A: Qwen2.5-Coder-3B em todos os papéis. B: Qwen2.5-Coder-7B. C: Qwen3-4B-Instruct-2507. D: Qwen3-Coder-30B-A3B (*Mixture-of-Experts*, aproximadamente 3 bilhões de parâmetros ativos por *token*). E: Qwen3-Coder-30B-A3B, sem troca de modelos entre papéis. F: Phi-4-mini." (Tabela 4, p. 50)
> "a combinação D [...] demonstrou-se necessária para a obtenção dos melhores resultados [...]; a combinação C [...] não foi capaz de reproduzir os ganhos obtidos pelo mecanismo `field_correct`, evidenciando uma relação direta entre a capacidade do modelo gerador e a eficácia de mecanismos de correção mais refinados." (3.2.5, p. 49)

**Fala sugerida:**
- Essa é a tabela completa das combinações.

- Todas usam o mesmo modelo pequeno, de 3 bilhões, para a detecção inicial; o que varia entre elas é só o modelo que gera e corrige a regra.

- Manter o modelo pequeno para a detecção inicial mantém o custo baixo para a análise total de projeto e apenas determina uma área de possíveis bugs.

- Diminuindo o trabalho para modelos mais pesados, atuando nos poucos achados encontrados.

- Vai de um modelo de 3 bilhões sozinho, no Combo A, até o Combo D.

- O Combo D tem 30 bilhões de parâmetros no total, mas é do tipo *Mixture-of-Experts*: a cada token, só uma fração pequena desses parâmetros entra em ação — cerca de 3 bilhões.

- Isso dá a capacidade de um modelo grande com o custo de processamento de um pequeno. O que ainda pesa é a memória então rodamos esse combo com *offload* parcial pra GPU.

- O Combo E é o mesmo modelo do D, mas sem trocar de modelo entre os papéis de gerador e corretor.

- O Combo F troca a família: é o Phi-4-mini, de 3,8 bilhões de parâmetros, em todos os papéis — serve para testar se os resultados dependem só da família Qwen.

- O Combo D foi necessário para os melhores resultados — o Combo C, de 4 bilhões, não conseguiu aproveitar o mecanismo de correção mais refinado, o field_correct.

### Slide: Modo de exemplos: findings (padrão) (~30s)
**No TCC:** Seção 3.2.2 "Arquitetura efetivamente implementada" (p. 42-45) + Seção 3.2.4 "O analisador de grafos de eventos" (p. 47-49).
> "o parâmetro de modo de exemplos (`example_mode`), que determina o que é mostrado ao gerador -- os achados do detector (`findings`, padrão), pares de código vulnerável/seguro do *dataset* (`pairs`), achados da análise de grafos de eventos (`graph`) ou nenhum exemplo (`none`)." (3.2.2, p. 45)
> "testar se seus achados [...] constituiriam exemplos de treinamento de maior qualidade para o gerador do que os achados, predominantemente textuais, do detector inicial de 3 bilhões de parâmetros." (3.2.4, p. 47)

**Fala sugerida:**
- O modo de exemplos define o que eu mostro para o gerador antes de pedir a regra, tem quatro valores: findings, pairs, graph e none.

- findings é o padrão: o gerador recebe o relatório textual de um detector inicial, um modelo menor, de 3 bilhões de parâmetros, descrevendo em linguagem natural onde ele acha que está o defeito.

- Foi o modo usado nas primeiras rodadas, antes de eu testar qualquer alternativa.

- O problema é que essa descrição é só texto, não aponta as linhas exatas do código envolvidas.

### Slide: Modo de exemplos: pairs (~30s)
**No TCC:** Seção 3.3.4 "Revisão da configuração de referência e rodada final (CWE-416)" (p. 54).
> "um levantamento das mais de cem execuções de validação cruzada feitas até então mostrou que uma única configuração de geração por LLM havia sido aprovada pelo *gate* com o critério de código real: a combinação D, formato `template`, com `example_mode=pairs`, no CWE-416" (3.3.4, p. 54)

**Fala sugerida:**
- Em pairs, o gerador recebe, lado a lado, o próprio par de código do Juliet: a versão vulnerável e a versão corrigida do mesmo trecho.

- É o parâmetro da única configuração que conseguimos aprovar pelo Gate em validação cruzada com o critério de código real. (Uma regra anterior chegou a ser aprovada numa divisão única, antes de o critério de código real existir.)

- A vantagem sobre o findings é mostrar para o modelo não só onde está o defeito, mas o que diferencia o código com bug do código seguro.

### Slide: Modo de exemplos: graph (~45s)
**No TCC:** Seção 3.2.4 "O analisador de grafos de eventos" (p. 47-49) + Seção 3.4.5 "O que não foi alcançado", item (v) (p. 60-61) + Tabela 9 "*Efeito de* `example_mode=graph`" (p. 61).
> "o modo de exemplos `graph` [...] é alimentado por um componente [...] que não utiliza nenhum modelo de linguagem: um analisador de grafos de eventos de memória." (3.2.4, p. 47)
> "Substituir os achados do detector pelos achados do analisador de grafos como exemplo (`example_mode=graph`) tornou a regra do CWE-416 mais abrangente, não mais silenciosa" (3.4.5, item v, p. 60)
> "a descrição de um achado do grafo [...] informa ao modelo onde está o defeito, mas não o que a regra deve excluir." (3.4.5, item v, p. 60)

**Fala sugerida:**
- graph vem de um componente à parte que construímos, sem nenhum LLM: o analisador de grafos de eventos de memória, que aponta as duas linhas exatas do defeito — a liberação e o uso.

- Troquei os achados do detector pelos achados do grafo como exemplo, no CWE-416, use after free, e o recall subiu de 71,6% para 91,6%.

- Só que o preço foi alto: a precisão caiu de 89,4% para 69,8%, e os falsos positivos no Juliet foram de 9 para quase 30.

- A causa: o achado do grafo diz onde está o problema, mas não ensina o modelo a excluir a própria linha de liberação do padrão de uso perigoso.

- Identificando o limite da linguagem YAML para criar uma regra complexa o suficiente de identificar devidamente.

### Slide: Mecanismos do corretor: guard e project_apis (~30s)
**No TCC:** Seção 3.2.2 "Arquitetura efetivamente implementada" (p. 42-45).
> "o *guard*, que impede que uma correção substitua a melhor regra já encontrada caso a nova versão apresente pontuação inferior; o `project_apis`, que insere no *prompt* os nomes das funções de memória próprias do projeto-alvo." (3.2.2, p. 45)

**Fala sugerida:**
- Dois mecanismos do corretor, fora do modo de exemplos: guard nunca deixa ele trocar a melhor regra já encontrada por uma pior.

- project_apis insere no prompt os nomes de função de memória do próprio projeto que está sendo analisado.

- Juntos, eles elevaram o recall do CWE-416 — mas à custa de um salto de ruído.

### Slide: Síntese dos resultados por CWE: leitura (~1 min) — tópicos
**No TCC:** legenda da Tabela 7 (p. 54) + critério de aprovação na Seção 3.2.2 (p. 42-45).

**Fala sugerida:**
- Olhando o resultado geral: só o CWE-416, uso após liberação, teve dobras efetivamente aprovadas pelo Gate.
    - Em duas das cinco sementes, e de forma instável.

- O CWE-415, double free, chegou perto, com recall relevante, mas nunca foi aprovado.

- Um detalhe importante sobre o recall que aparece na tabela: ele é a média das cinco dobras de cada semente, não o recall da dobra que de fato passou no Gate. A dobra aprovada do CWE-416 teve recall de 57% — bem mais baixo, mas com ruído baixo o suficiente pra aprovar.

- E lembrando que aprovar exige também no máximo 0,1 alertas por KLOC no git/git — esse critério só filtra ruído, não mede recall.

- E o que o Gate aprovou: as quatro regras aprovadas têm texto diferente, mas pegam exatamente os mesmos 72 de 138 casos que uma regra de desreferência que eu escrevo à mão em poucas linhas. O sistema chegou sozinho a essa regra; não chegou a uma regra melhor que ela.

### Slide: Síntese dos resultados por CWE (~0,5 min) — tabela
**No TCC:** Seção 3.4 "Resultados e análises", abertura (p. 66) + Tabela 7 "*Síntese dos melhores resultados por CWE*" (p. 54).
> "A Tabela [7] sintetiza o melhor resultado obtido para cada categoria de vulnerabilidade avaliada ao longo do trabalho." (3.4, p. 54)

**Fala sugerida:**
- Melhor resultado obtido em cada uma das cinco categorias.

- O CWE-416 está no topo, com recall médio de 89 a 100% e aprovação em duas de cinco sementes.
    - O asterisco: essa configuração empata com a mesma sem o `guard`, que aprovou o mesmo número de dobras, duas.

- O CWE-415 tem recall relevante, de 43 a 76%, mas zero de cinco sementes aprovadas.

- O CWE-401 aparece com cerca de 25% de recall (combinação D, duas sementes, nenhuma aprovada). Houve uma sondagem isolada com um modelo remoto que chegou a 79%, mas ela reprovou no critério de zero falsos positivos do Juliet, com 420, e não conta como resultado local.

- O CWE-476 e o CWE-457 ficaram com recall baixo, de cerca de 23 a 25% e de até 5%, respectivamente.

### Slide: CWE-416: evolução até a melhor configuração (~1,5 min)
**No TCC:** Seção 3.4.3 "CWE-416: da aprovação isolada à extensão para cinco sementes" (p. 56-58) + Tabela 8 "*Evolução da configuração de referência do CWE-416*" (p. 56) + Figura 10 (p. 57) + item (iii) da Seção 3.4.5 "O que não foi alcançado" (p. 60), que relata a combinação `pairs+guard+project_apis`.
> "A combinação do parâmetro `pairs` com os mecanismos `guard` e `project_apis` alterou o *recall* sem direção definida [...] porém às custas de um aumento severo de ruído (619 a 799 falsos positivos [...])." (3.4.3, p. 57)
> "Isolando apenas o mecanismo `guard` (sem o `project_apis`) [...] obteve-se o maior número de sementes com aprovação [...]" (3.4.3)
> "o total de dobras aprovadas foi o mesmo nas duas configurações (duas), de modo que ele não deve ser lido como um efeito estabelecido" (3.4.3)
> "Somar `guard` e `project_apis` a `example_mode=pairs` multiplicou os falsos positivos no Juliet por 6 a 7 e o ruído no código real por cerca de 10 [...], e uma rodada dedicada isolou o `project_apis` como causa." (3.4.5, item iii, p. 60)

**Fala sugerida:**
- Começamos com a configuração `pairs`, que já superava a regra tradicional, mas ainda tinha de 84 a 320 falsos positivos.

- Somando dois mecanismos que pareciam bons isoladamente — `guard` e `project_apis`, que injeta no prompt os nomes de função do próprio projeto.
    - O resultado foi o oposto do esperado: os falsos positivos dispararam para a faixa de 619 a 799.

- Isolamos as variáveis numa rodada extra e descobrimos que o `project_apis` que aumentava, quanto mais informação pode ajudar ou confundir, e esse foi o caso. 
    - Removendo ele e mantendo só o `guard`: recall médio de 89,2% a 100%, falsos positivos entre 12 e 216, e duas das cinco sementes com alguma dobra aprovada.
    - Mas o `guard` sozinho não mostrou efeito: no total foram duas dobras aprovadas, o mesmo número da configuração `pairs` sem ele, e com a mesma regra.
    - Mas essas duas coisas não são o mesmo resultado: a dobra que de fato passou no Gate teve recall de 57%, bem abaixo do topo da faixa — foi justamente a dobra de recall mais baixo que teve ruído baixo o suficiente pra aprovar. As dobras com recall mais alto foram as que geraram ruído demais e reprovaram.

### Slide: CWE-415: a lição metodológica das repetições (~1,5 min)
**No TCC:** Seção 3.4.4 "CWE-415 e a necessidade metodológica de múltiplas repetições" (p. 58-59) + Figura 11 "*Recall por semente: CWE-415 frente ao piso do gate e à regra tradicional*" (p. 58).
> "suas duas sementes originais apresentaram *recall* de 63,8% e 64,8% [...] que, isoladamente, sugeririam um resultado estável em torno de 64%. A extensão para cinco sementes revelou uma realidade distinta: 63,8%, 64,8%, 47,3%, 43,3% e 76,3%, uma amplitude de 33 pontos percentuais." (3.4.4, p. 58)
> "um resultado obtido com poucas repetições pode enganar [...] A causa dessa variação, porém, não é a semente em si [...] o que varia muito é a dobra individual, que testa poucas variantes de fluxo cada uma, e o próprio caminho da geração." (3.4.4)
> "O que se reproduz, portanto, é 'a semente tem alguma dobra aprovada', e não 'esta dobra é aprovada'." (3.4.4)

**No slide:** tabela com as 5 sementes e seus recalls; 5 bullets (variação instável; 63,8% e 64,8% nas duas primeiras sementes; lição metodológica; a causa é a dobra e a geração, não a semente; nunca aprovada pelo gate).

**Fala sugerida:**
- Na configuração de referência do CWE-415, as duas primeiras sementes que testei deram recall de 63,8% e 64,8% — valores bem próximos, que sugeririam um resultado estável.
    - Quando estendi para cinco sementes, apareceram também 47,3%, 43,3% e 76,3%. 
    - Sendo muito instável.

- A lição é metodológica: com poucas repetições, um resultado engana. Em casos específicos, a variação entre repetições é do tamanho do efeito de um mecanismo isolado — por isso estendi as configurações relevantes para cinco sementes.
    - Mas a culpa não é da semente em si. Olhando as 478 dobras, a semente explica menos do que o acaso; o que varia muito é cada dobra, que testa poucas variantes, e o caminho que a geração toma.
    - Reexecutei as sementes aprovadas com os mesmos parâmetros: continuaram com alguma dobra aprovada, mas não as mesmas dobras. O que se reproduz é "a semente tem alguma aprovação", não "esta dobra passa".

- Quase foi passado despercebido sua instabilidade.
    - A regra nunca foi aprovada pelo Gate — porque recall alto e baixo ruído em código real nunca aconteceram juntos, na mesma semente.

### Slide: CWE-416: a regra sintetizada supera a tradicional (~2 min — slide mais importante)
**No TCC:** Seção 3.4.6 "Comparação com um analisador estático tradicional" (p. 64-66) + Tabela 11 "*Comparação entre as regras sintetizadas e um analisador tradicional*" (p. 65) + Figura 12 (p. 65). O slide mostra só o CWE-416; a Tabela 11 do TCC traz também o CWE-415.
> "O registro público [...] do SemGrep [...] disponibiliza o pacote `r/c` [...] duas regras mostraram-se diretamente relevantes [...]: `c.lang.security.function-use-after-free`, para o CWE-416, e `c.lang.security.double-free` [...] para o CWE-415." (3.4.6)
> "A comparação que corresponde ao que o *framework* efetivamente entrega é a da regra aprovada: avaliada sobre o mesmo conjunto que a regra tradicional, ela detecta 52,2% dos casos do CWE-416 (72 de 138) sem nenhum falso positivo, com F1 de 0,69 contra 0,276." (3.4.6)

**No slide:** tabela com três linhas (tradicional; média por semente; regra aprovada) e 5 bullets (a aprovada supera em recall e precisão; médias incluem reprovadas; origem da regra tradicional; CWE-415; só Juliet).

**Fala sugerida:**
- Dos cinco CWEs, só o CWE-416 teve regra aprovada pelo Gate — é com ele que faço a comparação.

- O registro público e gratuito do SemGrep tem uma regra para esse CWE, a `function-use-after-free`. Ela tem recall de 17,4%: deixa passar cerca de cinco em cada seis casos.

- A linha que importa é a última: a regra que o Gate aprovou, rodada no mesmo conjunto da tradicional, pega 52,2% dos casos, sem nenhum falso positivo. Supera a tradicional em recall e em precisão, e o F1 vai de 0,28 para 0,69.

- A linha do meio é a média das cinco dobras de cada semente, de 89 a 100% de recall. Ela é maior porque inclui regras que o Gate reprovou por ruído; não é o que o sistema entrega.

- Para ser transparente sobre os limites:
    - O CWE-415 não tem regra aprovada; as médias dele superam a tradicional em recall, mas não em precisão em todas as sementes.
    - E essa vantagem é medida no Juliet. Em 16 commits reais de correção do git/git, as regras sintetizadas não apontaram as correções melhor do que o acaso.
*(Pausa curta aqui. É o número que a banca vai lembrar: 52% sem falso positivo, contra 17%.)*

### Slide: Dois tipos de limite do SemGrep (~1 min)
**No TCC:** Seção 2.2.1.7 "Modo *taint* e limites do SemGrep", parágrafos finais (p. 32-33); os casos concretos estão na Seção 3.4.1 (CWE-457), na Seção 3.4.5 (CWE-401 e CWE-476) e na Seção 3.4.8 (CWE-415).
> "O **limite da linguagem de padrões** é de expressividade e responde à pergunta: é possível *escrever* a condição que define a vulnerabilidade?" (Seção 2.2.1.7, p. 25)
> "O **limite do motor de *taint*** é de capacidade de análise e responde a outra pergunta: dada uma regra que descreve a condição, o motor consegue *calculá-la*?" (Seção 2.2.1.7, p. 25)

**No slide:** tabela de duas colunas (limite da linguagem × limite do motor) com pergunta, natureza, casos neste trabalho e saída.

**Fala sugerida:**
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

### Slide: Não funcionou — limites do SemGrep, não da busca (~1,5 min)
**No TCC:** Seção 3.4.1 "CWE-457: um alvo estruturalmente inadequado" (p. 55, para o ponto do CWE-457) + Seção 3.4.5 "O que não foi alcançado", item (vi) (p. 61-62, para o diagnóstico CWE-401/415/476) + Seção 3.4.8 "O CWE-415 sob a opção *by-side-effect: only*" (p. 69-72, para o CWE-415) + Tabela 9 (p. 61) e Tabela 10 (p. 62), que sustentam os experimentos finais citados no item (vi).
> "o *recall* de referência de aproximadamente 31% obtido manualmente [...] já está abaixo do limiar mínimo de 50% exigido pelo *gate*." (3.4.1, p. 55)
> "**CWE-401** [...] é um argumento de vivacidade (*liveness*) sobre todos os caminhos até todas as saídas da função, não uma relação entre dois pontos fixos de código [...] que uma regra de *taint* possa nomear." (3.4.5, item vi, p. 62)
> "**CWE-415** [...] a condição é expressável: a fonte e o sumidouro são o mesmo padrão sintático (`free($P)`), e a opção `by-side-effect: only` faz a fonte não contaminar a própria ocorrência [...]." (3.4.5, item vi, p. 62)
> "O ruído também não é o obstáculo: depende da forma da regra, que pode ficar abaixo do limite do *gate*." (3.4.8, p. 71)
> "**CWE-476** [...] a ausência de um teste não nulo em qualquer caminho [...] é uma condição sobre caminhos de fluxo de controle, não uma forma sintática única que possa ser nomeada e excluída de uma vez." (3.4.5, item vi, p. 63)
> "O fato de essas causas se manterem idênticas através de métodos tão distintos quanto um modelo de 30 bilhões de parâmetros [...] um gerador determinístico por síntese de padrões e um programa que compila a lógica do grafo diretamente em uma regra fixa [...] é o principal indício deste trabalho de que o limite não está na busca, mas no destino dela [...] é um argumento apoiado em tentativas que falharam, e não uma prova" (3.4.5, item vi)

**No slide:** 4 bullets (um por CWE sem solução: 457, 401, 415, 476); a confirmação pelos três métodos fica só na fala.

**Fala sugerida:**
- As outras categorias não funcionaram, e investigando a fundo o porquê:
    - A causa está no SemGrep, não no modelo nem na busca; e são dois tipos de limite, como acabei de mostrar.

- No CWE-457, o motor do SemGrep sequer inicia o rastreamento de contaminação a partir de uma declaração sem valor atribuído.
    - E uma regra de busca que escrevi à mão chega a cerca de 31% de recall, abaixo do piso que exigimos.

- No CWE-401, o vazamento de memória: uma regra de taint só sabe perguntar "esse valor, de um ponto fixo A, chega a um outro ponto fixo B?" — uma relação entre dois lugares nomeados no código.
    - Vazamento não é isso. É a ausência de um `free` em pelo menos um dos caminhos possíveis entre a alocação e toda saída da função, não dá pra apontar dois pontos fixos, tenho que olhar todo caminho até toda saída.
    - Ao que tudo indica, essa vivacidade é mais do que uma regra de taint consegue expressar.

- No CWE-415, o limite é do motor, não da linguagem, e isso eu só confirmei depois, com uma medição adicional.
    - A liberação dupla *pode* ser escrita: o SemGrep tem a opção `by-side-effect: only`, que faz a fonte não contaminar a própria ocorrência. Com ela, uma regra de poucas linhas distingue a primeira liberação da segunda.
    - Medi essa regra: no Juliet, 95% de precisão, mas recall de 41,9%, porque ela só enxerga o que acontece dentro de uma função. No código real do git, essa versão deu 0,67 alerta por KLOC, mas restringindo a regra a identificadores simples e tratando reatribuições cai para 0,015, bem abaixo do limite. O ruído era da regra, não do motor.
    - O que sobra é o recall: a edição Community não vê além de uma função, e por isso a regra fica em 41,9%, abaixo do piso de 50%.

- E no CWE-476, cai no mesmo caminho.
    - A ausência de um teste de nulo em qualquer caminho é uma condição sobre caminhos de execução, não uma forma sintática única que dê para excluir de uma vez.

- O que sustenta essa conclusão é que três métodos completamente diferentes falharam pela mesma causa.
    - A primeira é o modelo de 30 bilhões, orientado pelos achados do grafo — usa LLM e passa pelo ciclo gerador-corretor normal, com busca.
    - A segunda é o gerador determinístico, o `method_synthesis` — sem LLM nenhum. Ele testa combinações de padrões de código tiradas dos próprios achados do grafo, e vai guardando só o que cobre mais casos sem dar falso positivo. É busca por tentativa e erro, não rede neural.
    - A terceira é uma regra compilada direto da lógica do grafo — sem LLM e sem busca nenhuma, só traduzo mecanicamente o que o analisador de grafos já sabe pra sintaxe do SemGrep.

- Por que isso descarta o modelo e o método?
    - Se o problema fosse do modelo, as abordagens 2 e 3, que não usam LLM, deveriam escapar.
    - Se o problema fosse do método de busca, a abordagem 3, que não faz busca nenhuma, deveria escapar.

- Nenhuma escapou. As três erram pela mesma causa, específica de cada CWE. 

- A única coisa que elas têm em comum é que todas precisam terminar numa regra SemGrep — e é aí, na linguagem de padrões em si, que tudo indica que mora o limite, não na busca que leva até ela.
    - É um argumento, não uma prova: o próprio CWE-415 eu tinha atribuído à linguagem, e depois achei uma opção do SemGrep que escrevia a condição.

---

## 6. Conclusão

### Slide: Conclusão (~1,5 min)
**No TCC:** Seção 4.1 "Retomada do problema e dos objetivos" (p. 73-74) + Seção 4.2 "Contribuições para a Computação" (p. 74-76) + Seção 4.4 "Limitações e trabalhos futuros" (p. 78).
> "A resposta obtida é condicional, não categórica: sim, para o CWE-416, único em que alguma dobra foi aprovada pelo *gate* [...]; apenas em parte, para o CWE-415, [...] cuja melhor configuração nunca satisfez simultaneamente os critérios de aprovação do *gate* [...]; não demonstrada, para as demais três." (4.1, p. 73)
> "Dos três Objetivos Específicos [...] nenhum foi plenamente alcançado." (4.1)
> "Contribui-se ainda com um diagnóstico que distingue [...] um limite de **busca** de um limite de **linguagem-alvo**." (4.2, p. 75)
> "O valor demonstrado é, portanto, o de chegar automaticamente, a partir de exemplos e sem intervenção humana, a uma regra que um especialista escreve em poucas linhas, e não o de produzir uma regra além do alcance de um especialista" (4.1)
> "As configurações tratadas como as melhores de cada CWE foram escolhidas depois de examinar os resultados [...] sem um conjunto de validação separado" (4.4, Ameaças à validade)
> "propõe-se: (i) validar as configurações já aprovadas sobre múltiplos repositórios de negativos do mundo real [...]; [...] (vi) [...] investigar um motor de análise estática com sensibilidade a caminho [...] (como o CodeQL ou o Joern)." (4.4, p. 78)
> "(vii) Aprofundar o diagnóstico iniciado na Seção [3.4.7]: classificar por causa, com rotulagem manual amostral, os alertas do *git/git* [...]; medir como o custo em *tokens* cresce com o tamanho do projeto [...]" (4.4, p. 78)

**No slide:** 6 bullets — hipótese parcialmente confirmada; não refutada no CWE-416 (regra aprovada = regra de desreferência escrita à mão); os três objetivos parcialmente alcançados; ameaças; contribuição central (busca × linguagem-alvo); próximos passos.

**Fala sugerida:**
- Voltando à hipótese: 
    - Ela não se confirma na forma ampla, para as cinco categorias. 
    - Mas no CWE-416 — o único que o Gate aprovou — a hipótese não é refutada: a regra aprovada supera a tradicional em recall e precisão, no Juliet.
    - E é preciso dizer o que foi aprovado: uma regra equivalente à que um especialista escreve à mão em poucas linhas. O valor está em o sistema chegar a ela sozinho, a partir de exemplos.

- Os três objetivos específicos foram alcançados em parte.
    - O primeiro pedia os corner-cases que a síntese supera; o que encontrei foram limites da própria ferramenta, que nenhuma das regras testadas superou.
    - O segundo, porque só existia regra tradicional para comparar em dois dos cinco CWEs, o 416 e o 415.
    - O terceiro: o modelo de 4 bilhões roda o framework inteiro, mas toda regra aprovada veio do de 30 bilhões.

- A contribuição deste trabalho é a distinção entre um limite de busca e um limite da linguagem-alvo. 
    - Isso é algo que qualquer pessoa tentando sintetizar regras para o SemGrep — ou para qualquer outra ferramenta baseada em padrões — pode usar antes de gastar tempo testando variações de prompt ou de modelo.

- As principais ameaças: escolhi a configuração depois de ver os resultados, e as sementes rodadas depois da escolha confirmam só em parte; e tudo foi medido no Juliet e em um único repositório de negativos.

- Como próximos passos, os três mais concretos são: 
    - Em todo o trabalho, código real já entrou na avaliação — o git/git foi o gate de negativos em toda rodada, é ele que decide se uma regra passa ou não no critério de ruído. Só que é um projeto só. Então o próximo passo não é "testar em código real pela primeira vez", é confirmar que essa taxa baixa de falso positivo se mantém em outros repositórios, e não é uma peculiaridade do git/git.
    - Aprofundar o diagnóstico, não só a escrita da regra: classificar por causa os alertas do git/git e medir o custo em tokens. O que já foi medido — qual critério do Gate falha em cada CWE, de onde vem a variação e a cobertura por variante — está na seção 3.4.7 do TCC.
    - E explorar motores com sensibilidade a caminho, como CodeQL ou Joern, para os CWEs em que, ao que tudo indica, a linguagem do SemGrep não consegue expressar a condição.

- Obrigado.

### Slide: Obrigado! (~10s)
**No TCC:** não se aplica (slide de encerramento).
*(Sem fala adicional — pausa, sorriso, espera a primeira pergunta da banca.)*

---

## Apêndice — só usar se a banca perguntar (sem tempo fixo)

Estas quatro entradas não são slides da apresentação principal (os slides de apêndice foram removidos do .tex): servem só como consulta rápida para a arguição; não precisa decorar um discurso, só saber onde cada número está.

### Trabalhos correlatos
*(O resumo agora está no corpo da apresentação, seção 3; esta é a versão de consulta, com as citações do TCC.)*
**No TCC:** Seção 2.3 "Trabalhos correlatos" (p. 33-42): 2.3.1 KNighter (p. 34-36), 2.3.2 Hou et al. (p. 36-38), 2.3.3 RepoAudit (p. 38-40), 2.3.4 "Síntese comparativa" + Tabela 2 (p. 41).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (2.3.1, p. 35)
> "[...] criaram 41 regras válidas comparadas com as 37 geradas por [...]" (2.3.2, p. 38)
> "O agente [RepoAudit] [...] totalizando 40 verdadeiros positivos e 11 falsos positivos, uma precisão de 78,43%." (2.3.3, p. 39)

**Fala sugerida:**
"Se a banca perguntar como isso se compara com a literatura: o KNighter foi pioneiro, gerando checkers para o Clang a partir de commits, mas 32% dos relatórios de bug dos checkers plausíveis eram falsos positivos. O Hou et al. também sintetiza regras SemGrep e superou o KNighter em número de regras válidas. O RepoAudit é o mais sofisticado — um agente com memória — mas ele reconsulta o LLM a cada auditoria, o que tem custo recorrente. A diferença central do meu trabalho é que o LLM só atua na geração da regra; a execução final no SemGrep não tem custo de inferência nenhum."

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
