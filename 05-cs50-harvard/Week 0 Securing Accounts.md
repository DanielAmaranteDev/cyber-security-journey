# Segurança de Contas (Securing Accounts)

## Autenticação e Autorização

Analogia: Uma chave e uma casa, quem possui a chave tem acesso à casa.

Autenticação: processo digital de provar quem eu sou, mas isso por si só não é suficiente para manter um sistema seguro, não é porque eu sou eu que deveria ter acesso a toda a sua casa, talvez eu devesse ter acesso apenas à entrada ou algo mais específico, um acesso mais restrito (provar quem sou eu).

Autorização: Diz respeito se devemos ter acesso ou não a algo depois de provar que eu sou eu, e que eu deveria de fato ter acesso à porta pela qual acabei de passar (provar que eu posso).

## Usuários e Senhas

Usernames: São públicos (um nome, um apelido ou, mais comum, um endereço de e-mail).

Passwords: Devem ser privadas, únicas e distintas e é essa senha que permite que eu me autentique, demonstre quem eu realmente sou.

Ou seja, se eu de fato inserir uma senha e um nome de usuário ambos associados um ao outro, nesse caso, eu de fato sou eu.

Essa senha deve ser uma boa senha.

## Ataques de Dicionário e Força Bruta

Não estar em um dicionário, existe uma ameaça de ataque de dicionário "Dictionary Attacks". Um hacker que quer entrar em uma conta poderia começar a digitar aleatoriamente para tentar descobrir minha senha, mas seria muito mais fácil usar um dicionário para testar uma por uma ou várias dessas combinações, incluir números, letras, pontuações ou algo nesse sentido dificulta quem está tentando invadir, mesmo assim, ainda estou vulnerável ao que chamamos de brute-force attacks, uso de um software para tentar digitalmente todas as senhas possíveis, mais comuns, de dicionários e etc... Aqui se a senha for curta demais, mesmo que com números, símbolos ou letras aleatórias, o tamanho da senha define exatamente qual o nível de dificuldade que um brute-force vai ter.

### Quantas possibilidades existem?

Uma senha de 4 dígitos tem 10.000 possibilidades (10 × 10 × 10 × 10 = 10⁴, de 0000 a 9999), se pensar nisso numericamente falando parece muito, mas um software testa isso em pouquíssimo tempo (menos de 1 segundo).

Um exemplo de código brute force simplista para uma senha de 4 dígitos em [crack_4_digitos.py](brute-force%20exemplos%20week%200/crack_4_digitos.py).

Uma senha de 4 dígitos mas agora com letras, temos 26 letras no alfabeto (em inglês) de A a Z, isso nos dá 26 possibilidades para o primeiro dígito, 26 para o segundo, 26 para o terceiro e 26 para o quarto, ou, 26⁴, mas se for possível usar letras maiúsculas, esse número dobra 52⁴, isso daria aproximadamente 7 milhões de possibilidades (menos de 10 segundos).

Um exemplo de código brute force simplista para uma senha de 4 dígitos mas agora usando letras maiúsculas e minúsculas em [crack_4_digitos_letras.py](brute-force%20exemplos%20week%200/crack_4_digitos_letras.py).

Uma senha agora contendo letras, números e pontuação seria 94⁴ (usando como referência o teclado dos EUA: 26 minúsculas + 26 maiúsculas + 10 dígitos + 32 símbolos), ou seja, 94 possibilidades para o primeiro, 94 para o segundo, para o terceiro e para o quarto, isso daria aproximadamente 78 milhões de possibilidades.

Um exemplo de código brute force simplista para uma senha de 4 dígitos mas agora usando letras maiúsculas e minúsculas, dígitos e pontuações em [crack_4_digitos_letras_pontuações.py](brute-force%20exemplos%20week%200/crack_4_digitos_letras_pontuações.py).

O ideal então é uma senha de 8 caracteres, pois se existem 94 possibilidades mas 8 caracteres no total isso daria 94⁸, ou seja, aproximadamente 6 quatrilhões de possibilidades.

| Tipo de senha | Cálculo | Possibilidades |
|---|---|---|
| 4 dígitos (0-9) | 10⁴ | 10.000 |
| 4 letras (A-Z, a-z) | 52⁴ | ~7 milhões |
| 4 caracteres (letras, dígitos e símbolos) | 94⁴ | ~78 milhões |
| 8 caracteres (letras, dígitos e símbolos) | 94⁸ | ~6 quatrilhões |

A lógica é sempre a mesma: cada caractere a mais (e cada tipo de caractere a mais) aumenta o custo para o atacante. Segurança aqui é um jogo de recursos: o objetivo é que o adversário fique sem tempo, energia ou dinheiro antes de conseguir quebrar a senha.

Mas uma senha de 8 dígitos na grande maioria das vezes é difícil de lembrar, é importante manter o equilíbrio entre usabilidade e segurança, por isso muitos desenvolvedores ainda usam as senhas de 4 dígitos, porque o objetivo é que o usuário volte várias vezes, então em alguns casos a segurança fica de lado e eles preferem a usabilidade.

Se aumentar a possibilidade do usuário perder ou esquecer a senha com frequência eles podem simplesmente parar de usar.

## Recomendações do NIST

O que pode ser feito então para se proteger dos ataques de força bruta?

Nos EUA existe o National Institute of Standards and Technology (NIST), eles compartilham recomendações de segurança (guia SP 800-63B, voltado a autenticação). Algumas delas:

- **Tamanho mínimo:** senhas ("memorized secrets") devem ter pelo menos 8 caracteres.
- **Permitir senhas longas:** o sistema deve aceitar senhas de pelo menos 64 caracteres, com todos os caracteres ASCII imprimíveis, espaço e também Unicode (acentos, emojis). Isso permite usar uma frase longa e fácil de lembrar, que resiste tanto a dicionário quanto a força bruta.
- **Bloquear senhas fracas conhecidas:** o sistema deve comparar a senha escolhida com uma lista de senhas comuns, esperadas ou comprometidas, como:
  - senhas de vazamentos anteriores (funcionam como um "dicionário" pronto para o atacante);
  - palavras de dicionário;
  - caracteres repetidos ou sequenciais (ex. `aaaaaa`, `1234abcd`, `0000`);
  - palavras do contexto, como o nome do serviço ou o próprio username (ex. "gmailsenha").
- **Sem dicas e perguntas secretas:** não guardar dicas de senha nem pedir informações como "qual o nome do seu primeiro pet?". Essas respostas costumam ser fáceis de descobrir em redes sociais.
- **Sem troca periódica obrigatória:** não forçar a troca de senha a cada X meses. Na prática o usuário só faz o mínimo (`senha1` → `senha2` → `senha3`), o que é previsível, e acaba esquecendo a senha nova.
- **Limitar tentativas (rate limiting):** limitar o número de tentativas de login que falham.

> Atualização: a revisão mais recente do guia (SP 800-63B-4, 2025) subiu o mínimo para 15 caracteres quando a senha é o único fator de autenticação (8 continua valendo quando usada junto com 2FA) e reforça que o sistema não deve exigir regras de composição (ex. "pelo menos um símbolo").

### Rate Limiting

É o bloqueio temporário depois de várias tentativas erradas, como no celular, que trava após 10 senhas incorretas. A ideia é que, depois de tantos erros, é mais provável ser outra pessoa tentando entrar do que eu.

O objetivo não é impedir o ataque, e sim desacelerar o atacante: o brute force que testaria 10.000 senhas em menos de 1 segundo passa a levar horas ou dias, já que o tempo de espera aumenta a cada bloqueio (1 min, 5 min, 10 min...) e o aparelho pode até se apagar sozinho. Isso aumenta o custo e o risco para o atacante, até ele desistir. O lado ruim é que eu mesmo posso me trancar para fora (de novo, usabilidade x segurança).

## Autenticação de Dois Fatores (2FA / MFA)

Além do primeiro fator (a senha), é exigido pelo menos mais um fator para entrar. Os fatores precisam ser de tipos diferentes:

- **Conhecimento:** algo que eu sei (senha, PIN).
- **Posse:** algo que eu tenho (celular, app autenticador, token/key fob, chave USB). Reduz muito a ameaça: em vez de qualquer pessoa na internet, só quem estiver fisicamente perto de mim poderia obter esse fator.
- **Inerência:** algo que eu sou, ou seja, biometria (digital, rosto).

Diferente de "two-step" (verificação em duas etapas), que às vezes é só duas coisas do mesmo tipo, como duas senhas. 2FA de verdade combina tipos diferentes.

### One-Time Password (OTP)

Senha de uso único, normalmente um código de 6 dígitos que muda a cada poucos segundos, enviado por SMS, gerado por um app autenticador ou por um token físico sincronizado com o servidor.

Nem todo OTP é igualmente seguro: preferir um app autenticador (ou chave física) em vez de SMS, por causa do SIM swapping.

### SIM Swapping

A operadora associa meu número de telefone ao identificador do meu chip (SIM). Um atacante pode, usando engenharia social e meus dados pessoais, convencer a operadora de que é eu e transferir meu número para o chip dele. A partir daí, todos os SMS (incluindo os códigos de 2FA) vão para ele.

## Outras Ameaças

### Keylogging

Malware que registra tudo o que eu digito e envia para um servidor do atacante. Assim ele obtém minha senha e, se for rápido o suficiente, até o código de 2FA antes de eu apertar Enter.

Defesa: evitar fazer login em computadores que não são meus (lan house, laboratório, computador de amigo) e não ter software suspeito instalado (antivírus continua importante).

### Credential Stuffing

Usar listas de usernames e senhas já vazadas de um site para tentar entrar em outros sites. Não é dicionário nem força bruta: o atacante aposta que a pessoa reutiliza a mesma senha. Se eu uso a mesma senha em vários sites, basta um deles vazar para todos ficarem expostos.

Defesa: uma senha diferente para cada site/app (o username pode repetir).

### Engenharia Social

Ataque humano, não técnico: criar uma situação em que a vítima confia em quem pede e entrega a informação (ex. um "professor" pedindo para escrever a senha num papel, uma ligação ou e-mail pedindo dados). A defesa é ter um ceticismo saudável e perguntar sempre: por que essa pessoa precisa dessa informação?

Com IA, existem deepfakes de voz e vídeo, então não usar autenticação por voz ("minha voz é minha senha") quando houver alternativa melhor.

### Phishing

Engenharia social pela via técnica: e-mails, mensagens e sites falsos que imitam serviços conhecidos (PayPal, Google, banco) para me fazer clicar num link e digitar meus dados. Também aparece em posts de redes sociais que "pescam" respostas de perguntas secretas (ex. "comente sua música favorita da infância").

Defesas:

- Conferir a URL na barra de endereço.
- Passar o mouse sobre o link para ver o destino real antes de clicar.
- Em vez de clicar em links de e-mail, abrir uma nova aba e digitar o endereço manualmente (ex. `paypal.com`).

Um site falso mais sofisticado pode até pedir o código de 2FA e repassá-lo em tempo real ao site verdadeiro.

### Machine-in-the-Middle

Entre mim e o site existem várias máquinas (roteadores, servidores de provedores, da universidade, da minha casa) por onde meus dados passam. Se alguma delas for maliciosa, pode ler ou guardar o que trafega. A defesa é a criptografia (tema da aula sobre proteção de dados).

## Defesas

Grande parte do problema somos nós: escolhemos senhas fracas, reutilizamos e anotamos em post-its ou num `senhas.txt` na área de trabalho. As ferramentas abaixo ajudam a equilibrar usabilidade e segurança.

### Single Sign-On (SSO)

Fazer login num site usando uma conta que já tenho em outro ("Entrar com Google", "Entrar com Facebook"). Sou redirecionado para o site do Google/Facebook, digito minha senha lá, e o site terceiro recebe só a confirmação de quem eu sou, nunca a minha senha.

Vantagens: menos uma conta e uma senha para lembrar, e o site herda a segurança da minha conta principal (senha forte e 2FA).

### Gerenciadores de Senhas

Software que guarda todas as minhas senhas, gera senhas fortes e únicas para cada site e preenche automaticamente. Também ajuda contra phishing: ele lembra a URL de cada senha e não preenche num site falso.

O ponto fraco é ficar com "todos os ovos numa cesta só": preciso proteger o gerenciador com uma senha mestra muito forte (e 2FA). Se eu perder essa senha, posso perder acesso a tudo. Para a maioria das pessoas (quem reutiliza ou usa senhas fracas), ainda é um ganho.

Exemplos integrados ao sistema: iCloud Keychain (Apple), Gerenciador de Senhas do Google, Gerenciador de Credenciais (Microsoft).

Dica: começar pelas contas mais importantes (e-mail, banco, saúde) e ir migrando aos poucos.

### Passkeys

Alternativa às senhas que está se tornando comum. Ao me cadastrar, meu computador ou celular gera um par de chaves (uma privada e uma pública, relacionadas matematicamente) e usa esse par para me autenticar automaticamente nas próximas vezes, normalmente confirmando com biometria. Não preciso lembrar de nada, e as chaves são sincronizadas entre meus dispositivos. Por usarem criptografia de chave pública, também resistem a phishing e vazamentos (o site guarda só a chave pública).

## Para lembrar

- Autenticação = provar quem eu sou; autorização = provar o que eu posso acessar.
- Tamanho é o que mais pesa contra força bruta: 10⁴ vs 94⁸ é a diferença entre milissegundos e quatrilhões de tentativas.
- Evitar palavras de dicionário, sequências, senhas vazadas e informações pessoais.
- Uma senha diferente para cada site (contra credential stuffing).
- Ativar 2FA e preferir app autenticador ou chave física em vez de SMS (SIM swapping).
- Desconfiar de links, pedidos e telas de login (engenharia social e phishing).
- Usar gerenciador de senhas com uma senha mestra forte, e passkeys quando disponíveis.
- Segurança é sempre um equilíbrio entre usabilidade e segurança: aumentar o custo para o atacante sem tornar a conta impossível de usar.
