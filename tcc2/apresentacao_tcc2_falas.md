# Roteiro de falas: defesa do TCC2 (limite de 30 minutos)

Tempos entre parênteses são estimativas por slide. Lidas a 130 palavras por minuto, as falas somam cerca de 29 minutos; a 110 palavras por minuto, cerca de 34, sem contar as transições entre os 45 slides principais nem a leitura dos trechos marcados [ler slide], que soma cerca de 2 minutos. A folga é pequena: cronometre um ensaio completo e, se passar de 28 minutos, reduza a uma frase as falas dos slides de figura que repetem a tabela anterior (KNighter: visão geral; CWE-416: falsos positivos por configuração; Regra tradicional e regras sintetizadas). Os seis slides depois do "Obrigado" são de reserva, só para a arguição.

Regra geral: cada termo técnico é explicado na primeira vez em que aparece, no slide e na fala.

## Capa (~15s)
**No TCC:** folha de rosto (título, autor, orientador).
**No slide:** título completo, nome, instituição, orientador (Prof. Afonso Cesar Lelis Brandão), "São Paulo, 2026".

**Fala sugerida:**
"Boa tarde. Meu nome é Caio Xavier da Silva, e esta é a defesa do meu Trabalho de Conclusão de Curso: análise estática generativa com LLMs, otimizando a detecção de vulnerabilidades no SemGrep via uma abordagem multi-agente."

## Roteiro da apresentação (~15s)
**No TCC:** corresponde ao Sumário.
**No slide:** `\tableofcontents`.

**Fala sugerida:**
"Começo pela introdução e pelos objetivos, passo pelos trabalhos relacionados, pelas ferramentas, pelo método e pelas configurações, e chego aos resultados, antes de custo, ameaças e conclusão."

---

## 1. Introdução

### Slide: O problema (~50s)
**No TCC:** Capítulo 1, abertura (p. 11-12), e Seção 2.2.2.1 (p. 26).
> "Em 2014, a ausência de uma única verificação de tamanho em uma rotina de manipulação de memória da biblioteca OpenSSL[...] deu origem à vulnerabilidade conhecida como *Heartbleed* (CVE-2014-0160)." (Cap. 1, p. 11)
> "A falha permitia que qualquer pessoa lesse trechos da memória dos servidores afetados, expondo senhas, dados pessoais e chaves criptográficas." (Cap. 1, p. 11)
> "Estima-se que, no momento da divulgação, entre 24% e 55% dos servidores HTTPS do milhão de *sites* mais acessados do mundo estavam vulneráveis." (Cap. 1, p. 11)
> "Entre as organizações expostas estavam o Yahoo e a agência de receita do Canadá (CRA), que teve extraídos os números de seguro social de cerca de 900 contribuintes." (Cap. 1, p. 11)
> "A Microsoft relata que cerca de 70% das vulnerabilidades de seus produtos às quais atribui um CVE a cada ano são problemas de segurança de memória." (Cap. 1, p. 11)
> "A equipe do navegador Chromium, do Google, chegou a uma proporção semelhante ao analisar 912 falhas de severidade alta ou crítica registradas desde 2015: cerca de 70% eram problemas de segurança de memória [...]" (Cap. 1, p. 11)
> "O catálogo de Vulnerabilidades e Exposições Comuns, do inglês *Common Vulnerabilities and Exposures* (CVE), atribui um identificador público e único, formado pelo ano e por um número sequencial, a cada vulnerabilidade divulgada em uma versão específica de um *software* [...]" (Seção 2.2.2.1, p. 26)

**Fala sugerida:**
- Em 2014, a falta de uma única checagem de tamanho no OpenSSL, a biblioteca escrita em C que protege a comunicação de grande parte dos sites da internet, deu origem ao Heartbleed.
- Qualquer pessoa conseguia ler a memória do servidor;
  - Senhas, dados pessoais, chaves.
- Entre 24% e 55% dos servidores HTTPS mais acessados ficaram vulneráveis;
  - Entre eles o Yahoo e a agência de receita do Canadá.
- A agência confirmou publicamente o roubo dos números de seguro social de cerca de 900 contribuintes através dessa falha.
- Cerca de 70% das vulnerabilidades com CVE, o **identificador do catálogo de Vulnerabilidades e Exposições Comuns**, da Microsoft e das falhas graves do Chromium são erros de segurança de memória.

### Slide: Limitações da análise estática tradicional (~40s)
**No TCC:** Capítulo 1, Tabela 1 (p. 12).
> "A dependência de verificações pré-definidas ou modelagens formais restringe as ferramentas a um subconjunto limitado de padrões de *bugs*. Isso prejudica a escalabilidade e a capacidade de detectar vulnerabilidades imprevistas ou casos extremos (*corner-cases*)" (Tabela 1, p. 12)
> "A configuração de verificações personalizadas exige um alto nível de especialização técnica." (Tabela 1, p. 12)
> "A necessidade de construir e manter *parsers* específicos para cada nova linguagem exige alta especialização técnica [...]" (Tabela 1, p. 12)
> "é inviável que verificações manuais estáticas prevejam todas as variações estruturais. Essa generalização falha resulta em uma abundância de alarmes imprecisos no mundo real" (Tabela 1, p. 12)
> "Pesquisas revelam que menos de 5% das lógicas de detecção utilizadas na indústria são criadas por usuários comuns." (Tabela 1, p. 12)
> "A maioria dos analisadores é desenvolvida com lógica rigidamente codificada (*hard-coded*) para uma linguagem de programação específica." (Tabela 1, p. 12)

**Fala sugerida:**
- A literatura aponta quatro limitações da análise estática tradicional.
  - Padrões previstos, e escapam os corner-cases, que são casos extremos; 
  - Exige especialistas para escrever as verificações; 
  - Cada nova linguagem pede um novo analisador; e as regras manuais não preveem todas as variações do código;
  - Alarmes imprecisos.


### Slide: Duas saídas, dois custos (~1 min)
**No TCC:** Capítulo 1 (p. 12-13), Tabela 1 (p. 12), Seção 1.1 (p. 13-15) e Seção 1.4 (p. 17).
> "Em termos simples, essas ferramentas funcionam como um revisor automático que lê o código em busca de padrões perigosos, sem precisar executá-lo." (Cap. 1, p. 12)
> "Pesquisas revelam que menos de 5% das lógicas de detecção utilizadas na indústria são criadas por usuários comuns." (Tabela 1, p. 12)
> "Estudos empíricos confirmam que essa abordagem pode consumir dezenas de milhões de *tokens* e exigir dias de processamento contínuo, criando uma limitação crítica para a escalabilidade das ferramentas. Essa sobrecarga de contexto exacerba o risco de alucinações da inteligência artificial [...]" (Seção 1.1, p. 14)
> "Gerar as regras uma única vez e reutilizá-las no SemGrep, cuja execução não depende de LLMs, ataca os dois problemas." (Seção 1.4, p. 17)
> "O SemGrep é uma ferramenta de código aberto na qual o usuário descreve, em arquivos no formato YAML, regras cujos padrões imitam a própria sintaxe da linguagem analisada [...]" (Seção 1.1, p. 15)
> "Apesar de sua eficácia, a implementação tradicional dessas ferramentas frequentemente depende de heurísticas pré-definidas, modelagens formais ou conjuntos de regras criadas manualmente para identificar padrões de falhas." (Cap. 1, p. 12-13)
> "Recentemente, Modelos de Linguagem de Larga Escala (LLMs) passaram a ser incorporados ao domínio da análise estática." (Seção 1.1, p. 14)
> "Essa sobrecarga de contexto exacerba o risco de alucinações da inteligência artificial, induzindo o modelo a gerar inferências estruturalmente plausíveis, porém tecnicamente incorretas." (Seção 1.1, p. 14)
> "Na segunda, o LLM gera as regras ou os verificadores que a ferramenta tradicional executa, unindo a capacidade de generalização do modelo à escalabilidade da análise estática" (Seção 1.1, p. 14)

**Fala sugerida:**
- A ideia da análise estática é examinar o código sem executá-lo, procurando padrões de defeitos por alguns meios.
- A forma tradicional depende de regras escritas à mão por especialistas.
  - Menos de 5% das lógicas de detecção são criadas por usuários comuns.
- A alternativa seria entregar o código inteiro a um LLM, um modelo de linguagem de larga escala;
- São dezenas de milhões de tokens, dias de processamento e risco de alucinação, de apontar defeitos que não existem.
- A proposta fica no meio;
  - o LLM escreve a regra uma vez, e uma ferramenta tradicional a executa.
- A ferramenta escolhida é o SemGrep, um analisador estático de código aberto que executa regras em YAML.

### Slide: Três caminhos para projetos de larga escala (~40s)
**No TCC:** Seção 1.1, Figura 1 (p. 13-16), adaptada de Yang et al. (2025), e Tabela 1 (p. 12).
> "Em projetos grandes, a análise estática enfrenta dois desafios simultâneos, criar regras para muitos padrões de defeito, incluindo *corner-cases* e semânticas específicas de cada sistema, e percorrer bases de código imensas, e os métodos existentes geralmente sacrificam um deles (Figura 1)" (Seção 1.1, p. 15)
> "Mesmo com janelas da ordem de milhões de *tokens*, submeter uma base de código inteira ao modelo tem custo proibitivo" (Seção 1.1, p. 14)
> "a varredura da base é feita pelo próprio analisador, e não pelo LLM, o que contorna o limite de contexto e o custo" (Seção 1.1, p. 15)
> "Por dispensar a construção de um analisador específico para cada tipo de falha, Hou et al. (2025) utilizam o SemGrep como base para as regras que geram por meio de LLMs, abordagem também adotada neste trabalho." (Seção 1.1, p. 15-16)
> "A configuração de verificações personalizadas exige um alto nível de especialização técnica." (Tabela 1, p. 12)
> "Isso prejudica a escalabilidade e a capacidade de detectar vulnerabilidades imprevistas ou casos extremos (*corner-cases*)" (Tabela 1, p. 12)
> "Essa sobrecarga de contexto exacerba o risco de alucinações da inteligência artificial [...]" (Seção 1.1, p. 14)
> "Na segunda, o LLM gera as regras ou os verificadores que a ferramenta tradicional executa, unindo a capacidade de generalização do modelo à escalabilidade da análise estática" (Seção 1.1, p. 14)
> "A capacidade de analisar vários conteúdos sugere que LLMs são capazes de se adaptar a novos tipos de falhas sem a necessidade de criação explícita de verificações específicas" (Seção 1.1, p. 14)

**Fala sugerida:**
- Esta figura, adaptada do KNighter, resume os três caminhos.
  - O tradicional depende de especialistas, não escala e é fraco em corner-cases. 
  - Mandar o código direto ao LLM tem custo proibitivo. E há risco de alucinação.
  - O terceiro caminho, o LLM aprender o padrão e desenhar a regra, que depois roda sozinha, sendo adaptável e escalável.
- É o caminho deste trabalho, com o SemGrep executando as regras.

### Slide: Pergunta de pesquisa (~35s)
**No TCC:** Seção 1.2 "Formulação do problema" (p. 16), Seção 2.2.4.4 (p. 32), Seção 1.1 (p. 15) e Seção 3.2.2 (p. 43).
> "Um *framework* multi-agente baseado em LLMs é capaz de sintetizar regras para o SemGrep que detectem vulnerabilidades em código C com *recall* e precisão consistentemente superiores aos do *ruleset* tradicional da ferramenta?" (Seção 1.2, p. 16)
> "No contexto desse trabalho, representa a proporção de trechos de códigos classificados que realmente eram *bugs*." (Seção 2.2.4.4, p. 32)
> "Neste caso, indica quantas das vulnerabilidades foram realmente identificadas pelo modelo." (Seção 2.2.4.4, p. 32)
> "O termo multi-agente, mantido no título, deve ser lido nesse sentido restrito: o sistema é composto de papéis distintos [...] que trocam artefatos [...] em um ciclo com retorno" (Seção 3.2.2, p. 43)
> "Ferramentas de análise estática costumam varrer o código com uma série de regras, chamada de conjunto de regras (*ruleset*)" (Seção 1.1, p. 15)
> "O SemGrep disponibiliza um *ruleset* oficial" (Seção 1.1, p. 15)

**Fala sugerida:**
- A pergunta central é esta [ler o slide].
- Os termos:
  - Multi-agente vários papeis de LLM que trocam resultados, eu defino no método.
  - Recall, a fração dos casos vulneráveis detectados sobre o total de casos vulneráveis;
  - Precisão, a fração dos alertas corretos sobre o total de detecções.
  - Ruleset, o conjunto de regras da ferramenta;

### Slide: Escopo (~15s)
**No TCC:** Seção 1.2 (p. 16), Capítulo 1 (p. 11) e Seções 2.2.2.3 a 2.2.2.7 (p. 26-28).
> "O escopo restringe-se à linguagem C, a cinco categorias de CWE (Seção 2.2.2.2) e ao SemGrep como motor de execução das regras." (Seção 1.2, p. 16)
> "Esses tipos de erro são catalogados pela Enumeração de Fraquezas Comuns, do inglês *Common Weakness Enumeration* (CWE), uma lista mantida pela comunidade que descreve fraquezas comuns de *software* [...]" (Cap. 1, p. 11)
> "A CWE-401, chamada de Vazamento de Memória" (Seção 2.2.2.3, p. 26)
> "A CWE-415, chamada de Liberação Dupla" (Seção 2.2.2.4, p. 27)
> "A CWE-416, chamada de Uso Após Liberação" (Seção 2.2.2.5, p. 27)
> "A CWE-457, chamada de Uso de Variável Não Inicializada" (Seção 2.2.2.6, p. 28)
> "A CWE-476, chamada de Desreferenciamento de Ponteiro Nulo" (Seção 2.2.2.7, p. 28)

**Fala sugerida:**
- O escopo é [ler slide].
- CWE, a Enumeração de Fraquezas Comuns, é um catálogo público de tipos de fraqueza.

---

## 2. Objetivos

### Slide: Objetivo geral (~25s)
**No TCC:** Seção 1.3.1 (p. 16-17).
> "Como os critérios de sucesso de um objetivo de pesquisa devem ser definidos antes da execução, e não ajustados depois para se adequar ao resultado [...], o objetivo geral é mantido em sua forma original" (Seção 1.3.1, p. 16-17)
> "O objetivo geral deste trabalho é demonstrar que um *framework* de síntese automatizada de regras [...] apresenta precisão e *recall* consistentemente superiores às abordagens estáticas tradicionais na detecção de vulnerabilidades críticas em linguagem C." (Seção 1.3.1, p. 16)
> "Busca-se demonstrar que este modelo supera abordagens estáticas tradicionais na identificação precisa de, no mínimo, cinco categorias de vulnerabilidades de software [...]" (Seção 1.3.1, p. 16)

**Fala sugerida:**
- O objetivo geral sendo [ler slide].

### Slide: Objetivos específicos (~35s)
**No TCC:** Seção 1.3.2 (p. 17), Seção 2.2.4.4 (p. 33) e Tabela 1 (p. 12).
> "Determinar os limites de detecção semântica (*corner-cases*) que podem ser superados pela abordagem gerativa de LLMs em relação aos conjuntos de regras predefinidas (*ruleset*) estáticos." (Seção 1.3.2, p. 17)
> "Avaliar o ganho quantitativo de desempenho (*Recall*, Precisão e F1-Score) de regras sintetizadas dinamicamente frente aos analisadores tradicionais do estado da arte." (Seção 1.3.2, p. 17)
> "Determinar a viabilidade técnica e a escalabilidade de inferência da arquitetura proposta utilizando modelos de linguagem de menor escala [...]" (Seção 1.3.2, p. 17)
> "A métrica **F1-Score** representa a média harmônica entre a Precisão e Revocação [...]" (Seção 2.2.4.4, p. 33)
> "a capacidade de detectar vulnerabilidades imprevistas ou casos extremos (*corner-cases*)" (Tabela 1, p. 12)
> "utilizando modelos de linguagem de menor escala (com contagem reduzida de parâmetros), visando garantir a viabilidade técnica da execução do *framework* em infraestruturas locais com restrições de custo e *hardware*." (Seção 1.3.2, p. 17)
> "sendo particularmente útil quando se busca um equilíbrio entre as duas." (Seção 2.2.4.4, p. 33)

**Fala sugerida:**
- Os específicos [ler slide].
- O F1 é a média harmônica entre precisão e recall: ele mede o equilíbrio entre as duas e só fica alto quando as duas são altas. Por exemplo, recall de 100% com precisão de 10% dá F1 de só 0,18.

### Slide: Hipótese (~30s)
**No TCC:** Seção 1.3.3 (p. 17) e Seção 1.1 (p. 15).
> "A hipótese desta pesquisa é a de que a geração automatizada de regras [...] produzirá taxas de detecção (*Recall* e *F1-Score*) de vulnerabilidades (CWEs) em C consistentemente superiores e com maior identificação de *corner-cases* quando comparada aos conjuntos de regras predefinidas dos analisadores estáticos tradicionais (como por exemplo *ruleset* tradicional do SemGrep)." (Seção 1.3.3, p. 17)
> "neste trabalho, a expressão *ruleset* tradicional designa as regras desse conjunto para a linguagem C, publicadas no registro público do SemGrep como o pacote `r/c`" (Seção 1.1, p. 15)
> "A hipótese é avaliada diante dos resultados nas Seções 3.4.6 e 4.1." (Seção 1.3.3, p. 17)

**Fala sugerida:**
- [Ler hipotese].
- Os conjuntos de regras predefinidas da hipótese são os dos analisadores estáticos tradicionais, como o ruleset tradicional do SemGrep.
- A hipótese tem duas partes, e vou avaliar cada uma no fim, junto com o objetivo geral de cinco CWEs: superioridade consistente nas taxas de detecção, e maior identificação de corner-cases.

---

## 3. Trabalhos relacionados

### Slide: Trabalho 1: KNighter (~1 min)
**No TCC:** Seção 2.3.1 (p. 34-36), Figura 7 (p. 34-35) e Seção 2.2.3.2 (p. 31).
> "O KNighter foi o primeiro sistema totalmente automatizado de geração de analisadores estáticos." (Seção 2.3.1, p. 34)
> "Com um *commit* como entrada, KNighter retorna como saída um analisador gerado para *Clang Static Analyzer* (CSA)." (Seção 2.3.1, p. 34)
> "Na figura 7 mostra como o KNighter funciona em duas fases: sintetização de *checkers*, o projeto analisa o *patch* de entrada para identificar padrões de *bugs*, sintetiza, a partir do conteúdo identificado, um plano de detecção e implementa um CSA *checker*" (Seção 2.3.1, p. 34)
> "Se ocorre qualquer erro de compilação, é encaminhado para um agente de sintaxe que automaticamente repara o *checker* a partir das mensagens de erro" (Seção 2.3.1, p. 35)
> "no agente de triagem do KNighter, que descarta alarmes falsos produzidos pelos verificadores gerados" (Seção 2.2.3.2, p. 31)

**Fala sugerida:**
- O KNighter foi o primeiro sistema totalmente automático de geração de analisadores estáticos.
- Recebe um commit de correção e gera um verificador para o Clang Static Analyzer, o analisador do compilador Clang.
- Ele trabalha em duas fases com LLM. 
  - Na síntese, analisa o patch para achar o padrão do bug, monta um plano de detecção e gera o verificador; 
  - Se der erro de compilação, um agente de sintaxe repara o verificador a partir das mensagens de erro. 
  - No refinamento, um agente de triagem lê os relatórios e descarta os alarmes falsos.


### Slide: Trabalho 1: KNighter (~1 min)
**No TCC:** Seção 2.3.1 (p. 34-36), Figura 7 (p. 34-35) e Seção 2.2.3.2 (p. 31).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (Seção 2.3.1, p. 35)
> "Em escala maior, os verificadores sintetizados identificaram 92 novos *bugs* no *kernel* do Linux, dos quais 77 foram confirmados, 57 corrigidos e 30 receberam identificadores CVE" (Seção 2.3.1, p. 35)
> "Além disso, notaram limitações relacionadas a *Buffer Overflow* e *Use After Free*." (Seção 2.3.1, p. 35)
> "No entanto, a ferramenta auxiliar difere: enquanto Yang et al. (2025) opera gerenciando regras para CSA, este trabalho opera exclusivamente com SemGrep [...]" (Seção 2.3.1, p. 35)
> "com 36,06% dos *commits* não sendo possível gerar um analisador a partir disso" (Seção 2.3.1, p. 35)
> "a automatização para um sistema de análise estática, gerenciamento de mais de um agente para refinamento e correção, cobrindo CWEs relevantes adotados neste TCC." (Seção 2.3.1, p. 35)
> "KNighter utiliza somente *commits* para seu treinamento [...]; para contribuir na solução deste problema, este trabalho recorre ao *dataset* de NSA Center for Assured Software (2017)." (Seção 2.3.1, p. 36)

**Fala sugerida:**
- Nos resultados, achou 92 bugs novos no kernel do Linux, 77 confirmados e 30 com CVE. 
  - Mas 32% dos relatórios que a triagem marcou como bug eram falsos positivos, em 36% dos commits não conseguiu gerar verificador, e teve dificuldade com estouro de buffer e justamente com uso após liberação.
- Daqui eu herdo a automação com agentes de correção. 
  - As diferenças: uso o SemGrep no lugar do CSA, e além de commits uso os exemplos do Juliet.



### Slide: Trabalho 2: Hou et al. (~1,2 min)
**No TCC:** Seção 2.3.2 (p. 36-38) e Tabela 2 (p. 41).
> "A ferramenta de análise estática utilizada é o SemGrep, escolhido pela extensibilidade de suas regras e pelo suporte a mais de 30 linguagens, o que dispensa construir um analisador para cada checagem" (Seção 2.3.2, p. 36)
> "Para a adaptação de gramática do SemGrep, Hou et al. (2025) utiliza a documentação oficial do SemGrep, incluindo partes relacionadas a Sintaxe de Regras e Sintaxe de Padrões." (Seção 2.3.2, p. 37)
> "Do ponto de vista técnico, a abordagem proposta segue um *workflow* de três estágios: a Geração, Migração e Otimização das regras." (Seção 2.3.2, p. 36)
> "Resultados de Hou et al. (2025) criaram 41 regras válidas comparadas com as 37 geradas por Yang et al. (2025) [...]" (Seção 2.3.2, p. 38)
> "Hou et al. (2025) compara sua efetividade contra ferramentas comuns de análise estática como Smatch, CPPCheck, *ruleset* oficial do SemGrep e TScanCode. Nenhuma das ferramentas identificaram os mesmos de alguns *bugs* que sua metodologia conseguiu [...]" (Seção 2.3.2, p. 38)
> "intervenção humana (10 a 30 min por iteração)" (Tabela 2, p. 41)
> "utilizando regras gramáticas e *few-shot learning* em contexto" (Seção 2.3.2, p. 36)
> "Convertendo o texto para *Markdown*, e inserindo a gramática no contexto dos agentes." (Seção 2.3.2, p. 37)
> "No estágio inicial de Geração, o método dos autores é reconhecimento de *patches* de código e gera descrições das regras, assim gera a regra a partir da descrição." (Seção 2.3.2, p. 36-37)
> "Para o segundo estágio, seu método gera descrições de linguagens naturais e seus *snippets* de teste para a migração da regra, subsequentemente criando a regra." (Seção 2.3.2, p. 37)
> "No último estágio, seu método lê a regra criada, independente se foi gerada ou não, e cria *snippets* para lidar com *corner-cases* [...]" (Seção 2.3.2, p. 37)


**Fala sugerida:**
- Hou gera regras para o próprio SemGrep, escolhido pela extensibilidade e pelas mais de 30 linguagens.
- O modelo recebe exemplos e a documentação do SemGrep.
- Trabalha em três estágios: 
  - gera a regra a partir do patch, 
  - migra para outra linguagem e 
  - otimiza com testes de corner-cases.


### Slide: Trabalho 2: Hou et al. (~1,2 min)
**No TCC:** Seção 2.3.2 (p. 36-38) e Tabela 2 (p. 41).
> "**Validação Gramática**, regras com a gramática válida são aquelas que a regra gerada é reconhecida pela ferramenta de análise estática" (Seção 2.3.2, p. 37)
> "**Validação Funcional**, uma regra é funcionalmente válida a partir que as regras geradas conseguem reportar *bugs* em uma amostra de teste." (Seção 2.3.2, p. 37)
> "Como o trabalho de KNighter provê publicamente um *dataset* com 61 *commits* de *bugs fixes* no Kernel Linux, contendo o erro e sua correção [...]" (Seção 2.3.2, p. 37)
> "apesar de exigir intervenção humana a cada iteração de otimização das regras." (Seção 2.3.2, p. 38)

**Fala sugerida:- A regra passa por duas validações: 
  - a gramatical, o SemGrep aceita a regra, 
  - e a funcional, ela reporta bugs numa amostra de teste.
- A comparação foi nos 61 commits do Linux.
- Superaram o KNighter em regras válidas, 41 contra 37;
  - Acharam bugs que ferramentas comuns e o próprio ruleset do SemGrep não acharam. 
- A limitação é a intervenção humana, de 10 a 30 minutos por iteração. 
- Neste trabalho o ciclo é automático.

### Slide: Trabalho 3: RepoAudit (~1,2 min)
**No TCC:** Seção 2.3.3 (p. 38-40).
> "**(ii) Explorador**, que percorre o repositório sob demanda, analisando uma função por vez." (Seção 2.3.3, p. 39)
> "uma nova consulta ao modelo verifica se as condições de caminho entre funções diferentes não se contradizem, descartando o relatório caso se contradigam" (Seção 2.3.3, p. 39)
> "O agente reproduziu todos os 21 *bugs* relatados em trabalhos anteriores e encontrou 19 novos, totalizando 40 verdadeiros positivos e 11 falsos positivos, uma precisão de 78,43% [...]" (Seção 2.3.3, p. 39)
> "Sem os validadores, os falsos positivos aumentam 245,45%." (Seção 2.3.3, p. 39)
> "Segundo, demonstra empiricamente que etapas de validação reduzem de forma expressiva os falsos positivos gerados por LLMs, o que fundamenta a etapa de validação do *pipeline* (o *gate* determinístico, Seção 3.2.2)." (Seção 2.3.3, p. 40)
> "Primeiro, cobre três das cinco CWEs adotadas neste TCC, oferecendo uma referência direta de desempenho para as mesmas classes de falha." (Seção 2.3.3, p. 40)
> "o RepoAudit consulta o modelo a cada auditoria, de modo que o custo se repete a cada execução e cresce com o tamanho do projeto, enquanto este trabalho utiliza a LLM apenas para gerar regras" (Seção 2.3.3, p. 40)
> "O RepoAudit (ICML 2025) é um agente autônomo baseado em LLMs para auditoria de código em nível de repositório, isto é, a revisão de um projeto inteiro com o objetivo de identificar *bugs*." (Seção 2.3.3, p. 38)
> "Na avaliação, o RepoAudit foi executado com o modelo Claude 3.5 Sonnet, com temperatura zero e análise limitada a cadeias de no máximo quatro funções, sobre três tipos de falha presentes na lista CWE Top 25: desreferenciamento de ponteiro nulo (CWE-476), vazamento de memória (CWE-401) e uso após liberação (CWE-416)." (Seção 2.3.3, p. 39)
> "auditar um repositório com LLMs esbarra em três obstáculos: a janela de contexto limitada, as alucinações, que degradam a qualidade dos relatórios, e o alto custo de tempo e de *tokens* ao analisar projetos de larga escala" (Seção 2.3.3, p. 38)
> "os autores concluem que 19 das 25 categorias (76%) exigem raciocínio global e sensível ao caminho sobre grafos de chamadas, de dependência de dados e de fluxo de controle" (Seção 2.3.3, p. 39)
> "**(i) Iniciador**, que identifica os pontos de partida da análise (as fontes) [...]. Para isso, utiliza a biblioteca de *parsing* *tree-sitter* e um conjunto de casadores de padrões escritos uma única vez para cada tipo de falha" (Seção 2.3.3, p. 39)
> "Os resultados são guardados em uma memória do agente, que também funciona como *cache* para evitar análises repetidas" (Seção 2.3.3, p. 39)
> "um analisador baseado em *parsing* confirma que cada fato de fluxo de dados respeita a ordem do fluxo de controle antes de ser armazenado" (Seção 2.3.3, p. 39)
> "Foram utilizados quinze projetos reais, com média de 251 mil linhas de código" (Seção 2.3.3, p. 39)
> "com custo médio de 0,44 hora e US$ 2,54 por projeto" (Seção 2.3.3, p. 39)

**Fala sugerida:**
- O RepoAudit é um agente que audita o repositório inteiro, seguindo o dado por várias funções. Na avaliação, usa o Claude 3.5 Sonnet.
- Ele enfrenta janela de contexto, alucinação e custo; e 19 das 25 categorias do CWE Top 25 exigem raciocínio global, sensível ao caminho.
- Tem três componentes: 
  - um iniciador, que acha as fontes; 
  - um explorador, que segue o dado uma função por vez, com memória; 
  - um validador, que descarta caminhos impossíveis.
- Chegou a 78% de precisão em 15 projetos; 
  - sem os validadores, os falsos positivos subiam 245%, 
  - ideia por trás do gate.
- Ele cobre três das minhas cinco CWEs, mas consulta o LLM a cada auditoria; 



### Slide: Trabalho 3: RepoAudit (~1,2 min)
**No TCC:** Seção 2.3.3 (p. 38-40).
> "**(ii) Explorador**, que percorre o repositório sob demanda, analisando uma função por vez." (Seção 2.3.3, p. 39)
> "uma nova consulta ao modelo verifica se as condições de caminho entre funções diferentes não se contradizem, descartando o relatório caso se contradigam" (Seção 2.3.3, p. 39)
> "O agente reproduziu todos os 21 *bugs* relatados em trabalhos anteriores e encontrou 19 novos, totalizando 40 verdadeiros positivos e 11 falsos positivos, uma precisão de 78,43% [...]" (Seção 2.3.3, p. 39)
> "Sem os validadores, os falsos positivos aumentam 245,45%." (Seção 2.3.3, p. 39)
> "Segundo, demonstra empiricamente que etapas de validação reduzem de forma expressiva os falsos positivos gerados por LLMs, o que fundamenta a etapa de validação do *pipeline* (o *gate* determinístico, Seção 3.2.2)." (Seção 2.3.3, p. 40)
> "Primeiro, cobre três das cinco CWEs adotadas neste TCC, oferecendo uma referência direta de desempenho para as mesmas classes de falha." (Seção 2.3.3, p. 40)
> "o RepoAudit consulta o modelo a cada auditoria, de modo que o custo se repete a cada execução e cresce com o tamanho do projeto, enquanto este trabalho utiliza a LLM apenas para gerar regras" (Seção 2.3.3, p. 40)
> "O RepoAudit (ICML 2025) é um agente autônomo baseado em LLMs para auditoria de código em nível de repositório, isto é, a revisão de um projeto inteiro com o objetivo de identificar *bugs*." (Seção 2.3.3, p. 38)
> "Na avaliação, o RepoAudit foi executado com o modelo Claude 3.5 Sonnet, com temperatura zero e análise limitada a cadeias de no máximo quatro funções, sobre três tipos de falha presentes na lista CWE Top 25: desreferenciamento de ponteiro nulo (CWE-476), vazamento de memória (CWE-401) e uso após liberação (CWE-416)." (Seção 2.3.3, p. 39)
> "auditar um repositório com LLMs esbarra em três obstáculos: a janela de contexto limitada, as alucinações, que degradam a qualidade dos relatórios, e o alto custo de tempo e de *tokens* ao analisar projetos de larga escala" (Seção 2.3.3, p. 38)
> "os autores concluem que 19 das 25 categorias (76%) exigem raciocínio global e sensível ao caminho sobre grafos de chamadas, de dependência de dados e de fluxo de controle" (Seção 2.3.3, p. 39)
> "**(i) Iniciador**, que identifica os pontos de partida da análise (as fontes) [...]. Para isso, utiliza a biblioteca de *parsing* *tree-sitter* e um conjunto de casadores de padrões escritos uma única vez para cada tipo de falha" (Seção 2.3.3, p. 39)
> "Os resultados são guardados em uma memória do agente, que também funciona como *cache* para evitar análises repetidas" (Seção 2.3.3, p. 39)
> "um analisador baseado em *parsing* confirma que cada fato de fluxo de dados respeita a ordem do fluxo de controle antes de ser armazenado" (Seção 2.3.3, p. 39)
> "Foram utilizados quinze projetos reais, com média de 251 mil linhas de código" (Seção 2.3.3, p. 39)
> "com custo médio de 0,44 hora e US$ 2,54 por projeto" (Seção 2.3.3, p. 39)

**Fala sugerida:**
- O RepoAudit é um agente que audita o repositório inteiro, seguindo o dado por várias funções. Na avaliação, usa o Claude 3.5 Sonnet.
- Ele enfrenta janela de contexto, alucinação e custo; e 19 das 25 categorias do CWE Top 25 exigem raciocínio global, sensível ao caminho.
- Tem três componentes: 
  - um iniciador, que acha as fontes; 
  - um explorador, que segue o dado uma função por vez, com memória; 
  - um validador, que descarta caminhos impossíveis.
- Chegou a 78% de precisão em 15 projetos; 
  - sem os validadores, os falsos positivos subiam 245%, 
  - ideia por trás do gate.
- Ele cobre três das minhas cinco CWEs, mas consulta o LLM a cada auditoria; 
- Neste trabalho o LLM só gera a regra.- Neste trabalho o LLM só gera a regra.


### Slide: Síntese comparativa (~30s)
**No TCC:** Seção 2.3.4, Tabela 2 (p. 40-41), Seções 2.3.1 a 2.3.3 (p. 35-40), Seção 3.2.2 (p. 42), Seção 4.1 (p. 73) e Seção 4.2 (p. 75).
> "LLMs + Clang Static Analyzer (CSA)" (Tabela 2, p. 41)
> "intervenção humana (10 a 30 min por iteração)" (Tabela 2, p. 41)
> "Custo proporcional ao número de fontes e análise entre funções limitada a quatro funções." (Tabela 2, p. 41)
> "*Recall*, precisão/F1, falsos positivos no Juliet, alertas por KLOC em código real." (Tabela 2, p. 41)
> "capaz de operar inteiramente em *hardware* de consumo com modelos de linguagem locais de código aberto" (Seção 4.2, p. 75)
> "Geração automatizada de verificadores estáticos a partir de histórico de *patches*." (Tabela 2, p. 41)
> "Em escala maior, os verificadores sintetizados identificaram 92 novos *bugs* no *kernel* do Linux [...]" (Seção 2.3.1, p. 35)
> "o que corresponde a uma taxa de falsos positivos de 32,2%." (Seção 2.3.1, p. 35)
> "Geração, otimização e migração multilinguagem de regras de análise estática." (Tabela 2, p. 41)
> "LLMs (*few-shot learning*) + SemGrep" (Tabela 2, p. 41)
> "Resultados de Hou et al. (2025) criaram 41 regras válidas comparadas com as 37 geradas por Yang et al. (2025) [...]" (Seção 2.3.2, p. 38)
> "Auditoria autônoma de repositórios inteiros por um agente LLM guiado por fluxo de dados." (Tabela 2, p. 41)
> "LLM (Claude 3.5 Sonnet) + agente com memória e validadores (*tree-sitter*)." (Tabela 2, p. 41)
> "uma precisão de 78,43%" (Seção 2.3.3, p. 39)
> "o RepoAudit consulta o modelo a cada auditoria, de modo que o custo se repete a cada execução e cresce com o tamanho do projeto" (Seção 2.3.3, p. 40)
> "Geração automatizada de regras para o SemGrep a partir de exemplos (achados de um detector LLM, pares do Juliet ou achados do analisador de grafos)." (Tabela 2, p. 41)
> "LLMs (*few-shot learning*) + *CWEs datasets* + SemGrep" (Tabela 2, p. 41)
> "o sistema implementado estrutura-se em dois papéis centrais executados por modelos de linguagem (**gerador** e **corretor**)" (Seção 3.2.2, p. 42)
> "O valor demonstrado é, portanto, o de chegar automaticamente, a partir de exemplos e sem intervenção humana, a uma regra [...]" (Seção 4.1, p. 73)

**Fala sugerida:**
- A tabela resume: o KNighter usa o Clang Static Analyzer, Hou e colegas dependem de intervenção humana, e o RepoAudit paga o LLM a cada auditoria. Aqui o ciclo é automático, roda em modelos locais e mede os alertas em código real. Os exemplos vêm de um conjunto de testes, o Juliet, que apresento a seguir.

---

## 4. Ferramentas utilizadas

### Slide: Ferramenta: SemGrep (~1 min)
**No TCC:** Seções 2.2.1.6 e 2.2.1.7 (p. 21-23), Seção 1.1 (p. 15) e Seção 3.4.6 (p. 64).
> "Sua gramática baseada em YAML mimetiza a sintaxe da linguagem alvo [...]" (Seção 2.2.1.6, p. 21)
> "SemGrep converte código em uma árvore de sintaxe abstrata universal, do inglês *Universal Abstract Syntax Tree* (UAST), aplicando um *pattern-matching* uniforme em mais de 30 linguagens" (Seção 2.2.1.6, p. 21)
> "se a metavariável é reutilizada na mesma regra, o SemGrep exigirá que o valor capturado seja exatamente o mesmo" (Seção 2.2.1.6, p. 21)
> "é possível omitir detalhes não importantes com (...)" (Seção 2.2.1.6, p. 22)
> "Além do modo de busca (*search*), que casa formas sintáticas de código, o SemGrep possui um modo de rastreamento de contaminação (*taint*), habilitado por `mode: taint`, que pergunta se um dado que nasce em um ponto do código alcança outro" (Seção 2.2.1.7, p. 23)
> "O SemGrep disponibiliza um *ruleset* oficial [...]; neste trabalho, a expressão *ruleset* tradicional designa as regras desse conjunto para a linguagem C, publicadas no registro público do SemGrep como o pacote `r/c`" (Seção 1.1, p. 15)
> "do qual duas regras mostraram-se diretamente relevantes para os CWEs avaliados neste trabalho: `c.lang.security.function-use-after-free`, para o CWE-416, e `c.lang.security.double-free`, para o CWE-415." (Seção 3.4.6, p. 64)
> "O SemGrep é uma ferramenta de código aberto na qual o usuário descreve, em arquivos no formato YAML, regras [...]" (Seção 1.1, p. 15)
> "Para o CWE-416, a linha de base é essa regra isolada. Para o CWE-415, a regra `double-free` isolada detecta apenas 4,4% dos casos [...]; por isso, a linha de base do CWE-415 é o pacote inteiro" (Seção 3.4.6, p. 64)

**Fala sugerida:**
- No SemGrep, o padrão da regra imita a sintaxe da própria linguagem, e o código vira uma árvore de sintaxe abstrata universal: o mesmo motor serve a mais de 30 linguagens.
- A metavariável captura um valor e exige que ele se repita igual; o curinga, as reticências, representa qualquer sequência de código.
- Ele tem dois modos: o de busca, que casa formas de código, e o taint, que rastreia um dado da fonte ao sumidouro, no próximo slide.
- O ruleset tradicional para C é o pacote `r/c`. No CWE-416, a regra tradicional é a regra do pacote para ele; no 415, a linha de base é o pacote inteiro, porque a regra `double-free` sozinha pega só 4,4%.

### Slide: Exemplo de regra SemGrep (~30s)
**No TCC:** Seção 1.1, Figura 2 (p. 15) e Seção 2.2.1.6 (p. 21-23).
> "O SemGrep é uma ferramenta de código aberto na qual o usuário descreve, em arquivos no formato YAML, regras cujos padrões imitam a própria sintaxe da linguagem analisada, como ilustra a Figura 2" (Seção 1.1, p. 15)
> "(i) **Metavariáveis** (ex.: *$USER_DATA*, *$X*), a partir de um cifrão e nome da variável em letras maiúsculas." (Seção 2.2.1.6, p. 21)
> "Predicados de exclusão, como *pattern-not* e *pattern-not-inside*, descartam ocorrências que já estão protegidas [...]" (Seção 2.2.1.6, p. 22-23)
> "Regra SemGrep para senha embutida em argumento (Python)" (Figura 2, p. 15)
> "*Tags* como *pattern* ou *pattern-inside* são predicados, com ***pattern*** sendo uma afirmação exata" (Seção 2.2.1.6, p. 22)

**Fala sugerida:**
- Um exemplo de regra de busca, em Python: o `pattern` casa funções com senha embutida como argumento padrão, e o `pattern-not` exclui as senhas vazias. `$FUNC` é uma metavariável, e a mensagem pode reutilizá-la. O exemplo é adaptado de Hou et al.

### Slide: Modo *taint* (~1 min)
**No TCC:** Seção 2.2.1.7 (p. 23-25).
> "A regra nomeia três papéis: as **fontes** (`pattern-sources`), onde o dado passa a ser considerado contaminado; os **sumidouros** (`pattern-sinks`), onde o uso de um dado contaminado é perigoso; e, opcionalmente, os **desinfetantes** (`pattern-sanitizers`), onde a contaminação termina." (Seção 2.2.1.7, p. 23)
> "com a fonte `free(p)`, ficaria contaminado o resultado da chamada, que nem existe, pois `free` não retorna valor, e não a variável `p`, que é o que importa nos usos seguintes." (Seção 2.2.1.7, p. 23)
> "A opção `by-side-effect` resolve isso. Quando a fonte casa, a variável indicada por `focus-metavariable` passa a ser considerada contaminada daquele ponto do código em diante [...]" (Seção 2.2.1.7, p. 23)
> "Com `by-side-effect: true`, a própria ocorrência casada pela fonte também conta como contaminada: em `free(p)`, o `p` que aparece dentro da chamada já está contaminado. Com `by-side-effect: only`, a contaminação vale apenas para as ocorrências seguintes da variável, e não para a que a fonte casou" (Seção 2.2.1.7, p. 23)
> "Assim, em `free(p); ...; p->campo = 1;` a contaminação nasce em `free(p)` e chega ao sumidouro `p->campo`, e o achado é reportado; se entre as duas linhas houver `p = NULL`, o desinfetante encerra o rastreamento e nada é reportado." (Seção 2.2.1.7, p. 24)
> "Se um dado contaminado e não higienizado alcança um sumidouro, o achado é reportado no sumidouro" (Seção 2.2.1.7, p. 23)

**Fala sugerida:**
- Uma regra de taint tem três papéis: a fonte, onde o dado fica "contaminado"; o sumidouro, onde usar esse dado é perigoso e o alerta sai; e o desinfetante, onde a contaminação termina.
- Em C, `free(p)` não produz valor, mas muda o estado de `p`; a opção `by-side-effect` contamina a própria variável dali em diante.
- Ela tem dois valores: com `true`, a própria ocorrência da fonte também conta; com `only`, só as ocorrências seguintes. Guardem essa diferença, porque ela explica o CWE-415.
- No exemplo: depois de `free(p)`, `p->campo` gera alerta; com `p = NULL` no meio, não.

### Slide: Regra *taint* para o CWE-416 (~30s)
**No TCC:** Seção 2.2.1.7, Figura 6 (p. 24), e Seção 3.2.3 (p. 46).
> "Em forma simplificada, a fonte é `free($P)`, com a própria variável contaminada por efeito colateral; um dos sumidouros é o acesso `$P->...`; e os desinfetantes são as reatribuições, como `$P = NULL`" (Seção 2.2.1.7, p. 24)
> "o modelo preenche uma estratégia pré-definida de rastreamento de contaminação (*taint*, Seção 2.2.1.7), representada como um JSON de preenchimento, reduzindo a liberdade de síntese à escolha dos padrões e nomes de funções relevantes" (Seção 3.2.3, p. 46)
> "A regra aprovada para o CWE-416 (Seção 3.4.3) ilustra os três papéis." (Seção 2.2.1.7, p. 24)
> "Regra *taint* simplificada para o CWE-416." (Figura 6, p. 24)

**Fala sugerida:**
- E esta é a mesma ideia escrita como regra: as linhas 2 a 6 são a fonte, `free($P)` com `by-side-effect`; as linhas 7 a 10, o sumidouro, um acesso a `$P`; e as linhas 11 a 15, o desinfetante, `$P = NULL`. É a regra aprovada do CWE-416, em forma simplificada.

### Slide: Ferramenta: Juliet Test Suite (~50s)
**No TCC:** Seção 2.2.4.1 (p. 31-32), Seção 2.2.4.4 (p. 33), Seção 3.2.2 (p. 43-45), Tabela 6 (p. 52), Seção 3.4.8 (p. 70) e Seção 4.3 (p. 77).
> "O *Juliet Test Suite* é uma coleção de programas escritos em C/C++ e Java, contendo casos de teste sintéticos, que foram desenvolvidas como exemplos de vulnerabilidades" (Seção 2.2.4.1, p. 31)
> "A coleção foi desenvolvida por NSA Center for Assured Software (2017), um projeto de domínio público. A versão mais recente 1.3 para C/C++ possui mais de 64 mil casos de teste espalhados em mais de 100 mil arquivos." (Seção 2.2.4.1, p. 31)
> "976 vulneráveis e 976 corrigidos" (Tabela 6, p. 52)
> "os 6 casos de cada uma das 19 variantes de fluxo do Juliet que cabem em uma função (01 a 18 e 31), e nenhum caso das variantes que cruzam funções ou arquivos ou usam globais, ponteiros para ponteiros ou uniões" (Seção 3.4.8, p. 70)
> "mas não por variante funcional (o tipo de dado do caso, como `char`, `wchar_t` ou `struct`), que aparece dos dois lados" (Seção 4.3, p. 77)
> "pares de código vulnerável/seguro do *dataset* (`pairs`)" (Seção 3.2.2, p. 45)
> "O *dataset* não foca em problemas lógicos ou de arquitetura geral de *software*, mas em vulnerabilidades de código categorizadas pelo sistema CWE" (Seção 2.2.4.1, p. 31)
> "um alerta em uma função de código seguro (*good*) conta como falso positivo" (Seção 2.2.4.4, p. 33)
> "Os 6 falsos positivos estão todos na variante 17 (laço)." (Seção 3.4.8, p. 70)
> "a síntese de regras usa apenas o Juliet Test Suite, como fonte de casos rotulados" (Seção 3.2.2, p. 43)

**Fala sugerida:**
- O Juliet é uma coleção de domínio público desenvolvida pelo NSA Center for Assured Software, com milhares de casos sintéticos, rotulados por CWE, cada um em duas versões: a vulnerável e a corrigida.
- O mesmo defeito aparece em várias variantes de fluxo: dentro de uma função, atravessando funções ou arquivos, em laços, com ponteiros para ponteiros. E em variantes funcionais, que mudam o tipo de dado envolvido.
- Aqui ele fornece treino e teste, as versões corrigidas medem os falsos positivos, e o par pode servir de exemplo ao modelo.

---

## 5. Método

### Slide: Método: DSR e "multi-agente" (~1 min)
**No TCC:** Seção 3.1 (p. 42), Seção 3.2.1 (p. 42) e Seção 3.2.2 (p. 42-45).
> "O DSR é um paradigma de pesquisa fundamentalmente focado na resolução de problemas, responsável por produzir quatro tipos de artefatos: constructos, modelos, métodos, instanciações" (Seção 3.1, p. 42)
> "(4) **aplicação no mundo real**, em que as regras são executadas sobre o repositório *open-source* *git/git*, assumido como funcionalmente correto, para medir a taxa de alertas por KLOC." (Seção 3.1, p. 42)
> "o sistema implementado estrutura-se em dois papéis centrais executados por modelos de linguagem (**gerador** e **corretor**) e um componente determinístico, o ***gate* de avaliação** [...]" (Seção 3.2.2, p. 42)
> "O termo multi-agente, mantido no título, deve ser lido nesse sentido restrito: o sistema é composto de papéis distintos [...] que trocam artefatos [...] em um ciclo com retorno [...]; não há negociação nem coordenação autônoma entre eles, e a ordem das etapas é fixa." (Seção 3.2.2, p. 43)
> "O ciclo deste trabalho está estruturado em quatro fases: (1) **construção de *dataset***, organização e identificação de *datasets* públicos; (2) ***pipeline* de geração de regras** [...]; (3) **avaliação de resultados** [...]" (Seção 3.1, p. 42)
> "O projeto inicial previa um *pipeline* de quatro agentes LLM" (Seção 3.2.1, p. 42)
> "O ***gate*** é inteiramente determinístico" (Seção 3.2.2, p. 44)
> "(o detector que produz os achados, o gerador, o corretor e, opcionalmente, o crítico e o fusor)" (Seção 3.2.2, p. 43)
> "Dois papéis adicionais foram implementados como mecanismos opcionais, com poucas execuções exploratórias e sem resultado conclusivo reportado" (Seção 3.2.2, p. 45)

**Fala sugerida:**
- O método é o Design Science Research: construir um artefato e avaliá-lo, com quatro tipos de artefato: constructo, modelo, método e instanciação.
- O ciclo tem quatro fases: dataset, pipeline de geração, avaliação de resultados no Juliet e aplicação no mundo real, no repositório open-source git/git, em C.
- A implementação tem dois papéis de LLM, o gerador e o corretor, e um gate determinístico: um filtro, sem LLM, que mede a regra e decide se ela é aprovada.
- Por isso "multi-agente" vale aqui num sentido restrito: são papéis distintos, com instruções próprias, que trocam artefatos num ciclo com retorno. O detector é uma etapa prévia; crítico e fusor são opcionais. Não há negociação, e a ordem é fixa.

### Slide: Arquitetura proposta no projeto (~40s)
**No TCC:** Seção 3.2.1, Figura 8 (p. 42-43).
> "O projeto inicial previa um *pipeline* de quatro agentes LLM (Figura 8): análise e abstração dos exemplos de código vulnerável e corrigido; síntese da regra na gramática do SemGrep; correção sintática, com descarte da regra após três tentativas; e consolidação periódica das regras de um mesmo CWE." (Seção 3.2.1, p. 42)
> "O módulo de *dataset* combinaria o Juliet Test Suite com históricos de *commits* de projetos *open-source*." (Seção 3.2.1, p. 42)
> "A Seção 3.2.2 descreve como esse desenho foi reduzido durante a implementação." (Seção 3.2.1, p. 42)

**Fala sugerida:**
- No projeto, o pipeline tinha quatro agentes LLM: um que analisa o par de código e descreve o padrão, um que gera a regra, um de correção sintática, descartando a regra após três tentativas, e um que consolidaria as regras de um mesmo CWE.
- A entrada seria um commit ou os códigos do Juliet. Na implementação, isso foi reduzido.

### Slide: Arquitetura efetivamente implementada (~55s)
**No TCC:** Seção 3.2.2 (p. 43) e Figura 9 (p. 44).
> "A entrada reúne os casos do Juliet Test Suite, divididos em treino e teste por variante de fluxo, o repositório *git/git*, também dividido em treino e teste, e os exemplos escolhidos para o gerador. O gerador escreve a regra candidata, que o *gate* avalia apenas sobre o treino." (Seção 3.2.2, p. 43)
> "Se a regra é aprovada, ela é executada sobre o teste e passa ao conjunto final; se é reprovada, o crítico, quando ativado, explica a causa provável, e o corretor escreve uma nova versão, que volta ao *gate*." (Seção 3.2.2, p. 43)
> "Juliet: treino e teste por variante de fluxo (cinco dobras por semente)" (Figura 9, p. 44)
> "*git/git*: treino 70%, teste 30%" (Figura 9, p. 44)
> "Regra no formato configurado (`yaml`, `spec`, `template`, `form` ou `formsearch`)" (Figura 9, p. 44)
> "*recall* ≥ 50%; zero FP no Juliet; ≤ 0,1 alerta por KLOC no *git/git*" (Figura 9, p. 44)
> "Variantes e arquivos retidos" (Figura 9, p. 44)
> "Relatório do *gate*; `guard` e `field_correct`; até seis correções (sete tentativas); fusor opcional. Sem aprovação, a melhor tentativa só é avaliada no teste." (Figura 9, p. 44)

**Fala sugerida:**
- Esta é a arquitetura que de fato rodou. A entrada são os casos do Juliet, divididos em treino e teste, e o git/git, também dividido.
- O gerador escreve a regra no formato configurado; o gate a avalia no treino; aprovada, ela é medida no teste e entra no conjunto final; reprovada, passa pelo crítico, que é opcional, e pelo corretor, que escreve uma nova versão e a devolve ao gate.
- Sem aprovação depois de até seis correções, a melhor tentativa só é avaliada no teste.

### Slide: Arquitetura implementada e critério de aprovação (~1,1 min)
**No TCC:** Seção 3.2.2 (p. 42-45), Seção 3.2.3 (p. 46) e Seção 3.2.6 (p. 50-51).
> "O ciclo se repete até a aprovação ou até o fim do orçamento de seis correções, o que dá até sete tentativas avaliadas por dobra, contando a geração." (Seção 3.2.2, p. 43)
> "com o orçamento original de três, o corretor repetia a mesma regra reprovada já na terceira ou quarta tentativa. A repetição persistiu em parte das execuções [...], o que motivou o mecanismo `field_correct`" (Seção 3.2.2, p. 44)
> "o corretor responde apenas com o novo valor de um único campo (um padrão, uma exclusão ou um padrão de exclusão de contexto), escolhido ciclicamente a cada tentativa, enquanto o restante da regra permanece inalterado." (Seção 3.2.3, p. 46)
> "Uma regra é considerada **aprovada** quando satisfaz, no conjunto de treinamento, os três critérios do *gate* definidos na Seção 3.2.6" (Seção 3.2.2, p. 45)
> "Uma regra somente é considerada aprovada quando atinge *recall* mínimo de 50% no conjunto de treinamento, nenhum falso positivo no Juliet Test Suite e taxa de alerta no mundo real igual ou inferior a 0,1 alertas por KLOC." (Seção 3.2.6, p. 50-51)
> "a taxa de alertas em código assumido correto, um desses critérios, é chamada neste texto também de **ruído**." (Seção 3.2.2, p. 45)
> "O **gerador** escreve a regra candidata a partir dos exemplos de código vulnerável e seguro de um CWE [...]" (Seção 3.2.2, p. 43)
> "responsável por validar sintaticamente, executar e avaliar quantitativamente cada regra candidata" (Seção 3.2.2, p. 43)
> "O **corretor** recebe a regra candidata e o relatório de erros ou métricas do *gate* e produz uma nova versão da regra [...]" (Seção 3.2.2, p. 44)
> "O teto de seis correções é um ajuste empírico, e não o resultado de uma comparação entre tetos" (Seção 3.2.2, p. 44)
> "quantifica a taxa de alertas por mil linhas de código (KLOC) que a regra dispara sobre código idiomático e não-vulnerável" (Seção 3.2.6, p. 50)
> "uma base de código real de um projeto *open-source* maduro (o repositório *git/git*), assumida como funcionalmente correta." (Seção 3.2.6, p. 50)

**Fala sugerida:**
- O gerador escreve a regra a partir dos exemplos; o gate, sem LLM, valida a sintaxe, executa o SemGrep e mede; e o corretor recebe o relatório do gate e escreve uma nova versão.
- O corretor tenta até seis vezes. Como ele tendia a repetir a mesma regra, criei o `field_correct`, que corrige só o campo apontado.
- O critério de aprovação é rigoroso de propósito e é decidido no treino, com três condições ao mesmo tempo: recall de pelo menos 50%, zero falsos positivos no Juliet, e no máximo 0,1 alerta por mil linhas de código no git/git, um projeto real que assumo correto. Essa taxa é o que chamo de ruído.

### Slide: Protocolo de avaliação e métrica (~1,3 min)
**No TCC:** Seção 2.2.4.4 (p. 32-33) e Seção 3.2.6 (p. 50-51).
> "A avaliação de cada regra sintetizada segue um protocolo de validação cruzada por dobras (*k-fold cross-validation*), com k = 5, agrupado pelas variantes de fluxo do Juliet Test Suite [...]" (Seção 3.2.6, p. 50)
> "“Dobra aprovada” designa, portanto, uma execução cuja regra passou no *gate*." (Seção 3.2.6, p. 50)
> "Os arquivos do repositório *git/git* são divididos, de forma determinística, em uma parte de treino (70%) e uma de teste (30%) [...]" (Seção 3.2.6, p. 51)
> "A semente determina a distribuição das variantes entre as dobras, os exemplos mostrados ao gerador e a divisão do *git/git* em treino e teste" (Seção 3.2.6, p. 50)
> "cada configuração experimental foi repetida com múltiplas sementes (*seeds*) de particionamento, inicialmente duas e, nas configurações consideradas mais relevantes, estendidas a cinco." (Seção 3.2.6, p. 50)
> "Esse critério não verifica se o alerta aponta a linha exata do defeito, o que favorece regras amplas [...] o *recall* só é tomado como evidência quando acompanhado de zero falso positivo no Juliet e de ruído baixo em código real" (Seção 2.2.4.4, p. 33)
> "Cada dobra é uma execução independente do ciclo completo: o gerador vê apenas casos das variantes de treino daquela dobra, produz sua própria regra, e essa regra é aprovada ou não pelo *gate* e então medida nas variantes de teste." (Seção 3.2.6, p. 50)
> "A taxa de alerta que decide a aprovação de uma regra é medida sobre a parte de treino, durante a síntese" (Seção 3.2.6, p. 51)
> "O *recall* é contado por caso de teste (um caso é detectado se algum alerta verdadeiro cai em qualquer um de seus arquivos), e a precisão, por alerta." (Seção 2.2.4.4, p. 33)
> "Um alerta dentro de uma função cujo nome indica o código vulnerável (*bad*) conta como verdadeiro positivo em qualquer linha dessa função, e não apenas na linha do defeito" (Seção 2.2.4.4, p. 33)

**Fala sugerida:**
- A avaliação é por validação cruzada: as variantes de fluxo do Juliet são divididas em cinco grupos, e em cada dobra a regra é sintetizada com quatro grupos e testada no quinto. Uma dobra aprovada é uma execução cuja regra passou. Cada dobra é uma síntese completa, com o próprio gate.
- O git/git também é dividido: 70% para o treino, que decide a aprovação, e 30% para o teste.
- Cada configuração teve até cinco sementes, os valores que fixam os sorteios. A semente muda a partição, os exemplos e a divisão do git/git.
- E, como é usual no Juliet, um alerta em qualquer linha da função vulnerável conta como acerto. Isso favorece regras amplas, então o recall só vale junto com zero falsos positivos e ruído baixo.

### Slide: Ambiente experimental e dados (~50s)
**No TCC:** Seção 3.3.1, Tabelas 5 e 6 (p. 51-52), e Seção 4.2 (p. 75).
> "capaz de operar inteiramente em *hardware* de consumo com modelos de linguagem locais de código aberto" (Seção 4.2, p. 75)
> "NVIDIA GeForce GTX 1060, 6 GB" (Tabela 5, p. 52)
> "O modelo de 30 bilhões de parâmetros (16,4 GB) não cabe na memória da placa de vídeo; por isso, apenas 10 de suas 48 camadas são carregadas na GPU e as demais permanecem na memória principal [...]" (Seção 3.3.1, p. 52)
> "Juliet, CWE-401 [...] 976 [...] Juliet, CWE-416 [...] 138" (Tabela 6, p. 52)
> "644 arquivos `.c` (399.562 linhas), assumidos corretos" (Tabela 6, p. 52)
> "Processador [...] Intel Core i5-12400F (6 núcleos e 12 *threads*) [...] Memória [...] 32 GB de RAM [...] Sistema operacional [...] Windows 10 [...] Linguagem [...] *Python* 3.13 [...] Execução dos modelos [...] `llama-cpp-python` 0.3.35, com arquivos GGUF quantizados [...] Analisador estático [...] SemGrep, edição *Community*, versão 1.174 ou superior" (Tabela 5, p. 52)
> "Juliet, CWE-401 [...] 976 [...] 976 vulneráveis e 976 corrigidos [...] Juliet, CWE-415 [...] 272 [...] 380 vulneráveis e 380 corrigidos [...] Juliet, CWE-416 [...] 138 [...] 150 vulneráveis e 150 corrigidos [...] Juliet, CWE-457 [...] 560 [...] 616 vulneráveis e 616 corrigidos [...] Juliet, CWE-476 [...] 284 [...] 386 vulneráveis e 386 corrigidos" (Tabela 6, p. 52)
> "*git/git*, *commit* `8103b44` (3 out. 2026) [...] não se aplica" (Tabela 6, p. 52)
> "Um caso pode ocupar mais de um arquivo." (Tabela 6, p. 52)

**Fala sugerida:**
- Tudo rodou num computador doméstico, com placa de vídeo de 6 GB; o modelo de 30 bilhões só cabe nela em parte. É um Core i5 com 32 GB de RAM, Windows 10 e Python 3.13; os modelos são GGUF quantizados, no llama-cpp-python, e o analisador é o SemGrep Community.
- Os dados: do Juliet, de 138 casos no CWE-416 a 976 no 401; e o git/git, com 644 arquivos C e cerca de 400 mil linhas.

---

## 6. Configurações avaliadas

### Slide: Formatos de saída do gerador (~50s)
**No TCC:** Seção 3.2.3 (p. 45-46) e Seção 4.2 (p. 74).
> "cinco formatos distintos de saída foram implementados e avaliados para a regra candidata, cada um restringindo de forma diferente a liberdade do modelo gerador" (Seção 3.2.3, p. 45)
> "o modelo escreve livremente a regra completa na gramática YAML do SemGrep" (Seção 3.2.3, p. 45)
> "o modelo escreve uma especificação em JSON dos padrões, posteriormente traduzida deterministicamente para a gramática do SemGrep" (Seção 3.2.3, p. 45)
> "o modelo preenche uma estratégia pré-definida de rastreamento de contaminação" (Seção 3.2.3, p. 46)
> "o modelo preenche as lacunas de uma regra em modo *taint* (fonte, desinfetantes e usos perigosos de uma variável), com o decodificador do modelo restrito por uma gramática formal do esqueleto" (Seção 3.2.3, p. 46)
> "equivalente ao anterior, porém para o modo de busca (*search*) do SemGrep" (Seção 3.2.3, p. 46)
> "formatos de saída de regra progressivamente mais restritos" (Seção 4.2, p. 74)

**Fala sugerida:**
- O formato de saída é a forma em que o gerador entrega a regra, do mais livre ao mais restrito.
- No `yaml`, ele escreve a regra inteira; no `spec`, escreve um JSON que é traduzido para a regra; no `template`, preenche uma estratégia taint pré-definida; no `form`, preenche as lacunas de uma regra taint sob uma gramática formal; e o `formsearch` é o mesmo que o `form`, para o modo de busca.

### Slide: Combinações de modelos (~55s)
**No TCC:** Seção 3.2.5 e Tabela 4 (p. 49-50).
> "Todas as combinações utilizam o mesmo modelo de 3 bilhões de parâmetros (Qwen2.5-Coder-3B) na etapa de detecção inicial de vulnerabilidades, variando o modelo responsável pela geração e correção das regras." (Seção 3.2.5, p. 49)
> "a combinação C, baseada em um modelo de 4 bilhões de parâmetros" (Seção 3.2.5, p. 49)
> "Qwen3-Coder-30B-A3B (*Mixture-of-Experts*, aproximadamente 3 bilhões de parâmetros ativos por *token*, com *offload* parcial para GPU)" (Tabela 4, p. 50)
> "As combinações C e D diferem não só no número de parâmetros, mas também na família [...], na arquitetura [...] e na quantização, de modo que a diferença entre elas não pode ser atribuída ao porte isoladamente." (Seção 3.2.5, p. 49)
> "C [...] Qwen3-4B-Instruct-2507 [...] Q6_K (3,3 GB)" (Tabela 4, p. 50)
> "na família (de uso geral, no C, e especializado em código, no D), na arquitetura (densa, no C, e de mistura de especialistas, no D) e na quantização" (Seção 3.2.5, p. 49)
> "detalhadas na Tabela 4 e identificadas por letras (combinação A a I, ou Combo A a I nas tabelas)." (Seção 3.2.5, p. 49)
> "As combinações G, H e I, com modelos remotos acessados por API (Groq, Gemini e OpenRouter), foram sondagens isoladas e não sustentam o Objetivo Específico 3." (Seção 3.2.5, p. 49)

**Fala sugerida:**
- A combinação é qual LLM gera e corrige. As principais: a C, de 4 bilhões de parâmetros, de uso geral; e a D, de 30 bilhões, especializada em código, com uns 3 bilhões ativos por token.
- Um cuidado: C e D diferem em porte, família, arquitetura e quantização, que é a compressão dos pesos. Então eu não atribuo a diferença entre elas só ao tamanho.
- O detector é sempre o Qwen2.5-Coder-3B; as outras combinações e as sondagens remotas estão na reserva.

### Slide: Modo de exemplos e mecanismos do corretor (~1 min)
**No TCC:** Seção 3.2.2 (p. 42-45), Seção 3.2.4 (p. 47) e Seção 3.2.5 (p. 49).
> "o parâmetro de **modo de exemplos** (`example_mode`), que determina o que é mostrado ao gerador: os achados do detector (`findings`, padrão), pares de código vulnerável/seguro do *dataset* (`pairs`), achados da análise de grafos de eventos (`graph`) ou nenhum exemplo (`none`)." (Seção 3.2.2, p. 45)
> "Apontar textualmente onde um defeito pode estar é uma tarefa estruturalmente mais tolerante a erro do que produzir uma regra sintaticamente válida, de modo que um modelo pequeno foi usado para a primeira" (Seção 3.2.5, p. 49)
> "Para cada função do código-fonte analisado, esse componente constrói, por meio de *tree-sitter*, um grafo de eventos (alocação, liberação, uso, reatribuição) conectados por arestas de fluxo de controle [...]" (Seção 3.2.4, p. 47)
> "o ***guard***, que impede que uma correção substitua a melhor regra já encontrada caso a nova versão apresente pontuação inferior; o **`project_apis`**, que insere no *prompt* os nomes das funções de memória próprias do projeto-alvo" (Seção 3.2.2, p. 45)
> "do que os achados, predominantemente textuais, do detector inicial de 3 bilhões de parâmetros." (Seção 3.2.4, p. 47)
> "que não utiliza nenhum modelo de linguagem: um analisador de grafos de eventos de memória." (Seção 3.2.4, p. 47)

**Fala sugerida:**
- O modo de exemplos é o que o gerador vê: o relatório do detector, um LLM pequeno que aponta trechos suspeitos; o par do Juliet; ou os achados de um analisador de grafos que construí, sem LLM, que segue alocação, liberação e uso de cada ponteiro. O relatório do detector é o modo padrão.
- E dois mecanismos do corretor: o `guard`, que nunca troca a melhor regra por uma pior, e o `project_apis`, que põe no prompt os nomes das funções de memória do projeto.
- Então, Combo D, template, pairs mais guard quer dizer: modelo de 30 bilhões, formato template, exemplos em pares, com guard.

---

## 7. Resultados

*(É o bloco mais longo. Fale devagar nos dois slides da comparação.)*

### Slide: Síntese dos resultados por CWE (~1,3 min)
**No TCC:** Seção 3.4, Tabela 7 (p. 54), Seção 3.4.1 (p. 55), Seção 3.4.3 (p. 57-58), Seção 3.4.5 (p. 59), Seção 3.4.6 (p. 65) e Seção 3.4.7 (p. 68).
> "Ao final das rodadas experimentais, apenas o CWE-416 obteve alguma dobra aprovada pelo *gate*, e de forma inconsistente entre sementes" (Seção 3.4.5, p. 59)
> "CWE-415 [...] 43,3%–76,3% [...] 0 de 5 [...] CWE-401 [...] 25,2%–25,7% [...] 0 de 2 [...] CWE-476 [...] 22,9%–24,8% [...] 0 de 2" (Tabela 7, p. 54)
> "duas das cinco sementes passaram a obter ao menos uma dobra aprovada" (Seção 3.4.3, p. 57)
> "Em nenhuma das cinco sementes da melhor configuração (`yaml`, `example_mode=graph`, combinação D) os três critérios do *gate* foram satisfeitos ao mesmo tempo" (Seção 3.4.5, p. 59)
> "(*recall* médio por semente de 5,0% e 0%)" (Seção 3.4.1, p. 55)
> "*Recall*: faixa das médias por semente no conjunto de teste." (Tabela 7, p. 54)
> "a dobra efetivamente aprovada em cada uma dessas duas sementes obteve 57,14% de *recall* (o valor mais baixo entre as cinco dobras de sua semente)" (Seção 3.4.3, p. 57)
> "CWE-416 [...] Combo D, `template`, `pairs` + `guard`** [...] 89,2%–100% [...] 2 de 5 sementes*" (Tabela 7, p. 54)
> "CWE-415 [...] Combo D, `yaml`, `example_mode=graph`" (Tabela 7, p. 54)
> "CWE-457 [...] Combo C, `formsearch` [...] 0%–5,0% [...] 0 de 2" (Tabela 7, p. 54)
> "**Empatada com a mesma configuração sem o `guard`" (Tabela 7, p. 54)
> "o *recall* médio das cinco dobras de cada semente concentrou-se numa faixa mais estreita (89,2% a 100%)." (Seção 3.4.3, p. 57)
> "Esses valores, porém, são médias que incluem regras reprovadas pelo *gate*." (Seção 3.4.6, p. 65)
> "têm texto de regra diferente, mas detectam exatamente os mesmos 72 dos 138 casos do Juliet (52,2%)" (Seção 3.4.7, p. 68)
> "A configuração `pairs` sem o `guard` também aprova duas de 25 dobras" (Seção 3.4.7, p. 68)

**Fala sugerida:**
- Só o CWE-416 teve regra aprovada pelo gate, em duas das cinco sementes. Foi com a combinação D, formato `template`, `pairs` com `guard`, e recall médio de 89,2 a 100%.
- O CWE-415 teve recall alto, de 43% a 76%, mas nunca conjugado com zero falsos positivos e ruído baixo. O 401 e o 476 ficaram em torno de 25%, e o 457 em até 5%. No 415, no 401 e no 476, a melhor configuração foi a D, em `yaml`, com exemplos do grafo; no 457, a C, em `formsearch`.
- A coluna de recall é a média das cinco dobras, incluindo as reprovadas. A dobra que de fato passou no gate teve 57%.

### Slide: CWE-416: evolução até a melhor configuração (~1 min)
**No TCC:** Seção 3.4.3 (p. 56-58), Tabela 8 (p. 56), Figura 10 (p. 57), Seção 3.4.5 (p. 60) e Seção 3.4.7 (p. 68).
> "O que variou entre as sementes foi o ruído: o número de falsos positivos no conjunto de teste (84 a 320 ocorrências) [...]" (Seção 3.4.3, p. 57)
> "A combinação do parâmetro `pairs` com os mecanismos `guard` e `project_apis` alterou o *recall* sem direção definida [...] porém às custas de um aumento severo de ruído (619 a 799 falsos positivos; 25,6 a 47,3 alertas por KLOC no mundo real)" (Seção 3.4.3, p. 57)
> "uma rodada dedicada isolou o `project_apis` como causa." (Seção 3.4.5, p. 60)
> "`pairs` + `guard` [...] 12–216" (Tabela 8, p. 56)
> "o ganho em número de sementes com aprovação (de uma para duas de cinco) é modesto, e o total de dobras aprovadas foi o mesmo nas duas configurações (duas)" (Seção 3.4.3, p. 57-58)
> "a dobra efetivamente aprovada em cada uma dessas duas sementes obteve 57,14% de *recall* [...], acompanhado de uma taxa de alerta no mundo real de apenas 0,03 a 0,04 alertas por KLOC [...]; as demais dobras, com *recall* mais alto, foram justamente as que geraram ruído excessivo e não foram aprovadas." (Seção 3.4.3, p. 57)
> "`pairs` [...] 77,6%–97,8% [...] 84–320 [...] 1 de 5 [...] `pairs` + `guard` + `project_apis` [...] 80,3%–97,1% [...] 619–799 [...] 0 de 2 [...] `pairs` + `guard` [...] 89,2%–100% [...] 12–216 [...] 2 de 5" (Tabela 8, p. 56)
> "A configuração `pairs` sem o `guard` também aprova duas de 25 dobras, o que indica que, nestes registros, o `guard` não aumentou o número de aprovações." (Seção 3.4.7, p. 68)

**Fala sugerida:**
- A configuração `pairs` já tinha recall alto, mas de 84 a 320 falsos positivos.
- Somar `guard` e `project_apis` não mudou o recall de forma consistente e levou os falsos positivos para 600 a 800. Uma rodada dedicada isolou o `project_apis` como causa.
- Só com o `guard`, os falsos positivos caíram para 12 a 216, mas o total de dobras aprovadas empatou com a configuração sem ele.
- A dobra aprovada teve 57% de recall e 0,03 a 0,04 alerta por mil linhas: passou por ser a mais silenciosa.

### Slide: CWE-416: falsos positivos por configuração (~20s)
**No TCC:** Seção 3.4.3, Figura 10 (p. 57).
> "Falsos positivos no conjunto de teste, por semente (soma das cinco dobras; escala logarítmica)" (Figura 10, p. 57)
> "porém às custas de um aumento severo de ruído (619 a 799 falsos positivos; 25,6 a 47,3 alertas por KLOC no mundo real), não resultando em nenhuma dobra aprovada." (Seção 3.4.3, p. 57)
> "semente com dobra aprovada" (Figura 10, p. 57)

**Fala sugerida:**
- O mesmo em gráfico, em escala logarítmica: o `project_apis` empurra os falsos positivos para centenas, e os círculos cheios são as sementes com dobra aprovada.

### Slide: CWE-416: a regra aprovada supera a tradicional no Juliet (~1,5 min)
**No TCC:** Seção 3.4.6 (p. 64-66), Tabela 11 (p. 65) e Seção 4.1 (p. 73).
> "*recall* de 52,2% contra 17,4% e precisão de 100% contra 66,7% (F1 de 0,69 contra 0,276)" (Seção 4.1, p. 73)
> "Pacote `r/c` inteiro [...] 29,0%" (Tabela 11, p. 65)
> "A comparação que corresponde ao que o *framework* efetivamente entrega é a da regra aprovada: avaliada sobre o mesmo conjunto que a regra tradicional, ela detecta 52,2% dos casos do CWE-416 (72 de 138) sem nenhum falso positivo, com F1 de 0,69 contra 0,276." (Seção 3.4.6, p. 65)
> "o teste de McNemar exato sobre esses pares discordantes dá p ≈ 6 × 10⁻⁸ (contra o pacote `r/c` inteiro, 64 contra 32 e p ≈ 0,001)." (Seção 3.4.6, p. 66)
> "por isso a Tabela 11 traz também a regra aprovada, medida, como a tradicional, sobre o conjunto inteiro." (Seção 3.4.6, p. 66)
> "Regra tradicional isolada* [...] 17,4% [...] 66,7% [...] 0,276 [...] Pacote `r/c` inteiro [...] 29,0% [...] 36,0% [...] 0,321 [...] Melhor regra sintetizada (média por semente) [...] 89,2%–100% [...] 56,1%–92,4% [...] 0,72–0,91 [...] Regra aprovada pelo *gate* [...] 52,2% [...] 100% [...] 0,69" (Tabela 11, p. 65)
> "`c.lang.security.function-use-after-free`, para o CWE-416" (Seção 3.4.6, p. 64)
> "Nos mesmos 138 casos, a regra aprovada detecta 64 que a regra tradicional não detecta, e a tradicional detecta 16 que a aprovada não detecta" (Seção 3.4.6, p. 66)
> "Esses valores, porém, são médias que incluem regras reprovadas pelo *gate*." (Seção 3.4.6, p. 65)
> "O pacote foi baixado do registro em 29 de novembro de 2026 e avaliado com o SemGrep 1.178.0" (Seção 3.4.6, p. 64)

**Fala sugerida:**
- Este é o resultado central.
- A regra tradicional do SemGrep para uso após liberação tem recall de 17,4%; o pacote `r/c` inteiro, 29%. Com precisão de 66,7% e 36%, e F1 de 0,276 e 0,321.
- As regras sintetizadas, na média por semente, vão de 89,2 a 100% de recall, mas essas médias incluem regras reprovadas.
- A regra que o gate aprovou, no mesmo conjunto de 138 casos, pega 52,2% sem nenhum falso positivo, com F1 de 0,69.
- O teste de McNemar, que compara os casos que só uma das regras detecta, dá p da ordem de 10 a menos 8 contra a regra isolada e 0,001 contra o pacote.
- Por que 52,2% e não os 57% da dobra? Porque aqui a medida é no conjunto inteiro, o mesmo da regra tradicional. Explico isso no próximo slide.
*(Pausa curta: 52% sem falso positivo, contra 17%.)*

### Slide: Regra tradicional e regras sintetizadas (~30s)
**No TCC:** Seção 3.4.6 (p. 64-65), Tabela 11 e Figura 12 (p. 65) e Seção 4.1 (p. 73).
> "Em cada painel, a barra escura é a linha de base tradicional (no CWE-416, a regra isolada; no CWE-415, o pacote `r/c` inteiro); a faixa clara vai do menor ao maior valor da melhor configuração sintetizada entre as cinco sementes, e cada círculo é uma semente; o losango é a regra aprovada do CWE-416, avaliada sobre o mesmo conjunto que a tradicional." (Seção 3.4.6, p. 64)
> "a regra aprovada, avaliada sobre o mesmo conjunto que a regra tradicional, a supera nas duas medidas da pergunta" (Seção 4.1, p. 73)
> "Regra tradicional isolada* [...] 17,4% [...] 66,7% [...] 0,276" (Tabela 11, p. 65)
> "Pacote `r/c` inteiro [...] 28,7% [...] 50,0% [...] 0,364 [...] Melhor regra sintetizada (média por semente) [...] 43,3%–76,3% [...] 41,6%–59,7% [...] 0,50–0,63" (Tabela 11, p. 65)
> "o F1 é calculado a partir do *recall* e da precisão médios e aparece multiplicado por 100 para compartilhar a escala." (Seção 3.4.6, p. 64)
> "Melhor regra sintetizada (média por semente) [...] 89,2%–100% [...] 56,1%–92,4% [...] 0,72–0,91 [...] Regra aprovada pelo *gate* [...] 52,2% [...] 100% [...] 0,69" (Tabela 11, p. 65)

**Fala sugerida:**
- Em gráfico, nos dois CWEs: a barra escura é a tradicional, a faixa vai da pior à melhor semente, e o losango é a regra aprovada do 416, acima da tradicional em recall e precisão.

### Slide: A comparação, com as ressalvas (~1,2 min)
**No TCC:** Seção 3.4.6 (p. 64-66), Tabela 11 (p. 65), Seção 3.4.7 (p. 68) e Seção 4.1 (p. 73-74).
> "Como o conjunto inteiro inclui as variantes de treino de cada regra aprovada, vale notar que, no teste isolado da própria dobra, três delas detectaram 57,1% dos casos e uma 30,8%, todas sem falso positivo." (Seção 3.4.6, p. 66)
> "O *framework* chegou a essa regra em 4 das 50 dobras dessas duas configurações." (Seção 4.1, p. 73)
> "ela detecta exatamente os mesmos casos que uma regra escrita à mão que casa apenas desreferências do ponteiro liberado" (Seção 3.4.6, p. 66)
> "O valor demonstrado é, portanto, o de chegar automaticamente, a partir de exemplos e sem intervenção humana, a uma regra que um especialista escreve em poucas linhas [...]" (Seção 4.1, p. 73)
> "A comparação mede apenas o desempenho no Juliet, e não o ruído em código real exigido pelo *gate*" (Seção 3.4.6, p. 66)
> "no CWE-415, que nunca foi aprovado, apoiada apenas pelas médias por semente, e apenas quanto a *recall* e F1-Score" (Seção 4.1, p. 74)
> "detectam exatamente os mesmos 72 dos 138 casos do Juliet (52,2%), sem falso positivo, o mesmo conjunto de uma regra escrita à mão que casa apenas desreferências do ponteiro liberado" (Seção 4.1, p. 73)
> "o menor valor de *recall* obtido pela configuração sintetizada (43,3%, CWE-415) ainda supera o do pacote `r/c` inteiro para o mesmo CWE (28,7%; a regra `double-free` isolada detecta 4,4%)" (Seção 3.4.6, p. 64-65)
> "Pacote `r/c` inteiro [...] 28,7% [...] 50,0% [...] Melhor regra sintetizada (média por semente) [...] 43,3%–76,3% [...] 41,6%–59,7%" (Tabela 11, p. 65)

**Fala sugerida:**
- Agora as ressalvas, que estão no texto.
- O conjunto inteiro inclui as variantes de treino de cada regra. No teste isolado da própria dobra, três regras tiveram 57,1% e uma 30,8%, sem falso positivo.
- O processo chegou à regra em só 4 de 50 dobras.
- E ela detecta os mesmos casos de uma regra de desreferência escrita à mão: o valor está em chegar a ela sem intervenção humana. São os mesmos 72 casos.
- A comparação mede só o Juliet, não o ruído em código real.
- No CWE-415, sem regra aprovada, as médias superam o pacote em recall e em F1, mas a precisão não supera em todas as sementes.

### Slide: A lição metodológica das repetições (~1,1 min)
**No TCC:** Seção 3.4.4 (p. 58-59), Figura 11 (p. 58) e Seção 3.4.7, Tabela 13 (p. 68-69).
> "suas duas sementes originais apresentaram *recall* de 63,8% e 64,8%, valores próximos entre si que, isoladamente, sugeririam um resultado estável em torno de 64%." (Seção 3.4.4, p. 58)
> "A extensão para cinco sementes revelou uma realidade distinta: 63,8%, 64,8%, 47,3%, 43,3% e 76,3%, uma amplitude de 33 pontos percentuais" (Seção 3.4.4, p. 58)
> "um resultado obtido com poucas repetições pode enganar" (Seção 3.4.4, p. 58)
> "A causa dessa variação, porém, não é a semente em si. [...] o que varia muito é a dobra individual, que testa poucas variantes de fluxo cada uma, e o próprio caminho da geração." (Seção 3.4.4, p. 58)
> "por soma de quadrados hierárquica nos níveis CWE, configuração, execução e dobra (478 dobras com regra, modelos locais)" (Seção 3.4.7, p. 68-69)
> "as duas sementes aprovadas da configuração `pairs` + `guard` do CWE-416 mantiveram ao menos uma dobra aprovada, mas não as mesmas dobras, e a primeira semente da configuração `pairs` passou de duas dobras aprovadas para nenhuma: o retorno do *gate* enviado ao corretor não é determinístico" (Seção 3.4.4, p. 59)
> "a variação entre repetições da mesma configuração foi, em diversos casos, comparável ao efeito de mecanismos experimentais isolados" (Seção 3.4.4, p. 58)
> "*Recall* por semente: CWE-415 frente ao piso do *gate* e à regra tradicional" (Figura 11, p. 58)
> "Barras: *recall* médio das cinco dobras de cada semente." (Figura 11, p. 58)
> "mínimo do *gate* (50%) [...] pacote `r/c` (28,7%)" (Figura 11, p. 58)

**Fala sugerida:**
- No gráfico, o recall médio de cada semente no CWE-415. As duas primeiras deram 63,8% e 64,8%. Pareciam estáveis. Com cinco, a amplitude foi de 33 pontos.
- Com poucas repetições, um resultado engana. A variação pode ser do tamanho do efeito de um mecanismo.
- A decomposição de variância, nas 478 dobras com regra, atribui a variação à dobra, que testa poucas variantes, e ao caminho da geração, porque o retorno do gate ao corretor varia entre execuções; não à semente em si.
- No CWE-416, reexecutadas com a mesma semente, as aprovações mudaram de dobra; em `pairs`, a semente 1 caiu de duas para nenhuma.

### Slide: Modo de exemplos `graph` (~45s)
**No TCC:** Seção 3.2.4 (p. 47-49) e Seção 3.4.5, item (v), Tabela 9 (p. 60-61).
> "testar se seus achados, por identificarem precisamente as duas linhas de código envolvidas em cada ocorrência (a liberação e o uso posterior), constituiriam exemplos de treinamento de maior qualidade para o gerador [...]" (Seção 3.2.4, p. 47)
> "Substituir os achados do detector pelos achados do analisador de grafos como exemplo (`example_mode=graph`) tornou a regra do CWE-416 mais abrangente, não mais silenciosa: o *recall* subiu, mas a precisão caiu e os falsos positivos e o ruído no código real aumentaram" (Seção 3.4.5, p. 60)
> "*Recall* [...] 71,6% [...] 91,6% [...] Precisão [...] 89,4% [...] 69,8%" (Tabela 9, p. 61)
> "informa ao modelo *onde* está o defeito, mas não *o que* a regra deve excluir: a própria linha de liberação, sendo também um uso do ponteiro segundo a definição do padrão de sumidouro da regra, acaba capturada pela regra gerada" (Seção 3.4.5, p. 60)
> "Efeito de `example_mode=graph` sobre a combinação D no CWE-416" (Tabela 9, p. 61)
> "Falsos positivos (Juliet, média por dobra) [...] 9,0 [...] 29,4 [...] Alertas/KLOC (mundo real) [...] 2,53 [...] 4,76" (Tabela 9, p. 61)

**Fala sugerida:**
- O grafo aponta as duas linhas exatas do defeito.
- Com ele, o recall do CWE-416 subiu de 72% para 92%, mas a precisão caiu de 89% para 70%, e o ruído quase dobrou. Os falsos positivos por dobra foram de 9 para 29,4.
- O achado diz onde está o defeito, mas não ensina a excluir a própria linha da liberação: a regra ficou mais abrangente, não mais silenciosa.

### Slide: Por que os outros CWEs não passaram (~1,3 min)
**No TCC:** Seção 2.2.1.7 (p. 25), Seção 3.3.2 (p. 53), Seção 3.4.1 (p. 55), Seção 3.4.5, itens (iv) a (vi) (p. 59-63), Seção 3.4.8 (p. 69-72) e Seção 4.1 (p. 74).
> "O **limite da linguagem de padrões** é de expressividade e responde à pergunta: é possível *escrever* a condição que define a vulnerabilidade?" (Seção 2.2.1.7, p. 25)
> "O **limite do motor de *taint*** é de capacidade de análise e responde a outra pergunta: dada uma regra que descreve a condição, o motor consegue *calculá-la*?" (Seção 2.2.1.7, p. 25)
> "atinge um *recall* de aproximadamente 31% sem falsos positivos nos primeiros 120 pares de arquivos do Juliet" (Seção 3.3.2, p. 53)
> "Com a opção `true`, a regra marca todos os `free`: *recall* de 83,8% [...], 636 falsos positivos e 6,42 alertas por KLOC, da mesma ordem do ruído mediano de 6,7 das regras sintetizadas." (Seção 3.4.8, p. 70)
> "`by-side-effect: only` [...] 41,9% [...] 95,0%" (Tabela 14, p. 70)
> "o motor de *taint* não parte de uma declaração sem valor (CWE-457) e analisa uma função por vez, o que mantém em 41,9% o *recall* da regra precisa do CWE-415 [...]; e a linguagem de padrões não expressa uma condição de vivacidade sobre todos os caminhos (CWE-401) nem a ausência de teste ao longo de um caminho (CWE-476)" (Seção 4.1, p. 74)
> "o texto de documentação fornecido ao modelo descreve apenas `by-side-effect: true`" (Seção 3.4.8, p. 71)

**Fala sugerida:**
- Separo dois tipos de limite do SemGrep: o da linguagem, se dá para escrever a condição, e o do motor, se ele consegue calcular o que foi escrito.
- No CWE-457, o motor taint não parte de uma variável declarada sem valor, e uma regra de busca escrita à mão chega a uns 31%.
- No CWE-415, as regras geradas usam `true`. A mesma regra escrita à mão com `true` marca todo `free`: 83,8% de recall, mas 6,42 alertas por mil linhas, da ordem dos 6,7 das sintetizadas. Com `only`, a condição dá para escrever e a precisão vai a 95%, mas o recall cai para 41,9%, porque o motor só enxerga uma função por vez. E a documentação dada ao gerador só mostrava o `true`.
- No 401 e no 476, a condição é sobre caminhos: liberar em todos até a saída, ou testar o nulo antes do uso. Esses dois são limites da linguagem.

### Slide: Um argumento, não uma prova (~1 min)
**No TCC:** Seção 3.4.5, item (vi) (p. 61-63).
> "O fato de essas causas se manterem idênticas através de métodos tão distintos quanto um modelo de 30 bilhões de parâmetros orientado pelos achados do grafo, um gerador determinístico por síntese de padrões e um programa que compila a lógica do grafo diretamente em uma regra fixa [...] é o principal indício deste trabalho de que o limite não está na busca, mas no destino dela: toda tentativa testada escreve uma regra SemGrep [...]" (Seção 3.4.5, p. 63)
> "O próprio CWE-415 recomenda essa cautela: ele também foi atribuído, de início, a um limite da linguagem de padrões, e uma opção documentada do SemGrep (`by-side-effect: only`) mostrou que a condição era expressável" (Seção 3.4.5, p. 63)
> "Essa é a leitura mais provável para o CWE-401 e o CWE-476, mas é um argumento apoiado em tentativas que falharam, e não uma prova de que nenhuma regra SemGrep satisfaz o *gate*." (Seção 3.4.5, p. 63)
> "ao compilar diretamente a lógica do analisador de grafos em uma regra SemGrep fixa (sem nenhum modelo de linguagem envolvido, apenas um padrão de *taint* com uma exclusão por `not_inside`)" (Seção 3.4.5, p. 61)
> "no CWE-401 duas dobras chegaram a 61% e 65% de *recall* com ruído baixo no código real e reprovaram pelos falsos positivos no Juliet" (Seção 3.4.5, p. 63)

**Fala sugerida:**
- Três métodos de busca falharam pela mesma causa em cada CWE: o LLM; um gerador determinístico, que combina padrões dos achados do grafo; e uma regra compilada direto do grafo.
- O que eles têm em comum é o destino, uma regra SemGrep. Por isso o limite parece estar no destino, a linguagem e o motor do SemGrep, e não na busca.
- Mas é um argumento apoiado em tentativas que falharam, e o CWE-415 recomenda cautela: atribuí de início à linguagem, e a condição era expressável.
- No CWE-401, duas dobras chegaram a 61% e 65% com ruído baixo, mas reprovaram por falsos positivos no Juliet.
- Por isso falo em causa provável, e não em prova.

---

## 8. Custo, ameaças e conclusão

### Slide: Custo em *tokens* e tempo (~1 min)
**No TCC:** Seção 3.4.9 e Tabela 15 (p. 72) e Seção 4.1 (p. 73).
> "Uma execução consome da ordem de 15 a 20 mil *tokens*, dos quais de 83% a 88% são de entrada, porque cada correção reenvia a documentação do SemGrep, o *template*, a regra anterior e o retorno do *gate*." (Seção 3.4.9, p. 72)
> "Como a combinação D aprovou 4 das 261 execuções do CWE-416, cada regra aprovada custou cerca de 1,2 milhão de *tokens* e, ao ritmo medido de 126 segundos por mil *tokens* de saída, cerca de 6,5 horas de processamento na máquina local." (Seção 3.4.9, p. 72)
> "As quatro regras aprovadas, em duas configurações e duas sementes, têm texto diferente, mas detectam exatamente os mesmos 72 dos 138 casos do Juliet (52,2%) [...]" (Seção 4.1, p. 73)
> "Esse custo é pago uma vez por regra: uma vez obtida, a regra aprovada é executada pelo SemGrep sem nenhuma chamada a modelo [...]" (Seção 3.4.9, p. 72)
> "C, todos [...] 190 [...] 14.688 [...] 93 [...] sem aprovação [...] D, CWE-416 [...] 261 [...] 18.143 [...] 126 [...] 1.183.835 [...] D, todos [...] 409 [...] 17.048 [...] 131 [...] 1.743.173 [...] E, CWE-416 [...] 60 [...] 22.545 [...] 118 [...] sem aprovação [...] F, CWE-416 [...] 15 [...] 11.526 [...] 54 [...] sem aprovação" (Tabela 15, p. 72)
> "Os *tokens* de entrada das execuções locais anteriores à instrumentação são estimados a partir do tamanho do *prompt* em caracteres [...]; essa estimativa cobre cerca de metade das células da Tabela 15." (Seção 3.4.9, p. 72)

**Fala sugerida:**
- Cada execução usa de 15 a 20 mil tokens, de 83% a 88% de entrada, porque cada correção reenvia a documentação do SemGrep, o template, a regra anterior e o retorno do gate.
- Na combinação D, no CWE-416, foram 4 aprovações em 261 execuções: cerca de 1,2 milhão de tokens e 6,5 horas por aprovação. E as quatro são a mesma regra em comportamento: o processo chegou a uma única regra distinta. As combinações C, E e F não tiveram aprovação.
- Esse custo é pago uma vez: depois, a regra roda no SemGrep sem LLM. Parte dos tokens de entrada é estimada; a estimativa cobre cerca de metade das células da tabela.

### Slide: Ameaças à validade (~1,3 min)
**No TCC:** Seção 4.3 (p. 76-77), Seção 3.2.4 (p. 48-49), Seção 3.4.4 (p. 59) e Seção 2.2.4.4 (p. 33).
> "As configurações tratadas como as melhores de cada CWE foram escolhidas depois de examinar os resultados, inclusive os do lado de teste, de mais de cem execuções, sem um conjunto de validação separado e sem correção para comparações múltiplas." (Seção 4.3, p. 76)
> "os limiares do *gate* [...] foram fixados pelo autor, sem calibração formal, e o critério de código real foi introduzido durante o trabalho, depois da primeira regra aprovada" (Seção 4.3, p. 76)
> "como a variante funcional influencia a detecção [...], o desempenho de teste pode ser otimista em relação a casos de um tipo de dado nunca visto." (Seção 4.3, p. 77)
> "Os resultados das regras vêm de um único analisador (SemGrep *Community*), de um único repositório de negativos (*git/git*) [...]. No único teste com defeitos reais, duas regras sintetizadas do CWE-416, anteriores às regras aprovadas, não apontaram as correções melhor do que o acaso [...]; com 16 *commits*, o teste não tem poder para uma conclusão firme, e as regras aprovadas não foram avaliadas nele" (Seção 4.3, p. 77)
> "O que se reproduz, portanto, é “a semente tem alguma dobra aprovada”, e não “esta dobra é aprovada”." (Seção 3.4.4, p. 59)
> "A extensão para cinco sementes atenua esse viés, e é possível separar o que foi observado antes e depois da escolha" (Seção 4.3, p. 76)
> "Esse critério não verifica se o alerta aponta a linha exata do defeito" (Seção 2.2.4.4, p. 33)
> "mas não por variante funcional (o tipo de dado do caso, como `char`, `wchar_t` ou `struct`), que aparece dos dois lados" (Seção 4.3, p. 77)
> "foi feito um teste complementar com *commits* de correção do próprio *git/git*." (Seção 3.2.4, p. 48)

**Fala sugerida:**
- Escolhi a melhor configuração depois de ver os resultados; as sementes posteriores confirmam só em parte. Não havia conjunto de validação nem correção para comparações múltiplas.
- Os limiares do gate foram fixados por mim, sem calibração, e uma regra chegou a ser aprovada antes de o critério de código real existir.
- A métrica conta acerto em qualquer linha da função vulnerável, e não na linha do defeito.
- A variante funcional aparece em treino e teste, o que pode deixar o teste otimista.
- As regras só foram medidas no Juliet e em um repositório de negativos. Fiz um teste pequeno com 16 commits de correção do git/git: duas regras anteriores às aprovadas não foram melhores do que o acaso, e as aprovadas não foram testadas em bugs reais.
- E o que se reproduz é "a semente tem alguma dobra aprovada", não "esta dobra é aprovada".

### Slide: Avaliação do objetivo geral e da hipótese (~1 min)
**No TCC:** Seção 4.1 (p. 73-74).
> "sim, para o CWE-416, único em que alguma dobra foi aprovada pelo *gate*" (Seção 4.1, p. 73)
> "O Objetivo Geral (Seção 1.3.1), generalizar essa superioridade a, no mínimo, cinco categorias de CWE, não foi plenamente alcançado [...]" (Seção 4.1, p. 73)
> "não refutada no CWE-416 quanto ao artefato, pois a regra aprovada supera a tradicional isolada em *recall* [...] e em precisão, mas não sustentada quanto à consistência do processo, que chegou a essa regra em 4 de 50 dobras" (Seção 4.1, p. 74)
> "no CWE-415, que nunca foi aprovado, apoiada apenas pelas médias por semente, e apenas quanto a *recall* e F1-Score; e não testada quanto à identificação de *corner-cases*, que também fazia parte de sua formulação." (Seção 4.1, p. 74)
> "refutada em sua formulação ampla, generalizada a todas as categorias previstas" (Seção 4.1, p. 74)
> "pois a regra aprovada supera a tradicional isolada em *recall* (p < 0,001 no teste de McNemar exato) e em precisão" (Seção 4.1, p. 74)

**Fala sugerida:**
- Voltando ao objetivo geral e à hipótese.
- O objetivo geral, cinco CWEs, não foi plenamente alcançado: só o 416 teve regra aprovada.
- Na formulação ampla, a hipótese foi refutada. Na primeira parte, separo artefato e processo: a regra aprovada supera a tradicional isolada em recall, com significância no McNemar, e também em precisão, mas o processo chegou a ela em 4 de 50 dobras, então a consistência não se sustenta. No 415, só as médias de recall e F1 superam.
- A segunda parte, os corner-cases, não foi testada. Em vez disso, delimitei limites da ferramenta.

### Slide: Conclusão (~1,1 min)
**No TCC:** Seção 4.1 (p. 73-74), Seção 4.2 (p. 74-76) e Seção 4.4 (p. 78-79).
> "Dos três Objetivos Específicos (Seção 1.3.2), nenhum foi plenamente alcançado. [...] em vez de *corner-cases* superados pela síntese, o que se delimitou foram limites da própria ferramenta que nenhuma das regras testadas superou. [...] o modelo de 4 bilhões de parâmetros executa o *framework* por completo, mas toda dobra aprovada veio da combinação D, de 30 bilhões [...]; o segundo (comparação quantitativa com analisadores tradicionais) foi parcialmente alcançado, restrito às duas categorias de CWE [...]" (Seção 4.1, p. 73-74)
> "Contribui-se ainda com um diagnóstico que distingue [...] um limite de **busca** de um limite de **linguagem-alvo**" (Seção 4.2, p. 75)
> "a variação entre repetições da mesma configuração pode ser comparável, em casos específicos, ao efeito de mecanismos experimentais isolados" (Seção 4.2, p. 75)
> "o *pipeline* completo e executável (gerador, corretor, *gate* determinístico e protocolo de validação cruzada), capaz de operar inteiramente em *hardware* de consumo com modelos de linguagem locais de código aberto" (Seção 4.2, p. 75)
> "(i) Validar as configurações já aprovadas sobre múltiplos repositórios de negativos do mundo real, e não apenas o *git/git*" (Seção 4.4, p. 78)
> "testar um motor de análise com sensibilidade a caminho, como o CodeQL ou o Joern" (Seção 4.4, p. 78)
> "restrito às duas categorias de CWE para as quais uma regra tradicional comparável existe no registro público e gratuito do SemGrep." (Seção 4.1, p. 74)
> "medir como o custo em *tokens* cresce com o tamanho do projeto" (Seção 4.4, p. 79)
> "para o CWE-415 (Seção 3.4.8), refazer a síntese com a opção `by-side-effect: only` no texto de documentação e na gramática dadas ao gerador" (Seção 4.4, p. 78)
> "classificar por causa, com rotulagem manual amostral, os alertas do *git/git* de regras aprovadas e reprovadas" (Seção 4.4, p. 78)

**Fala sugerida:**
- Os objetivos específicos foram alcançados em parte: achei limites da ferramenta, não corner-cases; a comparação coube em dois CWEs; e o modelo de 4 bilhões roda tudo, mas as aprovações vieram do de 30. A escalabilidade com o tamanho do projeto não foi medida.
- As contribuições: distinguir um limite da busca, o método que gera a regra, de um limite do destino, a linguagem e o motor do SemGrep; mostrar que poucas repetições enganam; e o pipeline completo, em hardware local.
- Próximos passos: outros repositórios de negativos, motores sensíveis a caminho, como o CodeQL, e refazer a síntese do CWE-415 com a opção `only`. E classificar os alertas do git/git.
- Obrigado.

### Slide: Obrigado! (~10s)
**No slide:** contato e o endereço do repositório com o código, os dados e as medições.
*(Sem fala adicional. Pausa e espera a primeira pergunta.)*

### Slides de reserva (só na arguição)
- **Critérios do gate por dobra** (Tabela 12): para "por que não passou?".
  > "416 [...] Combo D, `template`, `pairs` + `guard` [...] 25 [...] 25 [...] 8 [...] 2 [...] 2 [...] 415 [...] Combo D, `yaml`, `graph` [...] 23 [...] 17 [...] 7 [...] 4 [...] 0 [...] 476 [...] Combo D, `yaml`, `graph` [...] 10 [...] 3 [...] 5 [...] 4 [...] 0 [...] 401 [...] Combo D, `yaml`, `graph` [...] 8 [...] 2 [...] 2 [...] 7 [...] 0 [...] 457 [...] Combo C, `formsearch` [...] 6 [...] 0 [...] 4 [...] 6 [...] 0" (Tabela 12, p. 67)
  > "O *recall* não é o gargalo (25 de 25 dobras com *recall* ≥ 50%); o que falha é conjugar zero falso positivo no Juliet (8 de 25) com ruído de até 0,1 alertas por KLOC (2 de 25)." (Seção 3.4.7, p. 67)
  > "Os critérios são medidos ali no lado de teste, enquanto a aprovação é decidida no treino" (Seção 3.4.7, p. 67)
  - Resposta: no CWE-416, o recall não é o gargalo: as 25 dobras com regra passam nele, mas só 8 têm zero falso positivo e só 2 têm ruído baixo. Nos outros CWEs, nenhuma dobra satisfaz os três critérios. Aqui os critérios são medidos no lado de teste.
- **CWE-415 com `by-side-effect`** (Tabela 14): para "o limite do 415 é mesmo do motor?".
  > "`by-side-effect: true` [...] 83,8% [...] 41,8% [...] 636 [...] 6,42 [...] `by-side-effect: only` [...] 41,9% [...] 95,0% [...] 6 [...] 0,67 [...] `only`, identificadores simples [...] 41,9% [...] 95,0% [...] 6 [...] 0,043 [...] idem, com reatribuições [...] 41,9% [...] 95,0% [...] 6 [...] 0,015" (Tabela 14, p. 70)
  > "os 6 casos de cada uma das 19 variantes de fluxo do Juliet que cabem em uma função (01 a 18 e 31), e nenhum caso das variantes que cruzam funções ou arquivos [...]" (Seção 3.4.8, p. 70)
  > "Essas duas variantes foram escritas depois da leitura dos alertas do *git/git* e estão, portanto, ajustadas a esse repositório" (Seção 3.4.8, p. 71)
  - Resposta: com `true`, a regra marca todo `free`: 83,8% de recall, mas 636 falsos positivos. Com `only`, a precisão vai a 95%, com 6 falsos positivos, mas o recall fica em 41,9%: são as 19 variantes que cabem em uma função, e nenhuma das que cruzam funções. As duas últimas linhas foram ajustadas lendo os alertas do git/git.
- **De onde vem a variação** (Tabela 13): para "como você sabe que a causa é a dobra, e não a semente?".
  > "CWE [...] 0,157 (0,008) [...] 0,087 (0,013) [...] 0,084 (0,008) [...] Configuração [...] 0,530 (0,097) [...] 0,408 (0,119) [...] 0,640 (0,097) [...] Semente (execução) [...] 0,041 (0,159) [...] 0,095 (0,188) [...] 0,053 (0,159) [...] Dobra (resíduo) [...] 0,272 [...] 0,411 [...] 0,223" (Tabela 13, p. 69)
  > "(478 dobras com regra, modelos locais); entre parênteses está o valor esperado ao acaso." (Seção 3.4.7, p. 69)
  > "e a semente, de 4,1% a 9,5%, fica abaixo do esperado ao acaso." (Seção 3.4.7, p. 69)
  - Resposta: em 478 dobras com regra, a semente explica menos que o acaso, de 4,1% a 9,5% da variância; a configuração e a dobra explicam a maior parte.
- **Formato `spec`, execuções iniciais** (Tabela 3): para "por que abandonar o formato JSON?".
  > "C, 0 [...] *recall* 0%, 0 FP [...] *recall* 14,6%, precisão 100%, 0 FP [...] C, 1 [...] *recall* 20%, 6 FP [...] *recall* 56,1%, precisão 79,3%, 6 FP [...] C, 2 [...] *recall* 3%, 0 FP [...] *recall* 7,3%, precisão 100%, 0 FP [...] D, 0 [...] *recall* 0%, 0 FP [...] *recall* 9,8%, precisão 100%, 0 FP" (Tabela 3, p. 46)
  - Resposta: nas execuções iniciais do CWE-416, a melhor tentativa no treino ficou entre 0% e 20% de recall, e no teste entre 7,3% e 56,1%. Ele eliminou os erros de sintaxe, mas os modelos sempre escolheram o modo de busca, nunca o taint, e nenhuma regra atingiu o recall mínimo de treino; por isso foi abandonado em favor do template (TCC, Seção 3.2.3).
- **Diagnóstico final do 401 e do 476** (Tabela 10): para "o que mais foi tentado nesses CWEs?".
  > "CWE-401 [...] Achados do grafo como exemplo (2 sementes) [...] 25,2%; 25,7% [...] Média por semente abaixo do piso de 50% exigido pelo *gate*; as dobras acima dele têm mais de 100 falsos positivos [...] CWE-476 [...] `formsearch` + achados do grafo (2 sementes) [...] 4,2%; 0% [...] Inferior ao já obtido em formato livre (23,9% em média)" (Tabela 10, p. 62)
  - Resposta: no 401, com os achados do grafo, o recall médio ficou em 25,2% e 25,7%, abaixo do piso de 50%, e as dobras acima dele têm mais de 100 falsos positivos. No 476, `formsearch` com o grafo deu 4,2% e 0%, abaixo dos 23,9% do formato livre.
- **Combinações de modelos** (Tabela 4): para "quais modelos foram usados?".
  > "A [...] Qwen2.5-Coder-3B em todos os papéis [...] Q6_K (2,5 GB) [...] B [...] Qwen2.5-Coder-7B [...] IQ4_XS (4,2 GB) [...] C [...] Qwen3-4B-Instruct-2507 [...] Q6_K (3,3 GB) [...] D [...] Qwen3-Coder-30B-A3B (*Mixture-of-Experts*, aproximadamente 3 bilhões de parâmetros ativos por *token*, com *offload* parcial para GPU) [...] IQ4_XS (16,4 GB) [...] E [...] Qwen3-Coder-30B-A3B, sem troca de modelos entre papéis [...] IQ4_XS (16,4 GB) [...] F [...] Phi-4-mini [...] Q6_K (3,2 GB)" (Tabela 4, p. 50)
  > "O detector usou o Qwen2.5-Coder-3B na quantização Q4_K_M." (Seção 3.2.5, p. 49)
  > "As combinações G, H e I, com modelos remotos acessados por API (Groq, Gemini e OpenRouter), foram sondagens isoladas" (Seção 3.2.5, p. 49)
  - Resposta: são seis combinações locais, de A a F, do Qwen2.5-Coder-3B ao Qwen3-Coder-30B-A3B, com o Phi-4-mini na F. O detector é sempre o Qwen2.5-Coder-3B. G, H e I foram sondagens remotas por API.

---

## Roteiro de arguição: perguntas prováveis da banca

Ordem de prioridade. Para cada pergunta, onde está a resposta no TCC e uma resposta oral curta. Postura: ouvir a pergunta inteira, reconhecer a limitação quando ela já está no texto (citando a seção) e não defender o que o próprio TCC relativiza.

1. **"O 52,2% foi medido sobre casos que a regra viu no treino?"**
   - Onde: TCC 3.4.6 (p. 66); slide "A comparação, com as ressalvas".
   - Resposta: "Sim. O conjunto inteiro inclui as variantes de treino, porque é o mesmo conjunto em que a regra tradicional foi medida. No teste isolado de cada dobra, três regras tiveram 57,1% e uma 30,8%, todas sem falso positivo, ainda acima dos 17,4%. Também listo como ameaça que a variante funcional aparece nos dois lados."

2. **"O que há de multi-agente aqui? Não é só um laço de gerar e testar?"**
   - Onde: TCC 3.2.2 (p. 43); slide "Método".
   - Resposta: "O termo vale num sentido restrito, que defino na Seção 3.2.2: papéis distintos, com instruções próprias, trocando artefatos num ciclo com retorno. Não há negociação nem coordenação autônoma, e a ordem é fixa. O projeto previa quatro agentes, e a implementação convergiu para dois papéis de LLM e um gate determinístico."

3. **"Por que comparar só com o pacote `r/c`, e não com CPPCheck, Clang Static Analyzer, Infer ou CodeQL?"**
   - Onde: TCC 1.2 (p. 16), 3.4.6 (p. 64), 4.4 (p. 78).
   - Resposta: "A pergunta de pesquisa compara com o ruleset do próprio SemGrep, porque o mesmo motor isola o efeito da regra. Reconheço que o objetivo específico 2 fala em estado da arte e que uma regra do registro é uma linha de base fraca. Comparar com ferramentas sensíveis a caminho, como CodeQL, está nos trabalhos futuros."

4. **"Por que a regra isolada no CWE-416 e o pacote inteiro no CWE-415?"**
   - Onde: TCC 3.4.6 e Tabela 11 (p. 64-65); slide da comparação.
   - Resposta: "No 415, a regra double-free isolada pega só 4,4%, e quase toda a detecção do pacote vem de outras regras. A Tabela 11 traz as duas leituras para os dois CWEs. No 416, contra o pacote inteiro, são 52,2% contra 29,0%, F1 de 0,69 contra 0,321, com McNemar de p igual a cerca de 0,001."

5. **"A hipótese diz 'consistentemente'. 4 de 50 dobras é consistente?"**
   - Onde: TCC 4.1 (p. 74); slide "Avaliação do objetivo geral e da hipótese".
   - Resposta: "Não é, e digo isso na Seção 4.1. Separo o artefato do processo: a regra aprovada supera a tradicional isolada em recall, com significância no McNemar, e também em precisão, mas o processo chegou a ela em 4 de 50 dobras, então a superioridade consistente não se sustenta."

6. **"Vale o custo? 1,2 milhão de tokens por uma regra que um especialista escreve em poucas linhas."**
   - Onde: TCC 3.4.9 (p. 72), 4.1 (p. 73-74); slide "Custo".
   - Resposta: "No CWE-416, para um especialista, escrever à mão é mais barato, e como as quatro aprovações são a mesma regra, o custo por regra distinta é ainda maior. O valor medido é chegar a ela sem intervenção humana, em hardware local, com custo pago uma vez. Frente ao RepoAudit, que consulta o modelo a cada auditoria, o custo não se repete."

7. **"Há evidência de que as regras encontram bugs reais?"**
   - Onde: TCC 3.2.4 (p. 48-49), 4.3 (p. 77); slide "Ameaças".
   - Resposta: "Não há. No teste com 16 commits de correção do git/git, duas regras anteriores às aprovadas não superaram o acaso, e as aprovadas não foram testadas. Com 16 commits, o teste não tem poder para uma conclusão firme. Validar as regras em outros repositórios reais é o primeiro trabalho futuro."

8. **"Você escolheu a melhor configuração depois de ver o teste. Como confiar?"**
   - Onde: TCC 4.3 (p. 76); slide "Ameaças".
   - Resposta: "É a principal ameaça interna, e separo o antes e o depois da escolha: as cinco sementes de pairs mais guard, inclusive as duas aprovadas, são posteriores à escolha e tiveram o protocolo registrado antes; as sementes 3 a 5 de pairs não aprovaram nada. A taxa de aprovação tende a estar superestimada, e digo isso no texto."

9. **"Os limiares do gate são arbitrários?"**
   - Onde: TCC 4.3 (p. 76).
   - Resposta: "Foram fixados por mim, sem calibração formal, e o critério de código real entrou depois da primeira aprovação; outros limiares mudariam o número de aprovações. Por outro lado, as regras aprovadas respeitam o limite de ruído em 100% de 2000 partições aleatórias do git/git: a folga de ruído é real, a estreita é a do recall."

10. **"Você assume o git/git correto, mas tirou dele 16 commits que corrigem uso após liberação."**
    - Onde: TCC 4.3 (p. 77).
    - Resposta: "O instantâneo é de um commit fixo e é assumido correto como aproximação; como todo alerta conta como ruído, a taxa é um limite superior. Os commits de correção vêm da história do projeto e só serviram para avaliação. Classificar os alertas manualmente está nos trabalhos futuros."

11. **"O recall conta um alerta em qualquer linha da função. Isso não infla regras amplas?"**
    - Onde: TCC 2.2.4.4 (p. 33); slide "Protocolo".
    - Resposta: "Infla, e por isso o recall só vale junto com zero falso positivo e ruído baixo. É a forma usual de avaliar no Juliet. A regra do 415 com by-side-effect true mostra o risco: 83,8% de recall marcando todo free."

12. **"Você diz que duas sementes enganam, mas conclui sobre 401, 476 e 457 com duas."**
    - Onde: TCC 3.4.7 (p. 69), 3.4.4 (p. 59).
    - Resposta: "É justo. Para esses três, a conclusão é estrutural, não numérica: as médias ficam longe do piso, e as dobras acima de 50% têm mais de 100 falsos positivos ou pelo menos 110 alertas por mil linhas. Mais sementes dariam precisão à estimativa, mas dificilmente mudariam o diagnóstico."

13. **"No CWE-401, duas dobras chegaram a 61% e 65% com ruído baixo. É mesmo limite da linguagem?"**
    - Onde: TCC 3.4.5 (vi) (p. 63), 3.4.7 (p. 68); slide "Um argumento, não uma prova".
    - Resposta: "Essas dobras reprovaram por 102 a 113 falsos positivos no Juliet. Por isso trato o limite da linguagem como causa mais provável, não como prova; construções não exploradas poderiam chegar mais perto."

14. **"Por que o CWE-457 seria limite do motor, se o modo de busca evita o taint? E por que só o modelo de 4B?"**
    - Onde: TCC 3.3.2 (p. 53), 3.4.1 (p. 55), Tabela 7 (p. 54).
    - Resposta: "O limite do motor é o taint não partir de uma declaração sem valor. No modo de busca, a regra escrita à mão chegou a cerca de 31%, abaixo do piso, então o formato já nascia abaixo do gate. Não testei o modelo de 30B nesse CWE; é uma lacuna, e o resultado vale para as condições avaliadas."

15. **"O CWE-415 foi atribuído ao motor sem testar a edição Pro nem refazer a síntese com `only`."**
    - Onde: TCC 3.4.8 (p. 71-72), 4.4 (p. 78); slide de reserva.
    - Resposta: "Correto. A atribuição se apoia na documentação e no padrão das variantes perdidas: 100% das que cabem em uma função, 0% das que cruzam funções. Não foi confirmada com a Pro, e o gerador não conhecia a opção. Os dois testes são trabalho futuro."

16. **"Os três métodos derivam do analisador de grafos. São independentes?"**
    - Onde: TCC 3.4.5 (vi) (p. 63); slide "Um argumento, não uma prova".
    - Resposta: "Não totalmente, e por isso chamo de argumento. O que muda é o mecanismo: um LLM, uma busca determinística e uma compilação sem busca. E o CWE-415 mostra que o argumento pode falhar."

17. **"O gate é determinístico, mas a mesma semente aprova dobras diferentes. É reprodutível?"**
    - Onde: TCC 3.4.4 (p. 59), 4.3 (p. 77).
    - Resposta: "O gate decide de forma determinística dada a regra, mas o retorno ao corretor inclui contagens que variam um pouco, e isso muda o caminho da geração. O que se reproduz é a semente ter alguma dobra aprovada. Na reexecução, a semente 1 de pairs caiu de duas para zero, então o empate entre pairs e pairs mais guard é frágil. Arredondar as contagens está nos trabalhos futuros."

18. **"A diferença entre as combinações C e D é o tamanho?"**
    - Onde: TCC 3.2.5 (p. 49); slide "Combinações de modelos".
    - Resposta: "Não dá para afirmar: elas diferem em porte, família, arquitetura e quantização. Concluo só que o 4B executa tudo e que as aprovações vieram do D."

19. **"Qual a diferença para Hou et al., que também geram regras SemGrep?"**
    - Onde: TCC 2.3.2 (p. 36-38), Tabela 2 (p. 41).
    - Resposta: "Hou et al. exigem intervenção humana a cada iteração. Aqui o ciclo é automático, com modelos locais, um gate que mede ruído em código real e validação cruzada com várias sementes, além de um diagnóstico de por que a síntese não converge em quatro CWEs."

20. **"A pergunta fala em recall e precisão, a hipótese em recall e F1, e os corner-cases nunca foram testados."**
    - Onde: TCC 1.2 e 1.3 (p. 16-17), 4.1 (p. 74).
    - Resposta: "Mantive a formulação original de propósito, porque critérios não se ajustam depois do resultado. A regra aprovada supera a regra isolada nas três medidas, com a significância do McNemar medida só no recall, então a diferença de métricas não muda a conclusão no 416. Os corner-cases ficaram não testados, e digo isso explicitamente."

Extra: **"Por que abrir com o Heartbleed, que não é uma das cinco CWEs?"** Resposta: "Ele motiva a classe de erros de memória em C, não uma CWE do escopo."

---

## Apêndice, só usar se a banca perguntar (sem tempo fixo)

Estas entradas não são slides da apresentação principal: servem só como consulta rápida para a arguição. Não precisa decorar um discurso, só saber onde cada número está.

### Trabalhos correlatos
*(O resumo agora está no corpo da apresentação, seção 3; esta é a versão de consulta, com as citações do TCC.)*
**No TCC:** Seção 2.3 "Trabalhos correlatos" (p. 33-42): 2.3.1 KNighter (p. 34-36), 2.3.2 Hou et al. (p. 36-38), 2.3.3 RepoAudit (p. 38-40), 2.3.4 "Síntese comparativa" + Tabela 2 (p. 41).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (2.3.1, p. 35)
> "[...] criaram 41 regras válidas comparadas com as 37 geradas por [...]" (2.3.2, p. 38)
> "O agente reproduziu todos os 21 *bugs* relatados em trabalhos anteriores e encontrou 19 novos, totalizando 40 verdadeiros positivos e 11 falsos positivos, uma precisão de 78,43%" (2.3.3, p. 39)

**Fala sugerida:**
"Se a banca perguntar como isso se compara com a literatura: o KNighter foi pioneiro, gerando checkers para o Clang Static Analyzer a partir de commits, mas 32% dos relatórios de bug dos checkers plausíveis eram falsos positivos. O Hou et al. também sintetiza regras SemGrep e superou o KNighter em número de regras válidas. O RepoAudit é o mais sofisticado, um agente com memória, mas ele reconsulta o LLM a cada auditoria, o que tem custo recorrente. A diferença central do meu trabalho é que o LLM só atua na geração da regra; a execução final no SemGrep não tem custo de inferência nenhum."

### Diagnóstico adicional: por que o gate reprova (Seção 3.4.7)
**No TCC:** Seção 3.4.7 "Diagnóstico adicional: por que o *gate* reprova e de onde vem a variação" (p. 66-69) + Tabela 12 (p. 67) e Tabela 13 (p. 69).
> "Fora do CWE-416, nenhuma dobra satisfaz os três critérios, e cada CWE falha por um motivo distinto." (3.4.7, p. 67)
> "As quatro dobras aprovadas [...] detectam exatamente os mesmos 72 dos 138 casos do Juliet (52,2%) [...]." (3.4.7, p. 68)

**Fala sugerida:** *(só para consulta, se a banca perguntar "por que não passou?")*
- CWE-416: o recall não é o problema (25 de 25 dobras com recall ≥ 50%); o que falha é conjugar zero FP (8 de 25) com ruído ≤ 0,1 alerta/KLOC (2 de 25). As duas dobras que passam são as aprovadas, com o menor recall (57%).
- CWE-415: recall alto em 17 de 23 dobras, mas com ruído mediano de 6,7 alertas/KLOC (67 vezes o limite). A única dobra com recall alto e ruído baixo tem 120 FP no Juliet. E 44 dos 272 casos (16%) são C++ gravado como `.c`: o teto de qualquer regra de C é 83,8%.
- CWE-476: a regra silenciosa não detecta nada; a que detecta tem ruído de pelo menos 110 alertas/KLOC. CWE-401: sete de oito dobras silenciosas, duas com recall de 61 a 65%, mas com 102 a 113 FP. CWE-457: nenhuma dobra chega a 50% de recall.
- O ruído é da regra, não da partição do git/git (98,5 a 99,7% da variância). As quatro dobras aprovadas valem 0,050 a 0,058 alertas/KLOC no repositório inteiro, e o limite vale em 100% de 2000 partições aleatórias de treino.
- As quatro aprovadas são, em comportamento, a mesma regra: os mesmos 72 de 138 casos, os mesmos de uma regra escrita à mão. O `guard` não aumentou as aprovações (o `pairs` sozinho também tem 2 de 25).
- Variância: a configuração explica 53% do recall e 64% do ruído; a semente, de 4,1% a 9,5%. A lição das sementes vale para casos específicos, não como regra geral.

### CWE-415 sob `by-side-effect: only` (Seção 3.4.8)
**No TCC:** Seção 3.4.8 "O CWE-415 sob a opção *by-side-effect: only*" (p. 69-72) + Tabela 14 (p. 70).
> "O que mantém a regra precisa reprovada é o *recall*, de 41,9% (114 dos 272 casos) no conjunto, porque a regra só acompanha o fluxo dentro de uma função" (3.4.8, p. 71)
> "A leitura manual de 30 alertas sorteados entre os 266 não encontrou nenhuma liberação dupla." (3.4.8, p. 70)
> "o texto de documentação fornecido ao modelo descreve apenas `by-side-effect: true`, e a gramática do formato `form` força essa opção na fonte e no desinfetante." (3.4.8, p. 71)

**Fala sugerida:** *(só para consulta, se a banca perguntar "o limite do 415 é mesmo da linguagem?")*
- A explicação inicial era que fonte e sumidouro são o mesmo `free` e o motor casava a ocorrência contra si mesma. A documentação do SemGrep tem a opção `by-side-effect: only`, que evita isso.
- Medi uma regra com `only` e a mesma regra com `true`, que é o estilo das regras geradas. A de `true` marca todos os `free`: recall 83,8%, precisão 41,8%, 636 falsos positivos e 6,42 alertas/KLOC no git/git, da mesma ordem dos 6,7 das regras sintetizadas. A de `only` tem recall 41,9%, precisão 95,0% e 6 falsos positivos.
- Os 41,9% são o que alcança uma regra que só enxerga uma função: 100% das 19 variantes do Juliet que cabem em uma função, e 0% das que cruzam funções ou arquivos, usam ponteiros para ponteiros ou uniões, e dos 44 casos de C++.
- No git/git, a regra com `only` deu 266 alertas, 0,67/KLOC. Mas o ruído é da forma da regra: restrita a identificadores simples, 0,043/KLOC; tratando também reatribuições e passagem por endereço, 0,015/KLOC, sem mudar nada no Juliet. Essas duas versões foram escritas depois de ler os alertas do git, então estão ajustadas a ele.
- Mesmo sem ruído, nenhuma das 25 dobras passa: as duas com recall ≥ 50% têm no treino o falso positivo da variante 17 (um laço que roda uma vez só), e as cinco sem falso positivo têm recall de 33% a 43%.
- Dos 30 alertas sorteados, nenhum é liberação dupla: 12 liberam um campo e depois o objeto, 15 liberam um elemento por iteração de um laço, 3 reatribuem o ponteiro por parâmetro de saída.
- Conclusão: no CWE-415, o limite é misto, e não da linguagem: o motor da edição Community (uma função só) segura o recall da regra precisa; o ruído era da forma da regra. E o gerador não podia achar a opção: o texto de documentação e a gramática do formato `form` só conhecem `by-side-effect: true`.
- Ressalvas: as regras foram escritas depois de conhecidos os resultados, e as duas versões com pouco ruído foram ajustadas lendo os alertas do git/git. Não testei a edição Pro nem refiz a síntese do CWE-415 com a opção no contexto do gerador; ficam como trabalho futuro.

### O analisador de grafos de eventos
**No TCC:** Seção 3.2.4 "O analisador de grafos de eventos: um componente complementar e determinístico" (p. 47-49).
> "o analisador atingiu 134 dos 138 casos de CWE-416 do Juliet Test Suite, sem nenhum falso positivo, e manteve-se abaixo do limite de 0,1 alertas por KLOC em parte dos projetos de código real nunca utilizados em seu desenvolvimento (*tmux* e *SQLite*), embora tenha falhado em outros (no *vim*, uma única função de liberação inferida incorretamente respondeu por 179 dos 234 alertas emitidos [...])." (3.2.4, p. 47)

**Fala sugerida:**
"Esse é um componente que construí à parte, sem nenhum LLM, só para testar se uma abordagem totalmente determinística chegaria ao mesmo critério de qualidade. Ele constrói um grafo de eventos de memória por função e faz busca de alcançabilidade. Sozinho, ele acertou 134 dos 138 casos de CWE-416 do Juliet, sem nenhum falso positivo, e passou no critério de ruído real em projetos como tmux e SQLite, mas falhou no vim, porque inferiu errado uma função de liberação, e no PostgreSQL. Também usei os achados dele como exemplo para o gerador, mas isso é outra história, está no texto. Uma ressalva: o analisador foi desenvolvido vendo os casos do Juliet, então esse resultado não é independente."
- Se perguntarem se ele acha bugs reais: em 16 commits de correção do git/git, ele apontou 2, os dois certos e sem nenhum outro alerta nesses arquivos. Duas regras sintetizadas do CWE-416 apontaram 5 de 16 cada uma, mas isso não é melhor que o acaso, porque 36% das linhas com free() desses arquivos já têm um alerta de cada regra por perto. Recall em bugs reais é baixo nas duas abordagens.

### Formatos de regra e combinações de modelos
**No TCC:** Seção 3.2.3 "Formatos de saída das regras" (p. 45-47) + Seção 3.2.5 "Combinações de modelos avaliadas" (p. 49-50) + Tabela 4 (p. 50) + Seção 3.4.2 "Mecanismo `field_correct`: um ganho real, porém inconsistente" (p. 55-56), para o detalhe do `field_correct`.
> "cinco formatos distintos de saída foram implementados [...]: `yaml` [...] `spec` [...] `template` [...] `form` [...] `formsearch`." (3.2.3, p. 45)
> "a combinação D [...] demonstrou-se necessária para a obtenção dos melhores resultados [...]; a combinação C, baseada em um modelo de 4 bilhões de parâmetros, não foi capaz de reproduzir os ganhos obtidos pelo mecanismo `field_correct`." (3.2.5, p. 49)

**Fala sugerida:**
"Testei cinco formatos de saída, do mais livre (YAML puro) ao mais restrito (formsearch, com gramática formal). E testei seis combinações locais de modelo, de 3 a 30 bilhões de parâmetros, além de três sondagens remotas. O ponto principal: um modelo de 4 bilhões roda localmente, e o ganho do field_correct apareceu no de 30 bilhões, num único caso e com muito ruído."

### Contribuições (Design Science Research)
**No TCC:** Seção 4.2 "Contribuições para a Computação" (p. 74-76), itens 1 a 4.
> "**Constructo**: a caracterização, em formatos de saída de regra progressivamente mais restritos [...]" (4.2, p. 74)
> "**Método**: o mecanismo de correção por campo [...]" (4.2, p. 75)
> "**Modelo**: a demonstração empírica [...] de que a variação entre repetições da mesma configuração pode ser comparável, em casos específicos, ao efeito de mecanismos experimentais isolados, e de que essa variação vem das dobras [...] e do caminho da geração, não da semente em si [...]" (4.2, p. 75)
> "**Instanciação**: o *pipeline* completo e executável [...]" (4.2, p. 75)

**Fala sugerida:**
"Organizei as contribuições nos quatro tipos de artefato do DSR: um constructo (a caracterização dos cinco formatos de regra), um método (a caracterização do field_correct como ganho condicional), um modelo (a evidência de que a variação entre repetições pode ser comparável, em casos específicos, ao efeito de um mecanismo, e de que ela vem das dobras e do caminho da geração, não da semente em si) e uma instanciação (o pipeline completo, que roda em hardware de consumo)."

### Combinações de modelos em detalhe
**No TCC:** Seção 3.2.5 e Tabela 4 (p. 49-50).

**Fala sugerida:** *(se a banca perguntar pelas combinações A a F)*
- Essa é a tabela completa das combinações.

- Todas usam o mesmo modelo pequeno, de 3 bilhões, para a detecção inicial; o que varia entre elas é só o modelo que gera e corrige a regra.

- O detector rodou uma vez sobre o Juliet, e os achados dele foram reutilizados por todas as combinações; no modo `pairs` eles nem são usados. O efeito dessa escolha sobre as regras não foi medido.

- Vai de um modelo de 3 bilhões sozinho, na combinação A, até a combinação D.

- O modelo da combinação D tem 30 bilhões de parâmetros no total, mas é do tipo *Mixture-of-Experts*: a cada token, só uma fração pequena desses parâmetros entra em ação, cerca de 3 bilhões.

- Mesmo assim, ele é mais caro de rodar: 126 segundos por mil tokens de saída, contra 93 da combinação C, e precisa de offload parcial para a GPU por causa da memória.

- A combinação E usa o mesmo modelo da D, mas sem trocar de modelo entre os papéis de gerador e corretor.

- A combinação F troca a família do gerador e do corretor para o Phi-4-mini; o detector continua o mesmo.

- Todas as regras aprovadas vieram da combinação D. C e D diferem em porte, família, arquitetura e quantização, então não atribuo a diferença só ao tamanho.

### Modos de exemplo `findings` e `pairs` em detalhe
**No TCC:** Seção 3.2.2 (p. 42-45) e Seção 3.3.4 (p. 54).

**Fala sugerida:** *(se a banca perguntar pela diferença entre os modos)*
- O modo de exemplos define o que eu mostro para o gerador antes de pedir a regra, tem quatro valores: findings, pairs, graph e none.

- findings é o padrão: o gerador recebe o relatório textual de um detector inicial, um modelo menor, de 3 bilhões de parâmetros, descrevendo em linguagem natural onde ele acha que está o defeito.

- Foi o modo usado nas primeiras rodadas, antes de eu testar qualquer alternativa.

- O problema é que essa descrição é só texto, não aponta as linhas exatas do código envolvidas.

- Em pairs, o gerador recebe, lado a lado, o próprio par de código do Juliet: a versão vulnerável e a versão corrigida do mesmo trecho.

- É o parâmetro da única configuração que conseguimos aprovar pelo gate em validação cruzada com o critério de código real. (Uma regra anterior chegou a ser aprovada numa divisão única, antes de o critério de código real existir.)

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
    - O CWE-415 também cai aqui: a condição pode ser escrita, mas o motor não acompanha o fluxo entre funções, e isso segura o recall da regra precisa.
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
    - É um argumento, não uma prova: o próprio CWE-415 eu tinha atribuído à linguagem, e depois achei uma opção do SemGrep que escrevia a condição, e que o gerador não conhecia.

---

### CWE-415: números da regra com `by-side-effect: only`
**No TCC:** Seção 3.4.8 (p. 69-72).

**Fala sugerida:**
- No CWE-415, o limite é misto, do motor e do que o gerador conhecia, e não da linguagem, e isso eu só confirmei depois, com uma medição adicional.
    - A liberação dupla *pode* ser escrita: o SemGrep tem a opção `by-side-effect: only`, que faz a fonte não contaminar a própria ocorrência. Com ela, uma regra de poucas linhas distingue a primeira liberação da segunda.
    - Medi essa regra: no Juliet, 95% de precisão, mas recall de 41,9%, porque ela só enxerga o que acontece dentro de uma função. No código real do git, essa versão deu 0,67 alerta por KLOC, mas restringindo a regra a identificadores simples e tratando reatribuições cai para 0,015, bem abaixo do limite. O ruído era da regra, não do motor.
    - O que sobra é o recall: a edição Community não vê além de uma função, e por isso a regra fica em 41,9%, abaixo do piso de 50%.
