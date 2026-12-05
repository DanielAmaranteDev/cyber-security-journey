## Fundamentos da IA Moderna: Machine Learning, LLMs, IA Generativa e Agentes

## 1. Como a Inteligência Artificial nasceu

Hoje em dia é cada vez mais difícil saber se estamos conversando com uma pessoa ou com um computador. Essa questão ganhou destaque em 1950, quando Alan Turing se perguntou se uma máquina poderia imitar o comportamento humano a ponto de ser impossível diferenciá-la de uma pessoa. Na época, muita gente achava isso impossível, já que os computadores só executavam aquilo para o que haviam sido programados.

Para explorar a ideia, Turing criou o "Jogo da Imitação", que ficou conhecido como **Teste de Turing**. Três participantes ficavam em salas separadas: um avaliador humano, outro ser humano e uma máquina. O avaliador fazia perguntas e recebia respostas apenas por texto, e precisava descobrir quem era a máquina. Se ele não conseguisse identificar com certeza, a máquina estava imitando bem o comportamento humano.

Isso levantou novas questões entre os cientistas, porque uma conversa humana envolve muito mais do que respostas: depende de experiências, conhecimentos e da capacidade de compreender diferentes situações.

Em 1956, na conferência realizada no Dartmouth College (EUA), John McCarthy reuniu pesquisadores como Marvin Minsky, Herbert Simon e Allen Newell para discutir se as máquinas poderiam reproduzir o raciocínio humano. Foi nesse encontro que surgiu o termo **"Inteligência Artificial"**, marcando o início de um novo campo de pesquisa.

### ELIZA

Dez anos depois, em 1966, Joseph Weizenbaum criou a **ELIZA**, um dos primeiros programas capazes de simular uma conversa entre um ser humano e um computador. Naquela época, usar um computador exigia conhecimentos específicos e comandos próprios. A proposta da ELIZA era tornar essa comunicação mais natural, permitindo conversar com a máquina por meio de frases parecidas com as do dia a dia.

Essa necessidade de simplificar a comunicação entre pessoas e computadores contribuiu para o **Processamento de Linguagem Natural (PLN)**, área que busca fazer as máquinas compreenderem e responderem à linguagem humana.

O funcionamento da ELIZA era mais simples do que parece: ela identificava palavras importantes na mensagem e usava respostas previamente programadas para manter a conversa. Se alguém digitasse "Oi, estou triste", ela podia captar a palavra "triste" e responder "Por que você está triste?". Dava a impressão de entender o que a pessoa dizia, mesmo sem entender seus sentimentos.

Vale destacar que a ELIZA não aprendia a cada conversa. Suas respostas vinham de regras criadas antes, e ela não ficava mais inteligente com o uso. A ideia de fazer máquinas aprenderem a partir de dados já existia e seguiu sendo pesquisada, dando origem aos sistemas que aprendem com exemplos, o **Machine Learning (aprendizado de máquina)**.

### Dos anos 70 ao Watson

Com o tempo surgiram programas mais sofisticados. Em 1972, Kenneth Colby, psiquiatra e pesquisador da Universidade de Stanford, criou o **PARRY**. Diferente da ELIZA, ele foi desenvolvido para imitar a maneira de pensar e conversar de uma pessoa, o que permitia respostas mais coerentes com o comportamento que o programa tentava representar.

Na década de 1980 apareceram programas capazes de gerar textos. Um exemplo foi o **Racter**, conhecido por produzir textos criativos, incluindo poemas e histórias. Em 1984 foi publicado o livro *The Policeman's Beard Is Half Constructed*, com textos atribuídos ao programa. Isso mostrou que os computadores podiam ir além de responder perguntas e também produzir conteúdo escrito.

Mesmo assim, o acesso a essas tecnologias ainda era limitado: programar e usar computadores exigia conhecimento específico, e as ferramentas estavam longe de ser tão simples quanto as de hoje.

Nesse contexto, a IBM desenvolveu o **Watson**, um sistema criado para responder perguntas complexas e trabalhar com grandes quantidades de informação. Em 2011, ele ganhou destaque mundial ao vencer dois campeões humanos no programa americano *Jeopardy!*, que exigia conhecimento e capacidade de interpretar perguntas. Foi uma demonstração do avanço dos computadores na compreensão da linguagem humana. Com o tempo, esses sistemas passaram a combinar diferentes formas de analisar textos, reconhecer padrões e produzir respostas.

### ChatGPT

Em 30 de novembro de 2022, a OpenAI lançou o **ChatGPT**, tornando esse tipo de interação acessível ao público pela internet. Diferente dos primeiros programas, ele já chega pronto para conversar, responder perguntas, explicar assuntos e produzir textos, sem que o usuário precise programá-lo ou alimentar uma base de informações manualmente. Seu desenvolvimento usa grandes quantidades de textos e outros materiais, além de um treinamento que permite identificar padrões na linguagem e construir respostas de acordo com o contexto da conversa.

### Conclusão

A interação entre humanos e computadores evoluiu muito: começamos com programas que identificavam palavras e respondiam por regras predefinidas e chegamos a sistemas que interpretam perguntas complexas e produzem respostas bem mais elaboradas. Foram décadas de pesquisa e avanços na área da Inteligência Artificial.

---

## 2. Como uma IA é treinada e o que são LLMs

Para entender como uma IA é treinada, podemos imaginar que estamos ensinando um computador a reconhecer alguma coisa, parecido com o que fazemos ao aprender a identificar objetos no dia a dia: observando características e percebendo o que eles têm em comum. A diferença é que a IA aprende por meio de dados e cálculos matemáticos.

### O exemplo das maçãs

Imagine uma IA capaz de olhar para uma macieira e contar quantas maçãs estão boas e quantas estão estragadas. Primeiro, o modelo precisa aprender o que é uma maçã. Para isso, mostramos várias imagens diferentes: vermelhas, verdes, maiores, menores, com folhas, com o caule em posições variadas. Assim ele começa a perceber os padrões que identificam uma maçã.

No começo, a IA pode errar. Durante o treinamento, ela compara suas respostas com as respostas corretas e ajusta seus parâmetros para melhorar. Esse processo se repete muitas vezes, com muitos exemplos. Com o tempo, ela passa a reconhecer uma maçã mesmo quando encontra uma um pouco diferente das que já viu. Por exemplo, uma maçã bem vermelha, sem tons de amarelo e com o caule em outra posição, ou uma com folha presa ao caule, continuam sendo maçãs para um modelo treinado com exemplos variados. O objetivo é aprender padrões que ajudem a identificar exemplos novos, e não decorar as imagens do treinamento.

Mas se encontrar algo muito diferente do que viu, ela ainda pode errar. Por isso não basta ter muitas imagens: elas precisam ser variadas e representar as situações que a IA vai encontrar na prática.

No nosso exemplo, além de reconhecer maçãs, queremos separar as boas das estragadas. Então precisamos de imagens das duas condições para ensinar o modelo a diferenciá-las. E, para contar todas as frutas da árvore, o sistema também precisa **localizar** cada maçã na imagem, e não só saber se a imagem contém uma fruta.

### A IA guarda todas as imagens?

Não exatamente. O treinamento não funciona como uma pasta cheia de imagens que o computador consulta a cada resposta. Uma rede neural aprende por meio de valores numéricos chamados **parâmetros**, que são ajustados durante o treinamento e influenciam suas respostas. Ela não guarda uma lista escrita dizendo que a maçã é arredondada, tem caule e pode ser vermelha ou verde; aprende padrões matemáticos a partir dos exemplos. As características que usei para explicar o reconhecimento de uma maçã são só uma forma simplificada de entender a ideia.

### Aprendizado supervisionado

Quando o modelo erra durante o treinamento, podemos mostrar a resposta correta. Se ele classificar uma maçã como outro objeto, indicamos que aquela imagem é uma maçã. Esse tipo de treinamento, com exemplos acompanhados das respostas corretas, é o **aprendizado supervisionado**.

Isso não significa que a IA adiciona uma regra nova à memória toda vez que é corrigida. Para os parâmetros mudarem, a correção precisa fazer parte de um processo de treinamento ou de atualização do modelo.

### Tokens

Os **tokens** são unidades que os modelos de linguagem usam para processar textos. Um token pode ser uma palavra inteira, parte de uma palavra, um número ou até um sinal de pontuação. Antes de processar uma frase, o modelo pode dividi-la em várias dessas unidades.

Não podemos confundir os dois conceitos: **tokens** são as unidades usadas no processamento do texto, e **parâmetros** são os valores numéricos aprendidos durante o treinamento.

### LLMs e SLMs

As **LLMs** (*Large Language Models*, ou "Grandes Modelos de Linguagem") são treinadas com enormes quantidades de texto para aprender padrões da linguagem e gerar respostas de acordo com o contexto. Entre outras coisas, aprendem a prever quais tokens podem aparecer em seguida em um texto. É isso que permite responder perguntas, resumir conteúdos, traduzir textos e até ajudar na programação.

Apesar da quantidade de dados, a LLM não funciona apenas guardando tudo o que leu: ela aprende padrões e relações entre as informações. Isso também não garante respostas sempre corretas, já que ela pode interpretar algo de forma equivocada ou gerar informações incorretas.

As **SLMs** (*Small Language Models*, ou "Pequenos Modelos de Linguagem") seguem a mesma ideia, mas geralmente são menores e exigem menos recursos computacionais. Por isso podem ser úteis em computadores mais simples, celulares e aplicações que precisam de menor custo. Um modelo menor também não é necessariamente pior em tudo: o desempenho depende dos dados, do treinamento e da tarefa.

### Conclusão

Uma IA aprende com os dados que recebe no treinamento, identificando padrões e ajustando seus parâmetros para melhorar as respostas. Os tokens ajudam a entender como os modelos de linguagem processam texto, e os parâmetros fazem parte do funcionamento interno do modelo. LLMs e SLMs são modelos de linguagem que diferem principalmente em escala e recursos computacionais.

---

## 3. Entendendo Deep Learning

Para entender o **Deep Learning**, imagine que eu gostei muito do filme *Robô Selvagem* e pedi ao ChatGPT que me recomendasse outros filmes com base nele. Em vez de sugerir só filmes com robôs ou animais selvagens, a IA pode considerar vários aspectos da obra: a história, os personagens, a mensagem, o estilo visual e temas como amizade, família e adaptação.

Com base nessas características, ela pode recomendar filmes com elementos parecidos, mesmo que não sejam sobre robôs. Isso é possível porque os modelos aprendem padrões e relações entre diferentes informações durante o treinamento, e a recomendação não depende só de palavras no título, mas das relações entre os conteúdos.

Esse tipo de capacidade está ligado ao **Deep Learning** (aprendizado profundo), uma área do aprendizado de máquina que usa redes neurais artificiais com várias camadas para aprender padrões complexos a partir de grandes quantidades de dados. Essas redes identificam relações que seriam difíceis de representar manualmente com regras simples.

Isso não quer dizer que a IA sinta emoções ou pense exatamente como um ser humano. Ela aprende padrões nos dados e usa essas relações para gerar respostas que façam sentido no contexto. O Deep Learning ajuda a explicar como a IA lida com informações complexas e encontra semelhanças que vão além do óbvio.

---

## 4. A era das IAs generativas

Até aqui vimos como as IAs aprendem padrões nos dados e os usam para interpretar perguntas, reconhecer imagens e produzir respostas. Mas, se uma IA identifica padrões, será que ela também consegue criar algo novo? É aí que entram as **IAs generativas**.

"Generativa" quer dizer capaz de gerar, produzir, dar origem a algo. Essas IAs não se limitam a identificar informações que já existem: também geram conteúdos novos, como textos, imagens, músicas, vídeos e até código de programação.

Por exemplo, para criar a imagem de uma maçã, não preciso dar uma fotografia e pedir para modificá-la. Posso só escrever um comando, como "Crie uma imagem de uma maçã vermelha sobre uma mesa de madeira". A IA usa os padrões que aprendeu no treinamento para gerar uma imagem que corresponda à descrição, mesmo sem uma foto de referência. Ela combina formatos, cores, texturas, iluminações e posições de acordo com o que foi pedido.

Isso não significa que ela crie algo literalmente do zero. Ela depende do que aprendeu no treinamento. A diferença é que não precisa copiar um exemplo específico: pode combinar características e chegar a algo diferente dos exemplos usados, embora isso não garanta que toda criação seja totalmente inédita.

As IAs generativas também se baseiam em modelos matemáticos e estatísticos, ou seja, continuam trabalhando com probabilidades. Elas usam o que aprenderam para gerar conteúdo conforme o contexto e as instruções recebidas.

### Conclusão

As IAs generativas representam um avanço importante porque permitem não só analisar informações, mas também produzir conteúdo novo a partir delas. Isso abriu espaço para aplicações que vão da criação de imagens e músicas à produção de textos, vídeos e ferramentas de programação, ampliando o uso da Inteligência Artificial no dia a dia.



## Potencializando Seus Estudos e Carreira com IA (Chatbots, Copilotos e Agentes)

## 1. Chatbots, copilotos e agentes

Quando falamos em usar IA, quase sempre pensamos em abrir um chat e fazer uma pergunta. Mas essa é só uma das formas de usar a tecnologia. Dependendo da ferramenta, a IA pode ficar ao nosso lado enquanto trabalhamos ou até receber uma tarefa e executá-la sozinha.

Este módulo usa como base o repositório do GitHub (https://github.com/digitalinnovationone potencializando-estudos-carreira-com-ia), que divide essas formas de uso em três níveis, cada um com mais autonomia que o anterior: **chatbots**, **copilotos** e **agentes**.

Uma forma de entender a diferença é pensar em três situações do dia a dia. O chatbot é como consultar um especialista: eu pergunto e ele responde. O copiloto é como ter um colega de trabalho ao lado, que vê o que estou fazendo e sugere melhorias. O agente é como entregar uma tarefa para alguém de confiança: explico o que preciso e ele resolve.

Para colocar tudo isso em prática, o módulo propõe construir um plano de estudos pessoal passando pelos três níveis, um depois do outro. O resultado de cada nível vira o ponto de partida do seguinte.

O repositório também faz um aviso importante: o mundo da IA muda muito rápido, e ferramentas surgem e desaparecem o tempo todo. Por isso, o mais útil é entender o conceito por trás de cada nível, porque é ele que ajuda a escolher a próxima ferramenta.

### Conclusão

Chatbots, copilotos e agentes são três níveis de autonomia da IA. Entender essa diferença vale mais do que decorar nomes de ferramentas, já que elas mudam com o tempo.

---

## 2. Chatbots

O chatbot funciona como um consultor disponível 24 horas por dia. Eu descrevo minha dúvida e ele responde com base no conhecimento que tem. Só que a qualidade da resposta depende muito da qualidade da pergunta: se eu pergunto de forma vaga, recebo uma resposta genérica.

### Na prática

A primeira etapa do plano de estudos é conversar com um chatbot para descobrir uma área de tecnologia que combine comigo. O prompt do repositório conta minha situação (que quero entrar na área, quanto tempo tenho por dia para estudar e qual é o meu background) e pede a resposta em um formato definido: três áreas em ordem de afinidade, uma sugestão final com o motivo e cinco tópicos iniciais para estudar. Também pede uma linguagem simples, como numa conversa com um amigo.

Repare que o prompt não pergunta apenas "qual área de tecnologia devo escolher?". Ele dá contexto e diz como a resposta deve vir, e isso faz diferença no resultado. No final, copio a resposta para um bloco de notas, porque a área escolhida e os cinco tópicos serão usados na próxima etapa.

### Conclusão

O chatbot só conhece o que eu escrevo na conversa. Por isso, quanto mais contexto e clareza eu der, melhor tende a ser a resposta.

---

## 3. Copilotos

Se o chatbot é o consultor que procuro quando tenho uma dúvida, o copiloto é o colega sentado ao meu lado. Ele enxerga o que estou fazendo, seja um código, um documento ou uma planilha, e sugere melhorias enquanto eu trabalho, sem que eu precise parar para perguntar.

Existe ainda outra diferença. O chatbot só conhece o que eu digito, mas o copiloto pode acessar o contexto da ferramenta onde está integrado. No Google Docs, por exemplo, o Gemini consegue usar arquivos do Drive e até emails do Gmail como referência. Isso permite sugestões que partem de coisas que já são minhas, como cursos em que me inscrevi ou documentos que salvei.

### Na prática

Com a área e os cinco tópicos da etapa anterior, peço ao copiloto, em um documento em branco, um plano de estudos de 30 dias. Ele deve conter o meu objetivo, um cronograma semanal e os materiais de cada semana. O prompt ainda pede que o copiloto considere conteúdos que já estejam nos meus emails ou no meu Drive, sem expor dados sensíveis.

Depois disso, vou ajustando o plano. Conforme escrevo, o copiloto sugere continuações: aceito as que fazem sentido e ignoro as outras. Também posso selecionar um trecho e pedir que ele seja reescrito de forma mais clara e motivadora. Ao final, salvo o documento para usar na etapa seguinte.

### Conclusão

O copiloto trabalha dentro da ferramenta e usa o contexto do que já é meu, o que deixa as sugestões mais personalizadas. Mesmo assim, quem decide o que entra no plano sou eu.

---

## 4. Agentes

O agente é o nível com mais autonomia. Em vez de apenas responder a uma pergunta ou sugerir enquanto escrevo, ele recebe uma tarefa, analisa a situação, decide como resolver e executa. Eu acompanho o resultado, e não cada passo do processo.

### Na prática

A última etapa é transformar o plano de estudos em um workspace real no computador. Primeiro crio uma pasta vazia e abro o agente (o repositório usa o Google Antigravity) apontando para ela. Depois entrego o conteúdo do documento e peço que ele crie um README com o resumo do plano, um arquivo de cronograma semanal, uma pasta de anotações com um modelo de semana para duplicar e um arquivo com os recursos separados por semana.

O prompt também pede que o agente explique a estrutura antes de criar os arquivos. Assim consigo entender o que ele pretende fazer antes de executar.

Quando ele termina, abro os arquivos um por um e leio com calma. É nessa revisão que o aprendizado acontece, porque é aí que percebo o que eu faria diferente e o que quero ajustar. Trabalhar com um agente é isso: validar e refinar o que ele entrega.

### Conclusão

Mesmo executando a tarefa sozinho, o agente não tira a minha responsabilidade. Quanto mais autonomia a IA tem, mais importante é revisar o que ela produziu.

---

## 5. A jornada completa e as ferramentas

Olhando a prática inteira, o caminho fica claro. Comecei com a vontade de aprender, conversei com um chatbot para decidir a área, escrevi com um copiloto para estruturar o plano e entreguei a um agente a criação do workspace. No final, tenho um plano de estudos organizado em arquivos e pronto para ser seguido.

O repositório também lista ferramentas para cada nível, mas deixa claro que a escolha importa menos do que entender o conceito. Entre os chatbots aparecem ChatGPT, Claude, Microsoft Copilot e Gemini. Entre os copilotos, Google Docs com Gemini, Microsoft Word com Copilot, Notion AI e GitHub Copilot, que é voltado a quem programa dentro de uma IDE como o VSCode. Entre os agentes, Google Antigravity, OpenCode, OpenClaw, Claude Code e Cursor, além do Ollama, que permite testar modelos locais junto com qualquer um deles.

Vale lembrar que muitas dessas ferramentas podem atuar como copiloto ou como agente, dependendo de como são usadas. A fronteira entre os dois níveis está cada vez mais fluida.

### Conclusão

Os três níveis se complementam: o chatbot ajuda a decidir, o copiloto ajuda a estruturar e o agente ajuda a executar. As ferramentas vão mudar, mas saber reconhecer o nível de autonomia de cada uma continua útil.

# Introdução à Engenharia de Prompts

## 1. Como os modelos de linguagem "entendem" um prompt

Os Modelos de Linguagem de Grande Escala (LLMs) são treinados com enormes volumes de texto, mas não entendem a linguagem como uma pessoa. O que eles fazem é calcular probabilidades com base nos padrões aprendidos no treinamento. A base disso é a arquitetura Transformer, apresentada no artigo "Attention Is All You Need" (Vaswani et al., 2017). Ela usa mecanismos de atenção para avaliar cada palavra em relação a todas as outras do texto, em vez de ler de forma estritamente linear como os modelos anteriores faziam. Por isso o modelo capta melhor o contexto do prompt e responde de forma mais coerente.

O curso usa a analogia de um editor experiente. Na frase "Ana pegou o livro porque achou interessante", ele não lê só palavra por palavra: volta ao texto para saber quem é Ana e por que o livro seria interessante. A atenção do Transformer faz algo parecido, destacando automaticamente os trechos mais relevantes para cada parte da frase.

Antes de tudo isso, o prompt é quebrado em tokens, que podem ser palavras, pedaços de palavras ou até caracteres. No exemplo do curso, a frase "A DIO é a primeira plataforma Open Education brasileira dedicada a tornar o conhecimento em tecnologias exponenciais acessível a todos." virou 24 tokens no Tokenizer da OpenAI, com os modelos GPT-4 e GPT-4 Mini. Os tokens são convertidos em embeddings, que são representações vetoriais do significado, e passam pelas camadas do Transformer. No fim, o modelo gera uma distribuição de probabilidade para o próximo token e repete o processo até completar a resposta.

Sobre memória, em geral o modelo não guarda nada entre interações. Dentro de uma conversa ele mantém o contexto pela janela de contexto, que é o limite de tokens que consegue processar ao mesmo tempo. Quando esse limite é atingido, os tokens mais antigos são descartados para abrir espaço aos novos. A analogia do curso é a lousa de uma sala de aula: o espaço é limitado, então o professor apaga o que escreveu primeiro para continuar escrevendo.

O exemplo mostra isso na prática. Perguntar "Em poucas palavras, o que é Aliança?" gera uma resposta genérica, sobre acordo entre partes. Depois de perguntar "O que é Azeroth?", repetir a pergunta sobre a Aliança faz o modelo responder que é uma das duas principais facções de World of Warcraft, porque a conversa anterior ainda está na janela de contexto. Se a conversa passar do limite, o começo se perde, e os pontos importantes precisam ser reforçados.

Ferramentas como o ChatGPT também oferecem personalização, com memória e instruções personalizadas, que guardam algumas informações entre os chats ou seguem diretrizes definidas pelo usuário.

## 2. Elementos essenciais de um bom prompt

O curso divide um bom prompt em cinco elementos e usa como exemplo a criação de uma história para uma campanha de RPG de mesa.

A instrução é a tarefa em si, dita de forma direta e sem ambiguidade. O contexto traz as informações que ajudam o modelo a entender a situação: no exemplo, uma maldição que impede qualquer um de sair da cidade, moradores desaparecendo, sombras ganhando vida e jogadores que chegaram pouco antes em busca de tesouros. Os exemplos orientam o formato ou o estilo esperado, como sugerir que a história comece com um ataque de sombras e leve a uma taberna onde um contador de histórias fala de uma relíquia perdida. Os dados de entrada são o material específico a ser trabalhado, aqui os personagens do grupo e o vilão encapuzado. O formato da saída define o que se espera da resposta, como o tamanho e a estrutura.

Juntando os cinco, o prompt completo fica assim:

```
Crie uma história inicial para uma campanha de RPG de fantasia, envolvendo um grupo de aventureiros presos em uma cidade amaldiçoada.

A cidade foi tomada por uma maldição que impede qualquer um de sair. Os moradores estão desaparecendo misteriosamente, e as sombras parecem ganhar vida. Os jogadores são aventureiros que chegaram à cidade pouco antes da maldição começar, em busca de tesouros escondidos.

Por exemplo, a história pode começar com os aventureiros sendo atacados por sombras vivas na entrada da cidade, forçando-os a buscar refúgio na taberna local. Lá, eles encontram um velho contador de histórias que fala sobre uma relíquia perdida que pode quebrar a maldição.

Os aventureiros incluem: um ladino sarcástico, um clérigo com uma conexão misteriosa com as sombras, um bárbaro impulsivo e um mago que busca conhecimento proibido. O vilão principal é uma figura encapuzada que manipula a maldição das sombras.

A história deve ter de 2 a 3 parágrafos, começando com uma introdução impactante, seguida pelo primeiro desafio e um gancho final que motive os jogadores a explorar a cidade.
```

Com tudo isso, o modelo devolveu uma história passada na cidade de Nocturnis, com o ataque das sombras, a fuga para a taberna, o contador de histórias e o vilão encapuzado, dentro do formato pedido.

## 3. Engenharia de prompts no dia a dia

A IA já estava presente no cotidiano em recomendações personalizadas e assistentes virtuais, mas a possibilidade de conversar com ela de forma natural facilitou o uso por qualquer pessoa e levou as aplicações para além da área de tecnologia. Hoje ela aparece em atendimento ao cliente, criação de conteúdo, automação de tarefas e até nas áreas jurídica e financeira. Isso torna a engenharia de prompts uma habilidade cada vez mais útil.

O curso traz dois exemplos de uso pessoal e profissional. O primeiro é o planejamento de metas pessoais: um plano de desenvolvimento de 6 meses em escultura em biscuit, com 5 horas semanais disponíveis e R$ 150,00 por mês, pedindo metas específicas e mensuráveis, recursos de aprendizado dentro do orçamento, cronograma semanal, métricas de acompanhamento e possíveis obstáculos com estratégias para superá-los.

O segundo é a preparação para entrevistas de emprego, com uma simulação para o cargo de Arquiteto Pleno. O prompt informa o perfil do candidato, a descrição da vaga, a empresa e o nível de senioridade, e organiza a conversa em passos: o modelo faz uma pergunta, o usuário responde, o modelo dá um feedback detalhado (o que foi bom, o que pode melhorar, sugestões com exemplos e dicas de desempenho) e segue com uma pergunta por vez.

## 4. Cuidados na aplicação de prompts

Como os modelos aprendem com grandes volumes de dados, eles podem repetir vieses e erros presentes nesses dados, o que afeta a qualidade e a imparcialidade das respostas. Por isso organizações e profissionais vêm adotando práticas de IA responsável, que envolvem imparcialidade, confiabilidade, segurança, privacidade, inclusão, transparência e responsabilidade.

Os prompts também podem ser enviesados, quando a pergunta já induz a resposta e limita a diversidade de opiniões. "Por que o café é a melhor bebida de todos os tempos?" assume a conclusão de antemão. A versão imparcial seria "Quais são as vantagens e desvantagens do café em comparação com outras bebidas?".

As alucinações acontecem quando a ferramenta gera informações erradas ou inventadas, muitas vezes tentando preencher lacunas. Um pedido como "Descreva os segredos escondidos no fundo do oceano, onde se encontram criaturas fantásticas" convida o modelo a inventar descobertas que não existem, com uma resposta convincente mas não necessariamente verdadeira. Perguntar pelos "principais estudos sobre a biodiversidade nas regiões mais profundas do oceano" dá uma base mais concreta, e mesmo assim vale verificar o conteúdo.

Em privacidade e segurança, a recomendação é não compartilhar dados pessoais ou confidenciais em prompts. Quando for preciso dar contexto, dá para anonimizar, usando "Pessoa A" no lugar de um nome real, e vale consultar a Política de Privacidade e os Termos de Uso do serviço.

### Conclusão

Este módulo mostrou que um modelo de linguagem não entende o texto como uma pessoa: ele trabalha com tokens, atenção e probabilidades, e só enxerga o que cabe na janela de contexto. Por isso a qualidade da resposta depende bastante do prompt, e vale montar o pedido com instrução, contexto, exemplos, dados de entrada e formato de saída. Também ficam os cuidados de não induzir a resposta na pergunta, conferir o que o modelo afirma e não colocar dados pessoais no prompt.