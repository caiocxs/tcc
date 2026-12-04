# Roteiro de falas: defesa do TCC2 (limite de 30 minutos)

Tempos entre parênteses são estimativas por slide. Lidas a 130 palavras por minuto, as falas somam cerca de 18 minutos; no ritmo de apresentação, mais lento, e com as transições entre os 30 slides, a estimativa fica entre 24 e 26 minutos, com folga para pausas e perguntas rápidas. Cronometre um ensaio completo para confirmar. Os três slides depois do "Obrigado" são de reserva, só para a arguição.

## Capa (~15s)
**No TCC:** folha de rosto (título, autor, orientador).
**No slide:** título completo, nome, instituição, orientador (Prof. Afonso Cesar Lelis Brandão), "São Paulo, 2026".

**Fala sugerida:**
"Boa tarde. Meu nome é Caio Xavier da Silva, e esta é a defesa do meu Trabalho de Conclusão de Curso: análise estática generativa com LLMs, otimizando a detecção de vulnerabilidades no SemGrep via uma abordagem multi-agente."

## Roteiro da apresentação (~10s)
**No TCC:** corresponde ao Sumário.
**No slide:** `\tableofcontents`.

**Fala sugerida:**
"Começo pelo problema e pela pergunta de pesquisa, passo pelas ferramentas, pelos trabalhos relacionados, pelos objetivos e pelo método, e chego aos resultados, que concentram a maior parte do tempo, antes de custo, ameaças e conclusão."

---

## 1. Problema e motivação

### Slide: O problema (~50s)
**No TCC:** Capítulo 1, abertura (p. 11-12).
> "Em 2014, a ausência de uma única verificação de tamanho em uma rotina de manipulação de memória da biblioteca OpenSSL[...] deu origem à vulnerabilidade conhecida como *Heartbleed* (CVE-2014-0160)." (Cap. 1, p. 11)
> "Estima-se que, no momento da divulgação, entre 24% e 55% dos servidores HTTPS do milhão de *sites* mais acessados do mundo estavam vulneráveis." (Cap. 1, p. 11)

**Fala sugerida:**
- Em 2014, a falta de uma única checagem de tamanho no OpenSSL deu origem ao Heartbleed.
- Qualquer pessoa, de fora, conseguia ler pedaços da memória do servidor: senhas, dados pessoais e até chaves criptográficas.
- Entre 24% e 55% dos servidores HTTPS mais acessados ficaram vulneráveis, entre eles o Yahoo e a Receita Federal do Canadá.
- E não é exceção: cerca de 70% das vulnerabilidades com CVE da Microsoft, e das falhas graves do Chromium, são erros de segurança de memória.

### Slide: Duas saídas, dois custos (~45s)
**No TCC:** Seção 1.1 (p. 13-15) e Tabela 1 (p. 12).
> "Pesquisas revelam que menos de 5% das lógicas de detecção utilizadas na indústria são criadas por usuários comuns." (Tabela 1, p. 12)

**Fala sugerida:**
- A análise estática pega esse tipo de erro sem executar o código, mas depende de regras escritas à mão, e menos de 5% das lógicas de detecção da indústria são escritas por usuários comuns.
- A alternativa óbvia seria entregar o código inteiro a um LLM, mas isso custa dezenas de milhões de tokens, dias de processamento, e traz risco de alucinação.
- A proposta fica no meio: o LLM escreve a regra uma vez, e a ferramenta tradicional a executa, sem LLM.

### Slide: Pergunta de pesquisa (~35s)
**No TCC:** Seção 1.2 "Formulação do problema" (p. 16).
> "Um *framework* multi-agente baseado em LLMs é capaz de sintetizar regras para o SemGrep que detectem vulnerabilidades em código C com *recall* e precisão consistentemente superiores aos do *ruleset* tradicional da ferramenta?" (Seção 1.2, p. 16)

**Fala sugerida:**
- A pergunta central é esta [ler o slide].
- O escopo é a linguagem C, o SemGrep como motor, e cinco CWEs de memória: vazamento, liberação dupla, uso após liberação, variável não inicializada e ponteiro nulo.

---

## 2. Ferramentas utilizadas

### Slide: Ferramenta: SemGrep (~50s)
**No TCC:** Seção 2.2.1.6 (p. 21-23) e Seção 1.1 (p. 15).
> "O SemGrep disponibiliza um *ruleset* oficial [...]; neste trabalho, a expressão *ruleset* tradicional designa as regras desse conjunto para a linguagem C, publicadas no registro público do SemGrep como o pacote `r/c`." (Seção 1.1, p. 15)

**Fala sugerida:**
- O SemGrep é um analisador estático de código aberto: a regra é escrita em YAML, e o padrão imita a sintaxe da própria linguagem.
- Ele converte o código numa árvore de sintaxe universal, o que permite o mesmo motor em mais de 30 linguagens.
- A metavariável captura um valor e exige que ele se repita igual; as reticências pulam trechos irrelevantes.
- E ele tem um conjunto público de regras para C, o pacote `r/c`: é a regra tradicional deste trabalho. Só o CWE-416 e o 415 têm regra direta nele.

### Slide: Modo *taint* (~1 min)
**No TCC:** Seção 2.2.1.7 (p. 23-25).
> "A opção `by-side-effect` resolve isso. Quando a fonte casa, a variável indicada por `focus-metavariable` passa a ser considerada contaminada daquele ponto do código em diante [...]" (Seção 2.2.1.7, p. 23)

**Fala sugerida:**
- Uma regra de taint tem três papéis: a fonte, onde o dado fica "contaminado"; o sumidouro, onde usar esse dado é perigoso e o alerta sai; e o desinfetante, onde a contaminação termina.
- Em C, o evento costuma ser um efeito colateral: `free(p)` não produz valor, mas muda o estado de `p`. A opção `by-side-effect` faz a própria variável ficar contaminada dali em diante.
- Ela tem dois valores: com `true`, a própria ocorrência da fonte também conta; com `only`, só as ocorrências seguintes. Guardem essa diferença, porque ela decide o CWE-415.
- No exemplo: `free(p)` é a fonte e `p->campo` é o sumidouro, então sai alerta; com `p = NULL` no meio, não sai.

### Slide: Ferramenta: Juliet Test Suite (~35s)
**No TCC:** Seção 2.2.4.1 (p. 31-32).

**Fala sugerida:**
- O Juliet é uma coleção pública do NIST com milhares de casos sintéticos, rotulados por CWE, cada um em duas versões: a vulnerável e a corrigida.
- Aqui ele tem três papéis: é a fonte de treino e teste, é onde o Gate exige zero falsos positivos, e fornece os exemplos do modo `pairs`.

---

## 3. Trabalhos relacionados

### Slide: Trabalhos relacionados (~1,1 min)
**No TCC:** Seção 2.3 (p. 33-41) e Tabela 2 (p. 41).
> "Dos 37 *checkers* plausíveis, o agente de triagem classificou 90 relatórios como *bug*; após verificação manual, 61 eram verdadeiros positivos, o que corresponde a uma taxa de falsos positivos de 32,2%." (2.3.1, p. 35)

**Fala sugerida:**
- O KNighter gera verificadores para o Clang a partir de commits de correção: achou 92 bugs novos no Linux, mas 32% dos relatórios eram falsos positivos.
- Hou e colegas geram regras para o próprio SemGrep e superaram o KNighter em regras válidas, 41 contra 37, mas com intervenção humana a cada iteração.
- O RepoAudit audita o repositório inteiro com um agente, chega a 78% de precisão, mas consulta o LLM a cada auditoria.
- Aqui o ciclo é automático, roda em modelos locais, mede o ruído em código real, e o LLM só atua para gerar a regra.

---

## 4. Objetivos e método

### Slide: Objetivos (~50s)
**No TCC:** Seções 1.3.1 e 1.3.2 (p. 16-17).
> "Como os critérios de sucesso de um objetivo de pesquisa devem ser definidos antes da execução, e não ajustados depois para se adequar ao resultado [...], o objetivo geral é mantido em sua forma original" (1.3.1, p. 16)

**Fala sugerida:**
- Os objetivos estão no slide exatamente como no texto, porque critérios de sucesso não se ajustam depois do resultado.
- O geral: superioridade consistente em recall e precisão em pelo menos cinco CWEs.
- Os específicos: determinar os corner-cases que a abordagem gerativa supera; avaliar o ganho quantitativo frente às ferramentas tradicionais; e determinar a viabilidade e a escalabilidade com modelos pequenos, em hardware local.

### Slide: Hipótese (~30s)
**No TCC:** Seção 1.3.3 (p. 17).

**Fala sugerida:**
- A hipótese tem duas partes, e vou avaliar cada uma no fim: superioridade consistente nas taxas de detecção, e maior identificação de corner-cases.

### Slide: Método: DSR e "multi-agente" (~1 min)
**No TCC:** Seção 3.1 (p. 42), Seção 3.2.1 (p. 42) e Seção 3.2.2 (p. 42-43).
> "O termo multi-agente, mantido no título, deve ser lido nesse sentido restrito: o sistema é composto de papéis distintos [...] que trocam artefatos [...] em um ciclo com retorno [...]; não há negociação nem coordenação autônoma entre eles, e a ordem das etapas é fixa." (3.2.2, p. 43)

**Fala sugerida:**
- O método é o Design Science Research: construir um artefato e avaliá-lo, com quatro tipos de contribuição, constructo, modelo, método e instanciação.
- O projeto previa quatro agentes LLM. Na implementação, convergiu para dois papéis de LLM, o gerador e o corretor, e um componente determinístico, o Gate.
- Por isso "multi-agente" vale aqui num sentido restrito: são papéis distintos, com instruções próprias, que trocam artefatos num ciclo com retorno. Não há negociação nem coordenação autônoma, e a ordem é fixa.

### Slide: Arquitetura implementada e critério de aprovação (~1 min)
**No TCC:** Seção 3.2.2 (p. 42-45).
> "Uma regra é considerada **aprovada** quando satisfaz, no conjunto de treinamento, os três critérios do *gate* definidos na Seção 3.2.6" (3.2.2, p. 44)

**Fala sugerida:**
- O gerador escreve a regra a partir dos exemplos; o Gate valida, roda o SemGrep e mede; e o corretor recebe o relatório e tenta de novo, até seis vezes. O corretor tendia a repetir a mesma regra, o que motivou o `field_correct`.
- O critério de aprovação é rigoroso de propósito e é decidido no treino, com três condições ao mesmo tempo: recall de pelo menos 50%, zero falsos positivos no Juliet, e no máximo 0,1 alerta por mil linhas no git/git, um projeto real que assumo correto. Essa taxa é o que chamo de ruído.

### Slide: Protocolo de avaliação e métrica (~1 min)
**No TCC:** Seção 2.2.4.4 (p. 32-33) e Seção 3.2.6 (p. 50-51).
> "Esse critério não verifica se o alerta aponta a linha exata do defeito, o que favorece regras amplas [...] o *recall* só é tomado como evidência quando acompanhado de zero falso positivo no Juliet e de ruído baixo em código real" (2.2.4.4, p. 33)

**Fala sugerida:**
- A avaliação é por validação cruzada em cinco dobras, separadas por variante de fluxo do Juliet. Cada dobra é uma síntese completa, com o seu próprio Gate, e cada configuração foi repetida com até cinco sementes.
- Sobre o recall: seguindo a forma usual de avaliar no Juliet, um alerta em qualquer linha da função vulnerável conta como acerto, não só na linha do defeito. Isso favorece regras amplas, e é por isso que o recall sozinho não basta: ele só vale junto com zero falsos positivos e ruído baixo.

### Slide: Arquitetura implementada: fluxo (~20s)
**No TCC:** Seção 3.2.2, Figura 9 (p. 44).

**Fala sugerida:**
- Visualmente: gerador, Gate; aprovada vai para o conjunto final, reprovada volta pelo corretor.

---

## 5. Configurações avaliadas

### Slide: Formatos de saída e combinações de modelo (~1 min)
**No TCC:** Seção 3.2.3 (p. 45-47), Seção 3.2.5 e Tabela 4 (p. 49-50).
> "As combinações C e D diferem não só no número de parâmetros, mas também na família [...], na arquitetura [...] e na quantização, de modo que a diferença entre elas não pode ser atribuída ao porte isoladamente." (3.2.5, p. 49)

**Fala sugerida:**
- O formato de saída é quanto de liberdade o gerador tem: de YAML livre até o formsearch, preso por uma gramática formal.
- A combinação é qual LLM gera e corrige. As duas que importam: a C, um modelo de 4 bilhões de uso geral, e a D, um modelo de 30 bilhões de mistura de especialistas, especializado em código, com uns 3 bilhões ativos por token.
- Um cuidado: C e D diferem em porte, família, arquitetura e quantização. Então eu não atribuo a diferença entre elas só ao tamanho.

### Slide: Modo de exemplos e mecanismos do corretor (~45s)
**No TCC:** Seção 3.2.2 (p. 42-45).

**Fala sugerida:**
- O modo de exemplos é o que o gerador vê antes de escrever: o relatório do detector, que é o padrão; o par vulnerável e corrigido do Juliet; ou os achados de um analisador de grafos que construí, sem LLM. O `pairs` é o da única configuração aprovada.
- E dois mecanismos do corretor: o `guard`, que nunca troca a melhor regra por uma pior, e o `project_apis`, que põe no prompt os nomes das funções de memória do projeto.

### Slide: Modo de exemplos `graph` (~40s)
**No TCC:** Seção 3.2.4 (p. 47-49) e Seção 3.4.5, item (v), Tabela 9 (p. 60-61).

**Fala sugerida:**
- O analisador de grafos aponta as duas linhas exatas do defeito. Parecia o exemplo ideal.
- Com ele, o recall do CWE-416 subiu de 72% para 92%, mas a precisão caiu de 89% para 70%, e o ruído quase dobrou.
- O achado diz onde está o defeito, mas não ensina a excluir a própria linha da liberação: a regra ficou mais abrangente, não mais silenciosa.

---

## 6. Resultados

*(É o bloco mais longo. Fale devagar nos dois slides da comparação.)*

### Slide: Síntese dos resultados por CWE (~1 min)
**No TCC:** Seção 3.4, Tabela 7 (p. 54).

**Fala sugerida:**
- Só o CWE-416 teve regra aprovada pelo Gate, em duas das cinco sementes.
- O CWE-415 teve recall alto, de 43% a 76%, mas nunca junto com ruído baixo. O 401 e o 476 ficaram em torno de 25%, e o 457 em até 5%.
- A coluna de recall é a média das cinco dobras, incluindo as reprovadas. A dobra que de fato passou no Gate teve 57%.
- E o asterisco: com ou sem o `guard`, foram duas dobras aprovadas, com regras de texto diferente e o mesmo comportamento.

### Slide: CWE-416: evolução até a melhor configuração (~1 min)
**No TCC:** Seção 3.4.3 (p. 56-58), Tabela 8 (p. 56) e Figura 10 (p. 57).
> "A combinação do parâmetro `pairs` com os mecanismos `guard` e `project_apis` alterou o *recall* sem direção definida [...] porém às custas de um aumento severo de ruído" (3.4.3, p. 57)

**Fala sugerida:**
- A configuração `pairs` já tinha recall alto, mas de 84 a 320 falsos positivos.
- Somar `guard` e `project_apis` não mudou o recall de forma consistente e levou os falsos positivos para 600 a 800. Uma rodada dedicada mostrou que a causa era o `project_apis`.
- Só com o `guard`, os falsos positivos caíram para 12 a 216, mas o total de dobras aprovadas empatou com a configuração sem ele.
- A dobra aprovada teve 57% de recall e 0,03 alerta por mil linhas: passou por ser a mais silenciosa.

### Slide: CWE-415: a lição metodológica das repetições (~1 min)
**No TCC:** Seção 3.4.4 (p. 58-59) e Figura 11 (p. 58).

**Fala sugerida:**
- No CWE-415, as duas primeiras sementes deram 63,8% e 64,8%. Pareciam estáveis. Com cinco, a amplitude foi de 33 pontos.
- Com poucas repetições, um resultado engana. A causa, olhando as 478 dobras, não é a semente em si: é cada dobra, que testa poucas variantes, e o caminho que a geração toma.
- E isso afeta também o CWE-416: reexecutadas com a mesma semente, as aprovações mudaram de dobra, e na configuração `pairs` a semente 1 caiu de duas dobras aprovadas para nenhuma.

### Slide: CWE-416: a regra aprovada supera a tradicional no Juliet (~1,3 min)
**No TCC:** Seção 3.4.6 (p. 64-66), Tabela 11 (p. 65).
> "A comparação que corresponde ao que o *framework* efetivamente entrega é a da regra aprovada: avaliada sobre o mesmo conjunto que a regra tradicional, ela detecta 52,2% dos casos do CWE-416 (72 de 138) sem nenhum falso positivo, com F1 de 0,69 contra 0,276." (3.4.6)

**Fala sugerida:**
- Este é o resultado central.
- A regra tradicional do SemGrep para uso após liberação tem recall de 17,4%; o pacote tradicional inteiro, 29%.
- A regra que o Gate aprovou, no mesmo conjunto de 138 casos, pega 52,2% sem nenhum falso positivo, com F1 de 0,69.
- Testei se a diferença é real com o teste pareado de McNemar: p da ordem de 10 elevado a menos 8 contra a regra isolada, e 0,001 contra o pacote inteiro.
- A linha de 89% a 100% é a média das dobras, e inclui regras reprovadas: não é o que o sistema entrega.
*(Pausa curta: 52% sem falso positivo, contra 17%.)*

### Slide: A comparação, com as ressalvas (~1,2 min)
**No TCC:** Seção 3.4.6 (p. 64-66) e Seção 3.4.7 (p. 68).

**Fala sugerida:**
- Agora as ressalvas, que estão no texto.
- O 52,2% foi medido no conjunto inteiro, o mesmo da regra tradicional, e ele inclui as variantes de treino de cada regra. No teste isolado da própria dobra, três regras tiveram 57,1% e uma 30,8%, todas sem falso positivo.
- O processo chegou à regra em só 4 de 50 dobras.
- E ela detecta exatamente os mesmos casos que uma regra de desreferência que eu escrevo à mão em poucas linhas. O valor está em chegar a ela automaticamente, não em ir além de um especialista.
- A comparação mede só o Juliet, não o ruído em código real.
- No CWE-415, sem regra aprovada, as médias superam o pacote em recall, mas a precisão não supera em todas as sementes.

### Slide: Por que os outros CWEs não passaram (~1,3 min)
**No TCC:** Seção 2.2.1.7 (p. 25), Seção 3.4.1 (p. 55), Seção 3.4.5, itens (iv) a (vi) (p. 59-63), e Seção 3.4.8 (p. 69-72).

**Fala sugerida:**
- Separo dois tipos de limite do SemGrep: o da linguagem, se dá para escrever a condição, e o do motor, se ele consegue calcular o que foi escrito.
- No CWE-457, o motor taint não parte de uma variável declarada sem valor, e uma regra de busca escrita à mão chega a uns 31%.
- No CWE-415, a condição dá para escrever, com o `by-side-effect: only` do começo. Medi: precisão de 95%, mas recall de 41,9%, porque o motor só enxerga uma função por vez. E o gerador nunca teve como achar essa opção, porque a documentação que eu dava a ele só mostrava a outra.
- No CWE-401, o vazamento é uma condição sobre todos os caminhos até a saída da função, e no 476, a ausência de um teste de nulo ao longo de um caminho.

### Slide: Um argumento, não uma prova (~50s)
**No TCC:** Seção 3.4.5, item (vi) (p. 61-63).

**Fala sugerida:**
- Três métodos diferentes falharam pela mesma causa em cada CWE: o LLM, um gerador determinístico sem LLM, e uma regra compilada direto do grafo. O que eles têm em comum é terminar numa regra SemGrep.
- Mas eles não são totalmente independentes, e o CWE-415 mostra o risco: eu mesmo atribuí de início à linguagem, e a condição era expressável. No 401, duas dobras chegaram a mais de 60% com ruído baixo e só reprovaram por falsos positivos.
- Por isso falo em causa provável, e não em prova.

---

## 7. Custo, ameaças e conclusão

### Slide: Custo em *tokens* e tempo (~50s)
**No TCC:** Seção 3.4.9 e Tabela 15 (p. 72).

**Fala sugerida:**
- Cada execução de síntese usa de 15 a 20 mil tokens, quase tudo de entrada.
- Na combinação D, no CWE-416, foram 4 aprovações em 261 execuções: cerca de 1,2 milhão de tokens e 6,5 horas por aprovação. Como as quatro são a mesma regra em comportamento, por regra distinta são uns 4,7 milhões.
- Esse custo é pago uma vez: depois, a regra roda no SemGrep sem LLM. Metade dos tokens de entrada é estimada; os de saída são exatos.

### Slide: Ameaças à validade (~1,1 min)
**No TCC:** Seção 4.3 (p. 76-77) e Seção 3.2.4 (p. 48-49).

**Fala sugerida:**
- Escolhi a melhor configuração depois de ver os resultados, sem conjunto de validação; as sementes rodadas depois confirmam só em parte.
- Os limiares do Gate foram fixados por mim, sem calibração, e o critério de código real entrou depois da primeira aprovação.
- O recall é por função, e a variante funcional dos casos aparece em treino e teste, o que pode deixar o teste otimista.
- Só usei o Juliet e um repositório de negativos. No teste com 16 commits reais do git/git, duas regras anteriores às aprovadas não superaram o acaso, e as aprovadas não foram testadas em bugs reais.
- E o que se reproduz é "a semente tem alguma dobra aprovada", não "esta dobra é aprovada".

### Slide: Avaliação da hipótese (~1 min)
**No TCC:** Seção 4.1 (p. 73-74).
> "não refutada no CWE-416 quanto ao artefato, pois a regra aprovada supera a tradicional em *recall* e precisão [...], mas não sustentada quanto à consistência do processo, que chegou a essa regra em 4 de 50 dobras" (4.1, p. 74)

**Fala sugerida:**
- Voltando às duas partes da hipótese.
- A generalização a cinco CWEs é refutada: só o 416 passou.
- No 416, separo o artefato do processo. O artefato, a regra aprovada, supera a tradicional em recall e precisão, com significância. Mas a superioridade consistente, que a hipótese pede, não se sustenta: o processo chegou à regra em 4 de 50 dobras.
- No 415, há só a vantagem das médias em recall.
- E os corner-cases não foram testados.

### Slide: Conclusão (~1 min)
**No TCC:** Seção 4.1 (p. 73-74), Seção 4.2 (p. 74-76) e Seção 4.4 (p. 78).
> "Contribui-se ainda com um diagnóstico que distingue [...] um limite de **busca** de um limite de **linguagem-alvo**." (4.2, p. 75)

**Fala sugerida:**
- Os três objetivos específicos foram alcançados em parte: encontrei limites da ferramenta, e não corner-cases superados; a comparação só foi possível em dois CWEs, e contra o ruleset do SemGrep; e o modelo de 4 bilhões roda tudo, mas as aprovações vieram do de 30, sem medir a escalabilidade com o tamanho do projeto.
- As contribuições: distinguir um limite de busca de um limite da linguagem-alvo, mostrar que poucas repetições enganam, e o pipeline completo, em hardware local.
- Próximos passos: outros repositórios de negativos, testar as regras aprovadas em bugs reais, classificar os alertas do git/git e testar motores sensíveis a caminho, como CodeQL e Joern.
- Obrigado.

### Slide: Obrigado! (~10s)
**No slide:** contato e o endereço do repositório com o código, os dados e as medições.
*(Sem fala adicional. Pausa e espera a primeira pergunta.)*

### Slides de reserva (só na arguição)
- **Critérios do gate por dobra** (Tabela 12): para "por que não passou?".
- **CWE-415 com `by-side-effect`** (Tabela 14): para "o limite do 415 é mesmo do motor?".
- **Combinações de modelo** (Tabela 4): para "quais modelos foram usados?".

---

## Roteiro de arguição: perguntas prováveis da banca

Ordem de prioridade. Para cada pergunta, onde está a resposta no TCC e uma resposta oral curta. Postura: ouvir a pergunta inteira, reconhecer a limitação quando ela já está no texto (citando a seção) e não defender o que o próprio TCC relativiza.

1. **"O 52,2% foi medido sobre casos que a regra viu no treino?"**
   - Onde: TCC 3.4.6 (p. 66); slide "A comparação, com as ressalvas".
   - Resposta: "Sim. O conjunto inteiro inclui as variantes de treino, porque é o mesmo conjunto em que a regra tradicional foi medida. No teste isolado de cada dobra, três regras tiveram 57,1% e uma 30,8%, todas sem falso positivo, ainda acima dos 17,4%. Também listo como ameaça que a variante funcional aparece nos dois lados."

2. **"O que há de multi-agente aqui? Não é só um laço de gerar e testar?"**
   - Onde: TCC 3.2.2 (p. 43); slide "Método".
   - Resposta: "O termo vale num sentido restrito, que defino na Seção 3.2.2: papéis distintos, com instruções próprias, trocando artefatos num ciclo com retorno. Não há negociação nem coordenação autônoma, e a ordem é fixa. O projeto previa quatro agentes, e a implementação convergiu para dois papéis de LLM e um gate determinístico."

3. **"Por que comparar só com o pacote `r/c`, e não com cppcheck, Clang Static Analyzer, Infer ou CodeQL?"**
   - Onde: TCC 1.2 (p. 16), 3.4.6 (p. 64), 4.4 (p. 78).
   - Resposta: "A pergunta de pesquisa compara com o ruleset do próprio SemGrep, porque o mesmo motor isola o efeito da regra. Reconheço que o objetivo específico 2 fala em estado da arte e que uma regra do registro é uma linha de base fraca. Comparar com ferramentas sensíveis a caminho, como CodeQL, está nos trabalhos futuros."

4. **"Por que a regra isolada no CWE-416 e o pacote inteiro no CWE-415?"**
   - Onde: TCC 3.4.6 e Tabela 11 (p. 64-65); slide da comparação.
   - Resposta: "No 415, a regra double-free isolada pega só 4,4%, e quase toda a detecção do pacote vem de outras regras. A Tabela 11 traz as duas leituras para os dois CWEs. No 416, contra o pacote inteiro, são 52,2% contra 29,0%, F1 de 0,69 contra 0,321, com McNemar de p igual a cerca de 0,001."

5. **"A hipótese diz 'consistentemente'. 4 de 50 dobras é consistente?"**
   - Onde: TCC 4.1 (p. 74); slide "Avaliação da hipótese".
   - Resposta: "Não é, e digo isso na Seção 4.1. Separo o artefato do processo: a regra aprovada supera a tradicional com significância, mas o processo chegou a ela em 4 de 50 dobras, então a superioridade consistente não se sustenta."

6. **"Vale o custo? 1,2 milhão de tokens por uma regra que um especialista escreve em poucas linhas."**
   - Onde: TCC 3.4.9 (p. 72), 4.1 (p. 73-74); slide "Custo".
   - Resposta: "No CWE-416, para um especialista, escrever à mão é mais barato, e como as quatro aprovações são a mesma regra, o custo por regra distinta é ainda maior. O valor medido é chegar a ela sem intervenção humana, em hardware local, com custo pago uma vez. Frente ao RepoAudit, que consulta o modelo a cada auditoria, o custo não se repete."

7. **"Há evidência de que as regras encontram bugs reais?"**
   - Onde: TCC 3.2.4 (p. 48-49), 4.3 (p. 77); slide "Ameaças".
   - Resposta: "Não há. No teste com 16 commits de correção do git/git, duas regras anteriores às aprovadas não superaram o acaso, e as aprovadas não foram testadas. Com 16 commits, o teste não tem poder para uma conclusão firme. Testar em bugs reais é o primeiro trabalho futuro."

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
    - Resposta: "É justo. Para esses três, a conclusão é estrutural, não numérica: as médias ficam longe do piso, e as dobras acima de 50% têm mais de 100 falsos positivos ou mais de 110 alertas por mil linhas. Mais sementes dariam precisão à estimativa, mas dificilmente mudariam o diagnóstico."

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
    - Onde: TCC 3.2.5 (p. 49); slide "Formatos e combinações".
    - Resposta: "Não dá para afirmar: elas diferem em porte, família, arquitetura e quantização. Concluo só que o 4B executa tudo e que as aprovações vieram do D."

19. **"Qual a diferença para Hou et al., que também geram regras SemGrep?"**
    - Onde: TCC 2.3.2 (p. 36-38), Tabela 2 (p. 41).
    - Resposta: "Hou et al. exigem intervenção humana a cada iteração. Aqui o ciclo é automático, com modelos locais, um gate que mede ruído em código real e validação cruzada com várias sementes, além de um diagnóstico de por que a síntese não converge em quatro CWEs."

20. **"A pergunta fala em recall e precisão, a hipótese em recall e F1, e os corner-cases nunca foram testados."**
    - Onde: TCC 1.2 e 1.3 (p. 16-17), 4.1 (p. 74).
    - Resposta: "Mantive a formulação original de propósito, porque critérios não se ajustam depois do resultado. A regra aprovada supera nas três medidas, então a diferença de métricas não muda a conclusão no 416. Os corner-cases ficaram não testados, e digo isso explicitamente."

Extra: **"Por que abrir com o Heartbleed, que não é uma das cinco CWEs?"** Resposta: "Ele motiva a classe de erros de memória em C, não uma CWE do escopo."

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
> "As quatro dobras aprovadas [...] detectam exatamente os mesmos 72 dos 138 casos do Juliet (52,2%) [...]." (3.4.7, p. 68)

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
"Esse é um componente que construí à parte, sem nenhum LLM, só para testar se uma abordagem totalmente determinística chegaria ao mesmo critério de qualidade. Ele constrói um grafo de eventos de memória por função e faz busca de alcançabilidade. Sozinho, ele acertou 134 dos 138 casos de CWE-416 do Juliet, sem nenhum falso positivo, e passou no critério de ruído real em projetos como tmux e SQLite, mas falhou no vim, porque inferiu errado uma função de liberação, e no PostgreSQL. Também usei os achados dele como exemplo para o gerador, mas isso é outra história, está no texto. Uma ressalva: o analisador foi desenvolvido vendo os casos do Juliet, então esse resultado não é independente."
- Se perguntarem se ele acha bugs reais: em 16 commits de correção do git/git, ele apontou 2, os dois certos e sem nenhum outro alerta nesses arquivos. Duas regras sintetizadas do CWE-416 apontaram 5 de 16 cada uma, mas isso não é melhor que o acaso, porque 36% das linhas com free() desses arquivos já têm um alerta de cada regra por perto. Recall em bugs reais é baixo nas duas abordagens.

### Formatos de regra e combinações de modelo
**No TCC:** Seção 3.2.3 "Formatos de saída das regras" (p. 45-47) + Seção 3.2.5 "Combinações de modelos avaliadas" (p. 49-50) + Tabela 4 (p. 50) + Seção 3.4.2 "Mecanismo `field_correct`: um ganho real, porém inconsistente" (p. 55-56), para o detalhe do `field_correct`.
> "cinco formatos distintos de saída foram implementados [...]: `yaml` [...] `spec` [...] `template` [...] `form` [...] `formsearch`." (3.2.3, p. 45)
> "a combinação D [...] demonstrou-se necessária para a obtenção dos melhores resultados [...]; a combinação C, baseada em um modelo de 4 bilhões de parâmetros, não foi capaz de reproduzir os ganhos obtidos pelo mecanismo `field_correct`." (3.2.5, p. 49)

**Fala sugerida:**
"Testei cinco formatos de saída, do mais livre (YAML puro) ao mais restrito (formsearch, com gramática formal). E testei seis combinações locais de modelo, de 3 a 30 bilhões de parâmetros, além de três sondagens remotas. O ponto principal: um modelo de 4 bilhões roda localmente, e o ganho do field_correct apareceu no de 30 bilhões, num único caso e com muito ruído."

### Contribuições (Design Science Research)
**No TCC:** Seção 4.2 "Contribuições para a Computação" (p. 74-76), itens (1)-(4).
> "(1) **Constructo**: a caracterização, em formatos de saída de regra progressivamente mais restritos [...]. (2) **Método**: o mecanismo de correção por campo [...]. (3) **Modelo**: a demonstração empírica [...] de que a variação entre repetições da mesma configuração pode ser comparável, em casos específicos, ao efeito de mecanismos experimentais isolados, e de que essa variação vem das dobras [...] e do caminho da geração, não da semente em si [...]. (4) **Instanciação**: o *pipeline* completo e executável." (4.2, p. 75)

**Fala sugerida:**
"Organizei as contribuições nos quatro tipos de artefato do DSR: um constructo (a caracterização dos cinco formatos de regra), um método (a caracterização do field_correct como ganho condicional), um modelo (a evidência de que a variação entre repetições pode ser comparável, em casos específicos, ao efeito de um mecanismo, e de que ela vem das dobras e do caminho da geração, não da semente em si) e uma instanciação (o pipeline completo, que roda em hardware de consumo)."

### Combinações de modelo em detalhe
**No TCC:** Seção 3.2.5 e Tabela 4 (p. 49-50).

**Fala sugerida:** *(se a banca perguntar pelas combinações A a F)*
- Essa é a tabela completa das combinações.

- Todas usam o mesmo modelo pequeno, de 3 bilhões, para a detecção inicial; o que varia entre elas é só o modelo que gera e corrige a regra.

- O detector rodou uma vez sobre o Juliet, e os achados dele foram reutilizados por todas as combinações; no modo `pairs` eles nem são usados. O efeito dessa escolha sobre as regras não foi medido.

- Vai de um modelo de 3 bilhões sozinho, no Combo A, até o Combo D.

- O Combo D tem 30 bilhões de parâmetros no total, mas é do tipo *Mixture-of-Experts*: a cada token, só uma fração pequena desses parâmetros entra em ação, cerca de 3 bilhões.

- Mesmo assim, ele é mais caro de rodar: 126 segundos por mil tokens de saída, contra 93 do Combo C, e precisa de offload parcial para a GPU por causa da memória.

- O Combo E é o mesmo modelo do D, mas sem trocar de modelo entre os papéis de gerador e corretor.

- O Combo F troca a família do gerador e do corretor para o Phi-4-mini; o detector continua o mesmo.

- Todas as regras aprovadas vieram do Combo D. C e D diferem em porte, família, arquitetura e quantização, então não atribuo a diferença só ao tamanho.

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
