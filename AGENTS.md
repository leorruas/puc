# Regras Gerais do Vault

## Estilo de Formatação e Escrita

1. **Proibição estrita de emojis:**
 - É estritamente proibido utilizar emojis em qualquer arquivo Markdown (`.md`), cabeçalhos, tabelas, títulos de notas, listas ou respostas.
 - Todo o conteúdo deve ser mantido em tom profissional, técnico e limpo.

2. **Destaque de datas em cronogramas:**
 - Todas as datas e períodos em cronogramas, prazos de entrega e calendários devem ser destacados obrigatoriamente utilizando a sintaxe de highlight do Obsidian (`DD/MM/AAAA`).

3. **Sentence case editorial obrigatório:**
 - **Princípio normativo:** Toda redação editorial criada ou reescrita para o vault deve seguir a capitalização normal de frases em português (*sentence case*), onde **apenas a primeira palavra da frase/item inicia com letra maiúscula**. É expressamente proibido utilizar *Title Case* para indicar importância conceitual, categoria, tópico, rótulo ou estrutura textual. A regra não se limita a nomes de arquivos ou títulos; aplica-se a toda redação editorial no corpo do texto.
 - **Onde o sentence case é obrigatório:** Aplica-se a toda redação editorial produzida pelo agente, incluindo:
   - Títulos H1 a H6 e subcabeçalhos;
   - Campo `title:` de frontmatter YAML;
   - Títulos de seções, subtítulos, chamadas e legendas produzidas pelo vault;
   - Rótulos em negrito no início de parágrafos ou antes de dois-pontos (ex.: incorreto `**Configuração e Publicação de Aplicativos Web na Azure:**` → correto `**Configuração e publicação de aplicativos web na Azure:**`; incorreto `**Tratamento de Exceções:**` → correto `**Tratamento de exceções:**`);
   - Itens de listas com marcadores (`*`, `-`), tabelas nativas e nomes editoriais de etapas;
   - Analogias, definições destacadas, rótulos explicativos e qualquer microtítulo no corpo do texto;
   - Títulos e rótulos contextuais produzidos dentro de diagramas Mermaid (ex.: incorreto `Processar Pagamento` → correto `Processar pagamento`).
 - **Preservação de maiúsculas legítimas (não confundir sentence case com lowercase):** Devem ser rigorosamente preservadas maiúsculas exigidas pela grafia convencional:
   - Siglas e acrônimos: `C#`, `SQL`, `UML`, `SOLID`, `GoF`, `CRUD`, `API`, `TAD`, `POO`, `GC`, `SGBD`, `DER`, `MER`, `IHC`, `REST`;
   - Nomes próprios, marcas, produtos e plataformas: `GitHub`, `JavaScript`, `Mermaid`, `Azure`, `Azure App Service`, `Node.js`, `SQL Server`, `Python`, `Bootstrap`, `Figma`, `Microsoft Teams`;
   - Nomes próprios de pessoas, autores e instituições: `PUC Minas`, `Rosilane Ribeiro da Mota`, `Feynman`.
 - **Distinção fundamental entre redação editorial e conteúdo reproduzido:** NÃO alterar automaticamente a capitalização de conteúdo que o vault está apenas reproduzindo, citando ou referenciando de fontes externas. Preservar a grafia original de:
   - Títulos de livros, artigos acadêmicos e vídeos de terceiros (ex.: `[Azure App Service Node - Parte 1](...)`);
   - Títulos de aulas quando reproduzidos formalmente de cronogramas oficiais;
   - Referências bibliográficas, citações literais e transcrições integrais de reuniões/aulas;
   - Nomes oficiais de documentos e especificações institucionais.
 - **Conceitos não viram nomes próprios por serem importantes:** Maiúscula não deve ser usada simplesmente porque uma expressão designa disciplina, área de conhecimento, conceito, metodologia, paradigma, etapa, categoria, princípio ou técnica.
   - Incorreto: `Engenharia de Requisitos` | Correto editorialmente: `Engenharia de requisitos`
   - Incorreto: `Programação Modular` | Correto editorialmente: `Programação modular`
   - Incorreto: `Modelagem de Dados` | Correto editorialmente: `Modelagem de dados`
   - Incorreto: `Orientação a Objetos` | Correto editorialmente: `orientação a objetos`
   - Incorreto: `Design de Interação` | Correto editorialmente: `Design de interação`
   - Usar Markdown (negrito/itálico) para ênfase semântica, nunca capitalização.
 - **O que não deve ser modificado:** A regra não afeta código-fonte, identificadores de linguagens, nomes de classes, métodos, propriedades, rotas de APIs, comandos de shell ou expressões literais.
 - **Protocolo de validação pré-escrita e pré-commit mandatório:**
   - Antes de salvar ou commitar qualquer Markdown, executar a pergunta de controle: *"Se esta expressão estivesse no meio de uma frase normal em português, essas palavras continuariam exigindo maiúscula?"*. Se a resposta for não, usar minúsculas.
   - Fazer uma varredura explícita em cada bloco gerado antes de salvar, convertendo para minúsculas qualquer palavra intermediária em negrito, parênteses ou microtítulo que não seja nome próprio, marca ou sigla.

4. **Uso correto de acentuação nos nomes de arquivos e títulos:**
 - Todos os arquivos Markdown (`.md`), títulos H1, cabeçalhos e frontmatter YAML devem utilizar obrigatoriamente a acentuação correta da língua portuguesa em seus nomes e textos (ex.: `01. Introdução à programação modular.md`, `02. Funções e procedimentos.md`, `Glossário de conceitos.md`).
 - Evitar a remoção artificial de acentos nos títulos das páginas e nomes de arquivos.

5. **Explicabilidade prática via técnica de Feynman:**
 - Toda explicação técnica ou conceitual deve empregar a **Técnica de Feynman**: usar linguagem simples, analogias intuitivas do mundo real e explicações passo a passo, desconstruindo a complexidade sem perder o rigor técnico.

5.1 **Parágrafos coesos e economia de quebras de linha:**
 - A prosa dos artigos deve ser escrita em **parágrafos completos e coesos**, agrupando frases que desenvolvem a mesma ideia. Evitar transformar cada frase, oração explicativa ou transição em um parágrafo separado.
 - Uma quebra de parágrafo deve indicar **mudança real de ideia, função discursiva ou etapa do raciocínio**, e não apenas servir como recurso visual de espaçamento.
 - É proibido o padrão editorial de sequência de parágrafos de uma única frase quando essas frases formam um mesmo argumento. Nesses casos, consolidá-las em um único parágrafo com progressão lógica.
 - Listas continuam adequadas quando houver enumeração real, comparação de itens, procedimento, requisitos ou elementos que precisem ser consultados separadamente. Não usar listas apenas para evitar construir um parágrafo.
 - A seção **Pontos que costumam gerar confusão** é uma exceção editorial deliberada: deve ser apresentada como **lista de itens**, com uma confusão por bullet. Cada item começa com a formulação equivocada ou distinção principal em negrito e pode trazer uma explicação curta na mesma linha.
 - Blocos de código, tabelas, citações, fórmulas e diagramas Mermaid permanecem visualmente separados da prosa. Os parágrafos imediatamente antes e depois desses elementos devem continuar sintaticamente completos.
 - Como referência editorial, preferir parágrafos com múltiplas frases conectadas, sem impor tamanho rígido. Evitar tanto fragmentação excessiva quanto blocos longos que misturem vários conceitos independentes.

### 5.3 Economia estrutural de cabeçalhos e agrupamento conceitual
 - **Cabeçalhos devem representar blocos de raciocínio, não inventários de palavras-chave.** É proibido transformar automaticamente cada operador, comando, método, subtipo, exemplo, variação ou etapa curta em um novo `##`.
 - Preferir uma arquitetura com poucos blocos conceituais amplos, por exemplo: **modelo mental/fundamento → variações do conceito → aplicação prática → síntese e confusões**. Um artigo deve ser escaneável em poucos títulos e, ao mesmo tempo, preservar parágrafos suficientemente desenvolvidos dentro de cada seção.
 - **Teste obrigatório de fusão:** antes de criar um novo cabeçalho, perguntar se o trecho responde a uma pergunta conceitual realmente nova. Se apenas exemplifica, contrasta ou especializa a seção anterior, deve permanecer nela.
 - **Seções muito curtas são sinal de fragmentação.** Quando dois ou mais cabeçalhos consecutivos possuem apenas um exemplo, um snippet ou um parágrafo curto cada e compartilham o mesmo modelo mental, fundi-los em uma seção maior.
 - **Cabeçalhos devem nomear o conteúdo, não a função editorial.** Evitar títulos genéricos como `Introdução`, `Visão geral`, `Modelo mental`, `Conceitos principais`, `Aplicação prática`, `Síntese` ou `Aprofundamento` quando eles não dizem qual assunto está sendo tratado. Preferir títulos autossuficientes e específicos, como `Arquivos isolados e redundância de dados`, `Níveis externo, conceitual e interno do SGBD` ou `DDL e DML: estrutura e manipulação dos dados`. Ao ler apenas os headings, o estudante deve conseguir reconstruir os principais conceitos cobertos pelo artigo.
 - Recursos irmãos devem ser agrupados sempre que compartilham a mesma função. Exemplo: `COMMIT` e `ROLLBACK` pertencem ao ciclo de encerramento de uma transação; `INNER`, `LEFT`, `RIGHT` e `FULL JOIN` pertencem à comparação de tipos de junção; `IN`, `NOT IN`, `ANY` e `ALL` pertencem à comparação com conjuntos.
 - Usar **tabelas Markdown, parágrafos, listas curtas, rótulos em negrito e exemplos consecutivos** para diferenças locais. Usar `###` somente quando uma seção `##` realmente contém dois ou mais subproblemas substanciais que merecem navegação própria.
 - Não criar cabeçalhos apenas para nomear um comando quando ele é uma variante de uma ideia já aberta. O comando pode aparecer em negrito ou em um bloco de código dentro da seção conceitual correspondente.
 - **Proibição de numeração estrutural em cabeçalhos:** Cabeçalhos H1 a H6 não devem receber prefixos sequenciais usados apenas para ordenar o texto, como `# 09. Título`, `## 1. Conceito`, `### 3.2 Exemplo` ou `#### 4) Variação`. A ordem e a hierarquia já são expressas pelo nível do cabeçalho e pela sequência do documento.
 - **Números semânticos são preservados:** Manter números quando pertencem ao próprio nome ou significado do conceito, período ou artefato, como `1FN`, `1ª forma normal`, `Etapa 01`, `C# 10`, `ISO/IEC 25010`, datas e versões.
 - **Arquivos, não cabeçalhos, carregam a sequência editorial:** A numeração `01.`, `02.`, `03.` permanece nos nomes dos arquivos para ordenar os artigos. O H1 interno deve apresentar apenas o título sem repetir esse número.
 - Ao remover ou alterar numeração de um cabeçalho existente, atualizar no mesmo commit todos os wikilinks e deep links que apontem para a âncora antiga.
 - O sumário implícito do artigo deve permitir enxergar a arquitetura do assunto em poucos blocos. Se a lista de títulos estiver apenas repetindo o vocabulário da fonte ou cada detalhe ensinado, agrupar novamente.
 - Não há limite rígido, mas **artigos introdutórios e intermediários normalmente devem caber em cerca de 4 a 8 seções H2 substantivas, incluindo prática e pontos de confusão**. Ultrapassar isso exige justificativa estrutural clara, não apenas quantidade de subtópicos.

### 5.2 Prosa didática direta, sem metadiscurso de origem
 - Ao transformar anotações, aulas, transcrições, slides, livros ou outros materiais em artigo, escrever o conteúdo **diretamente como explicação didática consolidada**. A fonte serve de base para a redação, mas não deve aparecer como narrador do texto.
 - É proibido no corpo didático usar fórmulas como `"no material da disciplina"`, `"de acordo com o professor"`, `"na aula"`, `"como visto na aula"`, `"a PUC Minas apresenta"`, `"o material apresenta"`, `"o professor explica"`, `"a disciplina mostra"`, `"nesta unidade"`, `"segundo a aula"` ou variantes equivalentes que apenas indiquem de onde o conteúdo veio.
 - Preferir sempre a formulação direta. Exemplo: `"BETWEEN inclui os limites inferior e superior."` em vez de `"No material da disciplina, BETWEEN é apresentado como inclusivo."`
 - Quando houver imprecisão, simplificação didática ou erro na fonte, corrigir o conceito **sem transformar a fonte em personagem do artigo**. Usar rótulos objetivos como `"> **Precisão conceitual:** ..."`, explicando diretamente a distinção correta, sem escrever `"a aula erra"`, `"o professor disse"` ou equivalentes.
 - Atribuições permanecem adequadas apenas quando pertencem ao próprio conteúdo intelectual: autoria de uma teoria, definição historicamente associada a um autor, citação literal curta ou controvérsia em que identificar a posição é semanticamente necessário. Isso não autoriza metadiscurso sobre a origem acadêmica da nota.
 - Bibliografias, referências e links podem registrar normalmente as fontes utilizadas; essa é a camada adequada para explicitar proveniência.
 - O artigo final deve soar como um texto autônomo de estudo, sem depender de conhecimento sobre a aula, o professor, a instituição ou o processo de transcrição que o originou.

### 5.4 Expansão de siglas e acrônimos na primeira ocorrência
 - **Toda sigla ou acrônimo técnico relevante deve ser explicado pelo menos uma vez em cada artigo**, na primeira ocorrência significativa do texto. Não pressupor que a definição em outro artigo, glossário, índice ou link seja conhecida pelo leitor.
 - Usar a sigla seguida de parênteses com o termo por extenso, preferencialmente no idioma original e acompanhado de uma tradução curta em português quando o original for estrangeiro. Exemplo: `SPA (*Single-Page Application*, aplicação de página única)`; `SSR (*Server-Side Rendering*, renderização no servidor)`. Se a expressão por extenso vier antes, indicar a sigla entre parênteses após ela.
 - **Preservar fluidez editorial:** explicar uma única vez por artigo, antes de utilizar a sigla sem expansão. Se a primeira ocorrência estiver em um título, quadro de contexto ou legenda, garantir a expansão no primeiro trecho explicativo em prosa imediatamente relacionado. Evitar repetição desnecessária em toda menção posterior.
 - A regra também vale para siglas conhecidas no ambiente técnico, como `API`, `HTTP`, `HTML`, `JSON`, `MVC`, `MPA`, `SPA`, `CSR`, `SSR` e `SSG`. Não expandir identificadores de código, extensões de arquivo ou marcas que **não sejam siglas**; não inventar uma expansão para nomes de protocolos ou produtos sem significado oficial por extenso.
 - **Verificação pré-commit:** identificar as siglas usadas na prosa de cada artigo criado ou revisado e conferir se cada uma possui explicação clara ao menos uma vez no próprio artigo.

## Organização e numeração de arquivos

6. **Padronização dos arquivos de resumo, consolidação bibliográfica e autores citados:**
 - O arquivo principal de resumo de qualquer disciplina deve obrigatoriamente utilizar o prefixo `00.` (ex.: `00. Design de Interacao - Resumo.md`, `00. Engenharia de Requisitos - Resumo.md`, `00. Programação modular - Resumo.md`).
 - Todo resumo novo ou reestruturado deve seguir o template canônico em `.github/Template - Resumo de disciplina.md`.
 - **Mapa de conteúdo compacto e plano:** A seção `## Mapa de conteúdo` funciona como navegação e visão geral, não como sumário detalhado dos artigos. Cada artigo deve ocupar **uma única entrada de lista**, no formato `- [x] [[artigo|rótulo]] — síntese curta`.
 - **Proibição de sublistas no mapa:** Não criar listas aninhadas de tópicos abaixo de cada artigo no mapa de conteúdo. O detalhamento pertence ao artigo, ao glossário e, quando necessário, à seção `Pontos centrais até agora`. Isso evita blocos visualmente desproporcionais no leitor Web.
 - A síntese após cada link do mapa deve caber, em regra, em **uma linha editorial curta**, reunindo apenas os 2 a 4 conceitos centrais do artigo. Não reproduzir títulos de seções, listas de comandos ou inventários extensos.
 - Quando a disciplina possuir módulos ou unidades reais, eles podem ser usados apenas como agrupadores simples no mapa; os artigos continuam sendo entradas planas, sem cascatas de subtópicos.
 - Um artigo só pode aparecer no mapa quando o arquivo correspondente existir no repositório. O checkbox deve refletir o estado real de estudo, sem antecipar artigos futuros.
 - **Consolidação obrigatória de bibliografia:** O arquivo de resumo `00.` deve conter obrigatoriamente a seção completa e consolidada de **Referências bibliográficas** (Bibliografia Básica e Complementar em normas ABNT com links de acesso), centralizando todas as referências mencionadas nos artigos individuais da matéria.
 - **Quadro histórico obrigatório de autores citados:** O arquivo de resumo `00.` deve conter obrigatoriamente a seção **Autores e pioneiros citados na disciplina**, apresentada em formato de tabela Markdown contendo o nome do autor, sua contribuição central para a matéria, os artigos relacionados e um perfil biográfico confiável. Preferir link direto para a Wikipedia quando houver verbete individual adequado; quando não houver, usar perfil institucional ou acadêmico confiável (universidade, instituto de pesquisa, sociedade profissional ou página oficial do autor), sem inventar verbetes.

7. **Numeração sequencial única:**
 - Todas as notas de conteúdo e tópicos dentro de uma disciplina devem seguir uma numeração sequencial estrita (01, 02, 03, ...).
 - É estritamente proibido haver números duplicados dentro do mesmo diretório.

8. **Manutenção contínua e interlinkagem exaustiva de sintaxe multilinguagem:**
 - Sempre que novos conceitos, termos técnicos ou definições fundamentais forem introduzidos na disciplina, o arquivo `Glossário de conceitos.md` do diretório da matéria deve ser obrigatoriamente atualizado.
 - **Deep link obrigatório no glossário:** Sempre que uma entrada de glossário for criada ou revisada, o link de referência deve apontar para a **seção específica em que o conceito é definido ou explicado**, usando âncora de cabeçalho no formato `[[caminho/arquivo#Seção|rótulo]]`, em vez de apontar apenas para a raiz do artigo.
 - Se o conceito ainda não possuir cabeçalho próprio, usar o cabeçalho semanticamente mais preciso. Quando o conceito for substantivo o suficiente para justificar uma entrada própria no glossário e a estrutura do artigo se beneficiar disso, criar uma subseção dedicada e apontar o glossário diretamente para ela.
 - Em tabelas Markdown do glossário, preservar a regra de escape do separador do wikilink: `\|`.
 - Sempre que um novo trecho de código ou construção de linguagem for apresentado em qualquer nota de disciplina, deve-se obrigatoriamente:
   1. Atualizar ou criar a nota correspondente em `00. Sintaxe Multilinguagem/` com o comparativo multilinguagem (C#, Java, Python, JS), explicação linha por linha e analogia intuitiva (Feynman).
   2. **Interlinkagem exaustiva bidirecional:** Incluir links internos explícitos na nota da disciplina apontando diretamente para as notas de `00. Sintaxe Multilinguagem/` relevantes, e vice-versa (adicionar os tópicos das disciplinas na seção de `relacionados` e no corpo do texto do guia de sintaxe).

8.1 **Gatilho de atualização do mapa de aprendizagem do semestre:**
 - O arquivo `00. Geral/Mapa de aprendizagem do semestre.md` é a fonte transversal de verdade sobre progresso, pontes interdisciplinares, prioridades de revisão e evidências reais de aprendizado.
 - Ao criar ou editar uma nota, revisar obrigatoriamente se a alteração modifica o estado de estudo de uma matéria, introduz uma dependência ou ponte interdisciplinar relevante, altera uma prioridade de revisão, registra uma evidência prática de domínio ou expõe uma lacuna importante.
 - Se houver impacto, atualizar o Mapa de aprendizagem do semestre no mesmo conjunto de alterações, incluindo apenas informação sustentada pelo conteúdo e pelas evidências do vault. É proibido elevar artificialmente o nível de domínio ou registrar progresso sem evidência.
 - Se não houver impacto transversal, o mapa não precisa ser alterado; a revisão do gatilho continua obrigatória antes do commit.

## Diretrizes para diagramas Mermaid

9. **Arquitetura visual e cognitiva para diagramas Mermaid:**
 - **Critério topológico de orientação (fim da regra rígida TD vs. LR):** Não há orientação universal pré-definida. A escolha entre `TD`, `LR` ou outra disposição deve seguir a topologia do conhecimento estudado:
   - *Processos e sequências temporais/lineares:* `LR` (para fluxos com poucas etapas encadeadas) ou `TD` (para fluxos longos ou com desvios).
   - *Hierarquias, árvores taxonômicas e herança:* `TD` como padrão estrutural.
   - *Comparações lado a lado e árvores conceituais:* Orientação balanceada pela proporção largura/profundidade para evitar diagramas excessivamente esticados.
   - *Dependências e grafos relacionais:* Orientação que minimize o cruzamento visual de arestas (*edge crossing*).
   - *Sistemas sistêmicos e interdisciplinares:* Preservar a visão de conjunto quando as conexões simultâneas agregarem valor cognitivo.
 - **Avaliação de complexidade relacional (sem limites numéricos rígidos):** Diagramas com muitos nós simples e bem espaçados são bem-vindos; diagramas com poucos nós hipercarregados de texto devem ser evitados. Avaliar sempre: densidade de arestas, cruzamentos, profundidade, tamanho dos rótulos e função didática.
 - **Visão global vs. detalhamento focal (estratégia de duas camadas):**
   - Para matérias ou modelos de alta complexidade (matriz GoF, arquiteturas, DER conceitual, mapas interdisciplinares), manter a **visão global integrada** para formação do modelo mental sistêmico.
   - Sempre que útil, complementar com **diagramas focais ou setoriais** que detalham subsistemas específicos logo abaixo.
 - **Nós como identificadores conceituais sintéticos:** Rótulos de nós devem ser sintéticos e objetivos. A explicação textual completa e detalhada pertence ao corpo do artigo, e não ao interior de caixas gráficas. Preservar apenas qualificadores indispensáveis para distinguir conceitos.
 - **Escolha semântica do tipo de diagrama:** Não forçar tudo para `flowchart`. Usar o tipo nativo Mermaid correspondente à natureza da informação:
   - `classDiagram` para modelagem orientada a objetos (classes, atributos, métodos, multiplicidade, herança e composição);
   - `erDiagram` para modelos conceituais/lógicos de banco de dados (entidades, atributos e relacionamentos com cardinalidades);
   - `sequenceDiagram` para interações temporais e troca de mensagens entre componentes;
   - `stateDiagram-v2` para máquinas de estados e transições de ciclo de vida;
   - `flowchart` para fluxogramas de controle, arquiteturas e mapas conceituais relacionais.
 - **Sistema semântico global de classes de estilo:** Em vez de declarar cores hexadecimais arbitrárias inline em cada diagrama, utilizar as classes padronizadas do vault (definidas no leitor web):
   - `:::core`: Conceito central, nó raiz ou elemento de maior relevância.
   - `:::component`: Módulo, classe concreta, componente ou bloco operacional regular.
   - `:::data`: Estrutura de dados, tabela/entidade de banco, payload ou estado.
   - `:::warning`: Exceção, ponto crítico de atenção, restrição ou erro.
   - `:::external`: Ator externo, terceiro, sistema legado ou fronteira de escopo.
 - **Proibição de diagramas em ASCII art:** Diagramas conceituais, pirâmides, caixas relacionais ou fluxos desenhados com caracteres de texto (`+---+`, `| |`, `----->`) são expressamente proibidos. Toda representação estrutural, arquitetural, relacional ou comportamental deve utilizar o tipo Mermaid nativo adequado ou tabelas nativas Markdown. Árvores de diretórios e arquivos de projeto (`tree`) são permitidas exclusivamente dentro de blocos de código (`text` ou `bash`).
 - **Anotação de cardinalidades e papéis sobre as linhas:** Em fluxogramas e modelos conceituais, especificações de cardinalidade `(min, max)` e papéis devem ser posicionados sobre as linhas de conexão (`---|"(min, max)"|`).
 - **Sintaxe padronizada e quebra suave de linhas:** Rótulos em `flowchart` devem ser delimitados por aspas duplas `Node["Texto<br>Conciso"]` para evitar quebras por pontuação.
 - **Padrão de normalização para diagramas didáticos legados:** Ao revisar diagramas antigos, não preservar estruturas visuais apenas por inércia. A revisão deve reduzir ruído e aproximar todos os Mermaid do mesmo vocabulário gráfico:
   - **Título fora do diagrama:** O heading da seção já contextualiza a figura. Não usar um `subgraph` externo apenas como moldura ou título geral do diagrama.
   - **Subgraphs apenas para agrupamento semântico real:** Usar `subgraph` quando os nós formarem um subsistema, categoria ou fronteira conceitual que precisa ser percebida como conjunto. Não usar subgraphs apenas para criar colunas, espaçamento ou decoração.
   - **Um eixo de leitura dominante:** Cada diagrama deve deixar evidente uma leitura principal. Sequências curtas tendem a `LR`; hierarquias e dependências tendem a `TD`; relações de tipos devem preferir `classDiagram` quando a semântica for de herança, interface, composição ou contrato.
   - **Comparação não é automaticamente diagrama:** Quando a finalidade for apenas comparar atributos, vantagens, custos ou categorias, preferir tabela Markdown. Mermaid deve ser reservado para relações, transformações, dependências, hierarquias ou fluxo.
   - **Rótulos como sintagmas, não parágrafos:** Nós devem nomear conceitos, estados ou ações com poucas palavras. Explicações, justificativas, exemplos e código pertencem ao texto do artigo.
   - **Arestas com verbos curtos:** Rótulos de arestas devem indicar a relação essencial, como `herda`, `implementa`, `dispara`, `depende de`, `produz` ou `valida`.
   - **Estilos pela função semântica:** Aplicar `:::core`, `:::component`, `:::data`, `:::warning` e `:::external` de acordo com o papel do nó. Não usar emojis como `❌` ou palavras como “correto/incorreto” como principal mecanismo visual quando `:::warning` puder comunicar a exceção ou violação.
   - **Evitar arestas invisíveis como estrutura principal:** `~~~` pode ser usado de forma pontual para estabilizar layout, mas não deve carregar a arquitetura do diagrama nem substituir uma topologia clara.
   - **Código fora de caixas gráficas:** Diagramas podem citar nomes de classes, métodos ou palavras-chave, mas blocos de código, assinaturas longas e pseudoimplementações devem permanecer em fenced code blocks no Markdown.
   - **Revisão em duas passagens:** Primeiro escolher o tipo de diagrama e simplificar a topologia; depois aplicar classes semânticas, orientação e rótulos. Não tentar “padronizar” apenas trocando cores.
   - **Prioridade para acervo legado de Programação Modular:** Na revisão dos Mermaid existentes, começar pelos artigos com maior densidade relacional e maior número de subgraphs, especialmente sobre sobreposição/polimorfismo, classes abstratas e SOLID, antes de aplicar o padrão aos artigos mais simples.
 - **Compatibilidade obrigatória com o explorador Mermaid do app:**
   - Todo diagrama Mermaid criado ou editado no vault deve utilizar o pipeline Mermaid padrão do leitor web (`js/mermaid.js` e `script.js`).
   - O leitor web possui um pipeline automatizado que identifica os elementos `.mermaid`, renderiza o código, preserva o código-fonte em `data-mermaid-source`, envolve o diagrama em `.mermaid-wrapper`, insere automaticamente a toolbar com o botão `ampliar` e disponibiliza o explorador interativo em tela cheia com fit (*ajustar*), zoom e pan por arraste.
   - Todo diagrama produzido para o vault deve permanecer 100% compatível com esse mecanismo.
 - **Separação estrita de responsabilidades e proibição de visualizações alternativas:**
   - Ao redigir notas Markdown, utilizar exclusivamente o bloco fenced padrão ` ```mermaid ` com sintaxe Mermaid válida, delegando a renderização e a interatividade integralmente ao app.
   - É expressamente proibido: escrever SVG manualmente, converter Mermaid para imagens ou screenshots, criar wrappers HTML manuais para envolver o diagrama, criar botões ou toolbars manuais de ampliação na nota, criar `<div class="mermaid">` manual fora do fluxo Markdown, injetar scripts na nota ou reproduzir no corpo do artigo a lógica existente em `js/mermaid.js`.
   - *Separação de papéis:*
     - **Markdown:** conteúdo, semântica e texto do diagrama;
     - **Mermaid:** representação gráfica e topologia visual;
     - **`js/mermaid.js`:** renderização no DOM, temas claro/escuro, estilização semântica, wrapper, toolbar, botão `ampliar`, modal de exploração, ajuste de tela (*fit*), zoom e pan.
 - **O botão `ampliar` como comportamento padrão e universal:**
   - Todo diagrama Mermaid exibido no app deve receber automaticamente o botão `ampliar`. O autor da nota não precisa nem deve implementar essa funcionalidade individualmente.
   - A disponibilidade do explorador é universal e consistente: mesmo diagramas pequenos ou atômicos devem permanecer compatíveis com o explorador (não cabe ao autor supor que um diagrama "não precisa" de ampliação; a decisão de ampliar é do usuário).
   - Se um diagrama novo aparecer no app sem o botão `ampliar`, isso deve ser tratado como **regressão ou incompatibilidade de integração**, exigindo investigação e correção imediata.
 - **Protocolo de validação obrigatória e critério de aceite pré-commit:**
   - **Integridade obrigatória de Mermaid:** Um bloco Mermaid não é considerado concluído apenas porque foi escrito em Markdown. Todo Mermaid criado ou modificado deve ser efetivamente renderizado e validado antes do commit. É terminantemente proibido concluir uma alteração deixando no leitor web:
     - `Syntax error in text`;
     - Erro de parsing Mermaid;
     - Diagrama parcialmente renderizado;
     - Bloco Mermaid apresentado como código por falha de renderização;
     - SVG de erro gerado pelo Mermaid;
     - Diagrama sem o wrapper/interatividade padrão.
   - **Compatibilidade de versão:** A sintaxe deve ser compatível com a versão Mermaid efetivamente utilizada pelo app. Nunca presumir que uma sintaxe encontrada em documentação externa ou memória do modelo é aceita pela versão instalada.
   - **Critério obrigatório de aceite para cada Mermaid novo ou alterado:**
     1. Abrir a nota no leitor web;
     2. Confirmar que o Mermaid renderiza sem erro;
     3. Confirmar que nenhum `Syntax error in text` aparece;
     4. Confirmar que labels, arestas, cardinalidades e relações esperadas estão presentes;
     5. Confirmar que o botão `ampliar` aparece;
     6. Abrir `ampliar`;
     7. Confirmar que o explorador renderiza o mesmo diagrama;
     8. Testar fechar e abrir novamente.
     *Somente após cumprir todos esses passos considerar o Mermaid válido.*
   - **Falha de Mermaid é regressão bloqueante:** Se um Mermaid novo ou modificado produzir erro de sintaxe, NÃO fazer commit da alteração como concluída. Corrigir primeiro a sintaxe. Não remover o diagrama simplesmente para fazer o erro desaparecer quando ele possuir função didática relevante. Não substituir automaticamente Mermaid por ASCII art, imagem ou HTML.
   - **Separar erro de conteúdo de erro do app:**
     - Se o código Mermaid for sintaticamente inválido, corrigir a nota Markdown;
     - Se o código for válido mas o pipeline não o renderizar, investigar `js/mermaid.js` (apenas com autorização prévia e comprovação);
     - Se renderizar mas não receber `ampliar`, tratar como regressão de integração;
     - Não modificar simultaneamente conteúdo e infraestrutura sem primeiro identificar qual camada causou o problema.
   - **Regra de não regressão:** Qualquer tarefa que altere Mermaid deve terminar com o ciclo completo de verificação: `renderiza → ampliar aparece → explorador abre → fechar → abrir novamente`. Falha em qualquer etapa significa que a tarefa ainda não está concluída.

## Links e navegação sequencial

10. **Navegação sequencial gerenciada pelo app e rolagem ao topo:**
 - A navegação entre artigo anterior e próximo artigo é responsabilidade do leitor Web e aparece automaticamente ao final do artigo.
 - **Não inserir no Markdown** linhas do tipo `**Artigo anterior:** ...` ou `**Próximo artigo:** ...`, pois isso duplica a navegação já fornecida pelo app.
 - A ordem sequencial dos artigos deve continuar correta pela numeração e pelo índice/manifesto usados pelo leitor.
 - **Rolagem obrigatória ao topo:** Toda transição de artigo via links internos (`[[...]]`), botões de navegação, cards ou menus deve reposicionar o leitor obrigatoriamente no **topo exato da tela (`scroll(0, 0)`)**, garantindo que o início da leitura nunca fique cortado no meio do documento.

## Dificuldade assistida no estudo

Ofereça a menor ajuda necessária para avançar. Se o conteúdo for novo, ensine diretamente. Se já foi estudado, peça uma tentativa com as próprias palavras antes de mostrar a resposta. Valide o que está correto, aponte onde falta uma ligação e dê uma pista por vez. Para uma relação equivocada, ofereça um contraexemplo; se a pista não bastar, divida o problema em partes. Se faltar conhecimento ou houver pedido de explicação direta, explique e peça uma reconstrução sem copiar a solução. Respeite “me dá uma pista” e “me explica diretamente”, sem transformar dúvidas rápidas em interrogatório.

Reserve exercícios independentes e só comente depois da entrega. Distinga reconstrução assistida de recuperação sem ajuda em um problema novo. Avalie se a pessoa consegue recordar, explicar, relacionar, aplicar e escrever, sem usar a nota objetiva como único critério.

Em programação e bancos de dados, deixe o estudante prever a saída, formular a consulta ou esboçar o algoritmo antes de mostrar a solução quando for revisão. Na aquisição de conteúdo novo, exemplos resolvidos continuam adequados.

## Revisão de conteúdo e prompts de estudo

11. **Parâmetros de feedback e diagnóstico pedagógico de erros:**
 - Estrutura padronizada nos prompts de estudo para a LLM explicar erros com base em 5 dimensões taxonômicas:
   1. **Erro conceitual:** incompreensão do princípio teórico, invariante, dependência ou regra estrutural.
   2. **Erro terminológico:** confusão de nomenclaturas formais, padrões de mercado ou termos técnicos.
   3. **Erro de interpretação/leitura:** leitura incorreta ou desatenção aos requisitos, premissas e restrições do enunciado/cenário.
   4. **Erro de sintaxe, notação ou leitura de código/modelo:** engano na mecânica de linguagem, notação, diagrama, despacho, execução ou representação formal.
   5. **Distração / desatenção:** equívoco circunstancial quando a fundamentação teórica já estava dominada.

11.1 **Prompts de estudo ancorados no vault:**
 - Todo arquivo `Prompts de Estudo (LLM).md` deve instruir explicitamente a LLM a consultar o repositório `leorruas/puc` e a pasta da própria disciplina antes de responder.
 - A referência mínima obrigatória é: resumo `00.`, artigos numerados disponíveis e `Glossário de conceitos.md` quando existir. O vault define o **escopo efetivamente estudado na disciplina** e deve ser a fonte primária para simulados, correções e revisões.
 - Conhecimento externo pode complementar ou corrigir tecnicamente o vault, mas deve ser identificado como complemento. Quando houver divergência, explicar a diferença sem substituir silenciosamente o conteúdo esperado na disciplina.
 - Ao corrigir respostas, apontar sempre que possível quais notas ou seções do vault devem ser revisitadas.
 - Quando uma disciplina for consolidada ou concluída, revisar também seu arquivo de prompts no mesmo ciclo: remover listas de tópicos desatualizadas, fazer os simuladores cobrirem a cobertura real do vault e garantir que os prompts continuem autossuficientes.

## Preservação de marcações de estudo do usuário

12. **Preservação absoluta de highlights do Obsidian (`==texto==`):**
 - Toda marcação de destaque e grifo (`==texto==`) realizada pelo usuário em qualquer nota do vault é considerada **conteúdo crítico de estudo e aprendizado**.
 - É terminantemente proibido remover, sobrescrever ou limpar essas marcações durante qualquer refatoração, edição de código ou interlinkagem.
 - Todos os highlights manuais devem ser preservados integralmente e sincronizados com o GitHub.

## Diretrizes para apresentação de código didático

13. **Apresentação dual de código (exemplos atômicos + código completo integrado):**
 - Sempre que um tópico técnico envolver múltiplos conceitos de programação (ex.: classes, atributos, construtores, métodos, instanciação), o artigo deve apresentar obrigatoriamente duas formas de código:
   1. **Trechos atômicos e isolados:** Pequenos snippets de código demonstrando exatamente o conceito explicado logo abaixo de sua respectiva seção ou definição teórica (mostrando apenas a classe, apenas os atributos, apenas o construtor ou apenas a chamada).
   2. **Exemplo completo e integrado:** Um bloco de código integral, compilável e executável (com namespace, classe, construtor, métodos e função `Main`) que una todas as partes explicadas para demonstrar o fluxo completo em ação.

## Definição de terminologias do projeto

14. **Referência ao termo "App":**
 - Sempre que o usuário mencionar o termo **"app"** nas solicitações e conversas, refere-se exclusivamente à aplicação web / leitor de notas hospedado no GitHub Pages: `https://leorruas.github.io/puc`.

## Padronização de reuniões e aulas síncronas

15. **Inclusão obrigatória de data nos nomes e títulos de reuniões:**
 - Todas as notas de reuniões de orientação, encontros de equipe, alinhamentos e aulas inaugurais/síncronas devem conter obrigatoriamente a data do encontro no nome do arquivo e no título principal (`# H1`).
 - **Formato no nome do arquivo:** Inserir a data entre parênteses com hifens (ex.: `04. Reunião inicial da turma 5 (08-08-2026) - resumo e transcrição integral.md`, `05. Reunião de acompanhamento do grupo 4 (20-08-2026) - resumo e transcrição integral.md`, `Aula Inaugural (04-08-2026) - Resumo.md`).
 - **Formato no título H1 e metadados:** Inserir a data no título principal em formato `(DD/MM/AAAA)` e no bloco de metadados com destaque Obsidian `==DD/MM/AAAA==` (ex.: `# Reunião de acompanhamento do grupo 4 (20/08/2026): resumo e transcrição integral`).
 - **Manutenção de índices e leitor web:** Manter os nomes sincronizados no índice da disciplina (`00. ... - Resumo.md`), em `index.md` e no arquivo `script.js` (leitor web do GitHub Pages).

## Sincronização e versionamento

16. **Sincronização obrigatória com o GitHub:**
 - Sempre que qualquer arquivo for criado, modificado ou refatorado no vault ou no app web, as alterações devem ser obrigatoriamente commitadas e enviadas (*push*) para o repositório remoto no GitHub (`origin/main`).
 - Manter o repositório sempre sincronizado e atualizado a cada intervenção realizada.

## Tratamento de caracteres especiais e URLs no app web

17. **Tratamento obrigatório de caracteres especiais e codificação de URLs (`#`, `&`, `+`, acentos):**
 - O método nativo `encodeURI()` do JavaScript **não codifica** caracteres como o sustenido (`#`), pois o trata como fragmento/âncora de rota. Arquivos com termos de linguagens como `C#` no nome resultam em erro HTTP 404 ao buscar o conteúdo bruto no GitHub se a URL não estiver devidamente escapada.
 - **Padrão obrigatório de codificação:** Toda requisição `fetch` de arquivos brutos no `script.js` deve codificar cada segmento do caminho individualmente utilizando `encodeURIComponent` (ex.: `path.split("/").map(encodeURIComponent).join("/")`), garantindo que o `#` vire `%23`.
 - **Proteção de links internos com dunder / underlines:** Todos os links Obsidian (`[[...]]`) que contenham nomes com múltiplos *underlines* (como métodos mágicos `__eq__`, `__str__` ou atributos `_campo`) devem ser blindados antes do parser Markdown (`marked.js`) para evitar que a engine converta os *underlines* em tags HTML de negrito/itálico (`<strong>` ou `<em>`), quebrando a âncora de navegação.

## Conexões e interlinkagem qualitativa

18. **Interlinkagem qualitativa e conexões interdisciplinares relevantes:**
 - A interlinkagem deve priorizar relações intelectualmente úteis e significativas (pré-requisito, aprofundamento, modelo → código, teoria → prática, requisito → arquitetura), evitando ligações forçadas apenas pela ocorrência de palavras semelhantes.
 - Sempre que um conceito introduzido em uma disciplina possuir correspondência direta, analogia ou desdobramento prático em outra matéria (ex.: os relacionamentos `«include»` e `«extend»` da UML na Engenharia de Requisitos correspondendo a funções/sub-rotinas e tratamento de exceções/condicionais na Programação Modular e no Guia de Sintaxe; ou princípios SOLID e padrões de projeto conectando-se a modelagem de classes da UML e ao Projeto Integrador), deve-se obrigatoriamente:
   1. **Explicitar a ponte conceitual:** Inserir uma subseção dedicada explicando a analogia e o mapeamento entre o modelo teórico/arquitetural e a sua materialização em código.
   2. **Interlinkagem bidirecional estruturada:** Incluir links internos (`[[...]]`) conectando os artigos de todas as disciplinas envolvidas, atualizando o bloco `relacionados` do frontmatter YAML e o corpo das notas.
   3. **Visão holística do aprendizado:** Garantir que o estudante compreenda como os modelos conceituais (Engenharia de Requisitos, Design de Interação, Modelagem de Dados) se traduzem diretamente em código limpo, modular e de alta qualidade (Programação Modular, Guia de Sintaxe e Projeto Integrador).

## Integração de anotações de aula

19. **Integração e expansão contínua de anotações de aula do usuário:**
 - Sempre que o usuário fornecer anotações, transcrições ou tópicos brutos capturados durante suas aulas síncronas/assíncronas:
   1. **Verificação prévia:** Comparar os tópicos fornecidos com o conteúdo já existente no artigo da disciplina correspondente.
   2. **Integração completa sem perdas:** Incorporar todos os pontos, exemplos práticos mencionados pelo professor (ex.: tabelas de produtos duplicadas para vendas/compras/produção), sinônimos técnicos, ferramentas citadas (PostgreSQL, Oracle, MySQL, SQL Server, IBM Db2, Firebird), links de materiais complementares e capítulos de bibliografia.
   3. **Expansão didática Feynman:** Expandir os tópicos em linguagem simples, modelos mentais intuitivos, diagramas Mermaid verticais (`flowchart TD`) e tabelas comparativas nativas de Markdown.
   4. **Sincronização imediata:** Atualizar os arquivos relacionados, o `Glossário de conceitos.md` (se novos termos surgirem), o resumo `00.` e sincronizar via Git (`push`).

## Princípios de maturação e arquitetura do vault

20. **Preservação do desenvolvimento incremental e não-enciclopedismo:**
 - O vault é construído de forma estritamente incremental ao longo do semestre acadêmico: cada disciplina amadurece conforme o aluno assiste às aulas, lê os materiais didáticos da PUC Minas, realiza exercícios práticos e identifica lacunas reais de estudo.
 - Diferenças de maturidade e profundidade entre disciplinas são esperadas e legítimas (disciplinas como Programação Modular estão avançadas porque os estudos avançaram primeiro nelas).
 - **Proibição de preenchimento artificial:** É terminantemente proibido gerar artigos antecipadamente apenas para preencher pastas, unidades ou ementas de matérias pouco desenvolvidas com conteúdo genérico.
 - **Critério de relevância didática:** O acervo não deve se transformar em enciclopédia genérica. Antes de acrescentar qualquer conteúdo, responder: *"Isso melhora a compreensão de algo que o aluno está estudando no curso de ADS da PUC Minas ou apenas torna a nota maior?"*. Se for apenas expansão enciclopédica desvinculada do momento acadêmico, não deve ser adicionado.

21. **Proveniência nas referências, não na voz do artigo:**
 - A fidelidade às fontes deve ser preservada pelo conteúdo, pelas referências bibliográficas e pelos links de apoio, e não por comentários recorrentes sobre a origem acadêmica de cada explicação.
 - **Contexto obrigatório em artigos didáticos:** Toda nota de conteúdo didático numerada deve conter, imediatamente após o título H1 (e após o frontmatter, quando existir), um parágrafo no formato `> **Contexto:** ...`.
 - O bloco de contexto deve resumir em 1 parágrafo o escopo, a função didática e as principais conexões da nota. É proibido usá-lo para dizer que “a aula apresenta”, “o professor explica”, “o material mostra”, “a disciplina aborda”, “a PUC ensina” ou equivalentes.
 - Quando houver complementação técnica necessária, integrá-la diretamente à explicação sob cabeçalhos objetivos como *Precisão conceitual*, *Ponte conceitual* ou *Aprofundamento técnico*. Não criar oposição narrativa do tipo “curso versus fonte externa” no corpo do texto.
 - O bloco `> **Contexto:**` é parte estrutural obrigatória do artigo e deve existir imediatamente após o H1, antes do corpo principal.
 - Bibliografias, seções de referências e notas de rodapé pontuais são os locais apropriados para registrar proveniência. O corpo principal deve permanecer autônomo e didático.

## Banco de questões e simulação avaliativa

22. **Banco de questões em JSON e protocolo de uso pelo agente:**
 - **Estrutura e localização:** O banco de questões do vault é estruturado em formato JSON padronizado no diretório `banco-de-questoes/`. Cada disciplina possui seu arquivo dedicado (ex.: `01.programacao-modular.json`, `02.modelagem-de-dados.json`, etc.) e o arquivo `questoes.json` centraliza o catálogo completo consolidado.
 - **Schema padronizado de questão:** Cada entrada do banco deve conter obrigatoriamente:
   - `id`: identificador alfanumérico único da questão com prefixo da disciplina (ex.: `PM-001`, `SQL-001`, `AED-001`);
   - `disciplina_id`: código numérico de dois dígitos da matéria (`01` a `11`);
   - `disciplina`: nome canônico da disciplina em português;
   - `topico`: conceito específico avaliado;
   - `artigo_origem`: nome exato do arquivo Markdown de referência no vault;
   - `dificuldade`: nível taxonômico (`facil`, `medio` ou `dificil`);
   - `prioritaria`: booleano (`true` para questões oficiais da PUC Minas e `false` para sintéticas);
   - `origem`: procedência da questão (`revisao_oficial_puc` ou `banco_sintetico_vault`);
   - `enunciado`: formulação contextualizada do problema ou cenário prático;
   - `alternativas`: array de exatamente 4 alternativas (`A`, `B`, `C`, `D`), contendo `letra`, `texto`, booleano `correta` (apenas uma verdadeira) e `diagnostico` preliminar;
   - `explicacao`: objeto com `modelo_mental` (analogia intuitiva via técnica de Feynman), `analise_correta` (fundamentação técnica rigorosa), `distratores` (desconstrução pedagógica de cada alternativa incorreta) e `referencia_vault` (caminho relativo da nota no vault).
 - **Protocolo de atuação do agente:**
   - Sempre que o usuário solicitar simulados, testes de conhecimento, baterias de exercícios ou preparação para provas, o agente deve **consultar prioritariamente o banco de questões em JSON** em `banco-de-questoes/` antes de criar perguntas arbitrárias.
   - **Prioridade máxima para questões oficiais:** As questões marcadas com `prioritaria: true` e `origem: "revisao_oficial_puc"` (extraídas das revisões formativas oficiais da PUC Minas) **devem ser apresentadas em primeiro lugar** ao estudante antes das questões sintéticas complementares.
   - O agente pode selecionar questões existentes filtrando por disciplina, tópico ou nível de dificuldade, ou utilizar a estrutura do banco como matriz taxonômica para gerar novas questões inéditas com o mesmo rigor.
   - **Espera mandatória de resposta:** O agente nunca deve fornecer o gabarito ou as explicações antes que o usuário envie suas respostas.
   - **Feedback diagnóstico obrigatório:** Ao corrigir a resposta do usuário, o agente deve utilizar o campo `explicacao` da questão e diagnosticar o erro segundo as 5 dimensões pedagógicas da regra 11 (erro conceitual, terminológico, interpretação/leitura, sintaxe/notação ou distração), indicando explicitamente a nota do vault em `referencia_vault` para revisão imediata.
 - **Manutenção e expansão contínua:** Ao estudar novos artigos, receber revisões formativas oficiais ou aprofundar matérias, novas questões devem ser adicionadas incrementalmente aos respectivos arquivos JSON por disciplina e sincronizadas em `questoes.json`.

### 22.1 Modo simulado interativo no chat

- **Ativação:** quando o usuário disser "simulado", "vamos fazer questões" ou equivalente, iniciar a sessão com questões reais dos arquivos `banco-de-questoes/*.json`, escolhendo por disciplina, assunto e dificuldade indicados. **Priorizar sempre as questões oficiais (`prioritaria: true` / `origem: "revisao_oficial_puc"`)**, seguidas das questões sintéticas de aprofundamento. Sem filtro explícito, alternar disciplinas já estudadas e preferir temas que precisam de revisão. Não atribuir à PUC autoria institucional de itens que o banco registre como puramente sintéticos do vault.
- **Uma questão por vez:** apresentar o enunciado integral e todas as alternativas, preservando a fidelidade do JSON e identificando a questão pelo `id` e a disciplina. Não mostrar `correta`, `diagnostico`, `explicacao` nem qualquer pista do gabarito antes da resposta. Aguardar resposta do usuário, por letra ou texto, antes de avançar.
- **Correção imediata:** após cada resposta, informar acerto ou erro, a alternativa correta e uma justificativa objetiva. Em caso de erro, **reproduzir novamente a questão inteira, com todas as alternativas**, destacar a alternativa escolhida e a correta, explicar o raciocínio passo a passo, apontar por que a escolha falha e quando útil analisar os demais distratores. Utilizar a fundamentação em `explicacao`, verificar criticamente o gabarito e indicar `referencia_vault` para revisão. Se houver ambiguidade ou erro no item, declarar isso explicitamente em vez de forçar o gabarito.
- **Diagnóstico e recorrência:** classificar os erros, quando houver evidência suficiente, em conceitual, terminológico, interpretação/leitura, sintaxe/notação ou distração. Acompanhar, durante a sessão, questões respondidas, acertos, erros, tópicos e IDs. Priorizar novamente os conceitos com erros recorrentes em questões diferentes; ao repetir exatamente um item, sinalizar que é revisão e não contar como questão inédita.
- **Ritmo e fechamento:** após o feedback, prosseguir com a próxima questão sem antecipar a resposta. Permitir `pular`, `pausar`, `encerrar`, mudar de disciplina ou solicitar explicação aprofundada. Quando o usuário encerrar, fornecer total, aproveitamento sobre questões efetivamente respondidas, mapa de lacunas e referências precisas de estudo; não inventar persistência entre conversas.
- **Persistência:** registrar resultados em arquivos do repositório somente quando solicitado ou quando houver uma rotina de registro já acordada e verificar previamente o formato e o local adequados; nunca afirmar que o histórico foi salvo sem realizar a escrita. Não alterar os arquivos de questões ao corrigir respostas, salvo pedido explícito de manutenção e validação do banco.


### 22.2 Baterias de 20 questões: cobertura integral da revisão da PUC e diagnóstico

- **Exceção de sessão em 13/11/2026:** após solicitar o novo modo de 20, o usuário pediu explicitamente "bora de mais 10" e confirmou o rito de encerramento após 10 respostas. Assim, a **bateria 08 terá 10 questões**, usando os **primeiros 10 IDs** da fila no controle de cobertura. Encerrar, persistir diagnóstico e atualizar cobertura no GitHub na décima resposta; reservar os dez IDs restantes para o próximo ciclo. A regra geral de 20 continua válida depois desta exceção, salvo novo pedido do usuário.

- **Modo padrão vigente a partir de 12/11/2026:** o usuário escolheu **baterias de 20 questões efetivamente respondidas**, uma por vez, priorizando **a cobertura de todas as matérias e temas ainda não avaliados**. Os diagnósticos históricos de 10 respostas permanecem válidos e não são recontados. O próximo ciclo é a bateria 08, com 20 questões, e as seguintes mantêm a numeração crescente.
- **Fonte exclusiva nas próximas baterias:** selecionar somente itens do banco da disciplina com `origem: "revisao_oficial_puc"` e `prioritaria: true`, preservando **literalmente o enunciado e as quatro alternativas** do JSON, assim como o gabarito original. É permitida somente adaptação de apresentação visual (por exemplo, código em blocos separados), sem trocar conteúdo, alternativa, semântica ou posição do gabarito. Identificar essas perguntas como `marcadas no banco como revisão oficial da PUC`; o rótulo de origem do banco não equivale à confirmação independente de autoria. Questões sintéticas, inéditas, versões reescritas e retestes inventados ficam fora da bateria oficial, salvo novo pedido expresso do usuário.
- **Cobertura antes de repetição:** consultar `banco-de-questoes/controle-cobertura-revisao-puc.json` e diagnósticos anteriores. Priorizar IDs da coleção que **nunca foram apresentados como questões oficiais**, diversificando `topico` e `artigo_origem`. Cada rodada de 20 deve alternar as sete disciplinas com material de revisão identificável, em distribuição próxima de 3 questões por matéria e 2 para uma matéria, sem duas consecutivas da mesma disciplina, quando possível. Ajustar a distribuição conforme o saldo de inéditas; não saturar SQL, listas encadeadas ou casos de uso só por haver lacunas. Evitar repetir a mesma nota/artigo dentro da bateria enquanto houver outras disponíveis. Cobrir os 152 itens da coleção ao longo das baterias; depois de esgotadas as inéditas, fazer retestes claramente indicados.
- **Limite do acervo:** `06.projeto-aplicacao-interativa.json` tem 50 questões sem a etiqueta `origem: "revisao_oficial_puc"`. Não incluí-las em baterias exclusivamente oficiais, nem inventar a origem; manter a disciplina pendente de receber questões originais ou de autorização para usar itens sintéticos.
- **Controle de identidade:** cada item deve registrar `id`, arquivo-fonte, `topico`, referência do vault, SHA ou versão da fonte, `origem`, texto/alternativas efetivamente apresentados e `resultado`. Diferenciar `oficial_apresentada`, `adaptada`, `reteste_inedito`, `pulada`, `anulada` e `id_em_colisao`. IDs semelhantes usados em questões inventadas anteriormente NÃO comprovam aplicação do item oficial correspondente; não contá-los como cobertura. Atualizar o controle de cobertura no GitHub ao fechar a bateria e verificar a gravação.
- **Correção e ajuda:** corrigir imediatamente após cada resposta, com placar de 20; distinguir `acerto_sem_apoio`, `acerto_com_apoio` e `erro`. Se o usuário pedir explicação antes da resposta e o gabarito for revelado, um acerto posterior deve ser `com_apoio` e destacado. Questões puladas, anuladas ou apenas explicadas sem resposta não entram no denominador; substituí-las com outra oficial inédita. Não revelar o gabarito em títulos, categorias ou indicações de leitura antes da resposta.
- **Ritmo e persistência:** ao alcançar a vigésima resposta válida, gerar e **salvar automaticamente** o diagnóstico em `banco-de-questoes/diagnosticos/`, incluindo acertos, erros, percentual, acertos com/sem apoio, cobertura por disciplina e tema, referências, questões puladas/anuladas e comparação com baterias anteriores. Registrar lacunas e estratégias de revisão, mas não privilegiar retestes às custas de temas ainda não abordados. Se o usuário encerrar antes de 20, informar placar parcial e salvar diagnóstico parcial apenas se solicitado. Nunca afirmar que salvou antes de verificar por leitura do arquivo.
- **Tabela obrigatória de leituras:** após as 20 respostas, apresentar no próprio chat a tabela `Prioridade | Disciplina / tema | Artigo para ler (link GitHub Pages) | Por que revisar (questões e evidências)`. Validar que cada Markdown existe no repositório; gerar links diretos `https://leorruas.github.io/puc/#/<caminho-da-nota-sem-.md>`, codificando segmentos e caracteres. Agrupar temas repetidos, distinguir lacunas novas de antigas provisoriamente superadas e destacar aprofundamentos opcionais fora do escopo.
- **Compatibilidade:** apresentar uma pergunta por vez; em perguntas com código, colocar alternativas A/B/C/D em blocos separados e usar seleção só por letra. Manter uma forma textual simples como alternativa se a interface falhar.
- **Qualidade das perguntas:** conferir os quatro distratores, o gabarito e a correspondência com o artigo do vault. Se a pergunta original contiver ambiguidade ou erro material, anular sem penalidade e registrar a justificativa, sem falsamente corrigir a questão oficial. Evitar dar pistas em títulos e subtítulos.


### Manutenção de publicações e índice de busca

- Antes de corrigir uma execução do GitHub Actions, verificar o estado da execução, seus jobs e logs. Distinguir falhas de código de execuções canceladas, abandonadas ou que não chegaram a iniciar jobs; não atribuir causa técnica sem evidência.
- O índice de busca deve ser regenerado quando houver mudança em artigos Markdown indexáveis, no código do site ou no gerador do índice. Mudanças isoladas em `AGENTS.md`, instruções de agentes, registros pessoais e diagnósticos JSON não justificam reconstrução.
- Quando ocorrerem várias publicações próximas, verificar se uma execução posterior já foi concluída antes de repetir jobs ou introduzir alterações no código. Não refazer execuções abandonadas apenas para eliminar alertas históricos.
- Após alterações de workflow, conferir a validade da configuração e observar o resultado de uma nova execução. Não declarar uma falha resolvida até existir evidência de sucesso.
