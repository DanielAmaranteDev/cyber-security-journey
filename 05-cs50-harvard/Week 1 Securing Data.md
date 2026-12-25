# Segurança de Dados (Securing Data)

## Como as Senhas São Armazenadas

Proteger a senha não é só responsabilidade minha, existe outra parte envolvida: o servidor ou app que guarda essa senha para conseguir me autenticar depois.

A forma mais simples (e errada) seria guardar tudo em texto puro (plaintext), um usuário e uma senha por linha:

```
alice:apple
bob:banana
```

Se um atacante conseguir acesso a esse arquivo, ele tem na hora o usuário e a senha de todo mundo, e ainda pode testar essas combinações em outros sites (credential stuffing). Como não dá para garantir que um vazamento nunca vai acontecer, o objetivo é diminuir o estrago quando acontecer.

## Hashing

Hashing: processo de passar a senha por uma função matemática (função de hash) que devolve um valor de tamanho fixo e aparentemente aleatório (o hash). O servidor guarda o hash, nunca a senha.

Um exemplo simplista seria uma função que devolve a posição da primeira letra no alfabeto: `apple` vira 1, `banana` vira 2, `cherry` vira 3. Isso é ruim por dois motivos: entrega uma dica (se o hash é 1, a senha começa com A) e gera ambiguidade (`avocado` também vira 1).

Uma função de hash melhor usa a senha inteira e não deixa nenhum padrão visível:

| Senha | Hash (função antiga, só para exemplo) |
|---|---|
| `apple` | `..ekWXa83dhiA` |
| `banana` | `..ZS4zkCo/P7E` |
| `cherry` | `..rj98gxDTYfM` |

### Como funciona o login com hash

1. No cadastro, eu envio usuário e senha, o servidor calcula o hash da senha, guarda só o usuário e o hash e descarta a senha.
2. No login, eu envio usuário e senha de novo, o servidor passa o que digitei pela mesma função e compara o resultado com o hash guardado.
3. Se os dois hashes forem iguais, estou autenticado.

O hash não deixa o sistema absolutamente seguro, deixa relativamente mais seguro, porque aumenta o custo para o atacante. Também não ajuda se a senha for interceptada antes de virar hash (é aí que entra a criptografia em trânsito, mais abaixo).

### Funções de hash de mão única (one-way)

- Recebem uma entrada de qualquer tamanho e devolvem uma saída de tamanho fixo.
- Não são reversíveis: existem infinitas entradas possíveis para uma quantidade finita de hashes, então várias entradas podem gerar o mesmo hash (colisão). Olhando só para o hash 1, não dá para saber se era `apple` ou `avocado`.
- Em teoria, outra senha com o mesmo hash também entraria na minha conta, mas com hashes longos essa probabilidade é tão pequena que não é uma preocupação.

Funções de hash criptográficas recomendadas hoje: famílias SHA-2 (ex. SHA-256) e SHA-3. Elas também servem para verificar se uma mensagem foi alterada no caminho (integridade).

> Atenção: SHA-2 e SHA-3 são rápidas, o que é ótimo para verificar arquivos e ruim para guardar senhas, porque o atacante também testa rápido. Para senhas, usar uma função feita para ser lenta, na ordem recomendada pela [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html): Argon2id, scrypt, bcrypt (sistemas legados) ou PBKDF2 (quando é exigida conformidade com FIPS).

## Ataques contra Hashes

Mesmo com hash, se o arquivo vazar, ainda é possível tentar descobrir as senhas:

- **Dicionário:** calcular o hash de cada palavra de uma lista e comparar com os hashes vazados.
- **Força bruta:** fazer o mesmo com todas as combinações possíveis (`00000000`, `00000001`, ...).
- **Rainbow table:** tabela com senhas e hashes já calculados com antecedência. O atacante não precisa calcular nada na hora, só comparar. O limite é o espaço, pode exigir terabytes ou petabytes de armazenamento.

O tamanho do hash também conta: a função antiga dos exemplos tem cerca de 18 quintilhões (2⁶⁴) de hashes possíveis, o que já pode ser quebrado com tempo, dinheiro e computação em nuvem. As funções modernas têm um número absurdamente maior. Mas nada disso ajuda se a minha senha for `00000000`, porque ela vai ser uma das primeiras testadas.

## Salting

Problema: a mesma entrada sempre gera o mesmo hash. Se Carol e Charlie usam `cherry`, os dois hashes ficam iguais no arquivo, e só de olhar o atacante já sabe que eles têm a mesma senha. Isso é vazar informação.

Salt: um valor aleatório, diferente para cada usuário, que o servidor escolhe e mistura com a senha antes de calcular o hash. É como jogar uma pitada de sal para mudar o resultado.

| Usuário | Senha | Salt | Hash |
|---|---|---|---|
| Carol | `cherry` | `50` | `50kbbTM.xAinU` |
| Charlie | `cherry` | `49` | `493vg4DKt4MKg` |

- O salt não é secreto, ele fica guardado junto do hash (no exemplo, são os 2 primeiros caracteres). No login, o servidor lê o salt, junta com a senha digitada e refaz o cálculo.
- Com salts diferentes, uma rainbow table pronta deixa de servir e o atacante precisa atacar cada usuário separadamente.
- Um salt de só 2 caracteres acaba se repetindo quando há muitos usuários, por isso os atuais são bem maiores.

### Como é um hash moderno

Além de bem mais longos, os hashes modernos começam com um código entre cifrões que diz qual função foi usada. No Linux eles ficam em `/etc/shadow`. Alguns exemplos:

- `$y$`: yescrypt (padrão em várias distribuições Linux atuais).
- `$6$`: SHA-512 crypt.
- `$2b$`: bcrypt.
- `$argon2id$`: Argon2id.

### O que o NIST recomenda

Quem guarda senhas deve armazená-las de forma resistente a ataques offline, com salt e hash usando uma função própria para senhas. O objetivo é tornar cada tentativa cara para quem roubou o arquivo. A versão atual do guia ([SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators)) pede salt de pelo menos 32 bits e um custo de cálculo tão alto quanto for viável.

### Sinal de alerta: "Esqueci minha senha"

Se eu clico em "esqueci minha senha" e o site me envia a senha original por e-mail, ele consegue ler a minha senha, ou seja, não está guardando só o hash. O certo é enviar um link para criar uma nova. Nesse caso, o melhor é parar de usar o site e trocar essa senha em qualquer outro lugar onde eu a tenha usado.

## Criptografia

Criptografia: prática e estudo de proteger dados, tanto em trânsito (indo de um ponto a outro) quanto em repouso (guardados no meu dispositivo).

### Códigos

Trocam palavras ou frases inteiras por palavras-código, usando um livro de códigos (codebook) que as duas partes têm.

- Codificar (encode): plaintext → codetext.
- Decodificar (decode): codetext → plaintext.

O problema é que é trabalhoso e, se o livro for roubado, todas as mensagens passadas e futuras ficam expostas.

### Cifras

São algoritmos que trabalham em um nível mais baixo, letra por letra ou bit por bit. Um exemplo histórico é a máquina Enigma, usada pelos alemães na Segunda Guerra.

- Cifrar (encipher) ou criptografar (encrypt): plaintext → ciphertext.
- Decifrar (decipher) ou descriptografar (decrypt): ciphertext → plaintext.

### Chaves

A chave é um número muito grande que configura a cifra, para que o meu uso do algoritmo seja diferente do uso de outra pessoa.

O algoritmo deve ser público, bem documentado e testado, e só a chave deve ser secreta. Esconder o algoritmo não é boa prática, a segurança tem que vir da matemática e do tamanho da chave.

Pelo mesmo motivo, nunca inventar a própria criptografia: usar bibliotecas e padrões já testados por especialistas.

### Hash x Criptografia

| | Hash | Criptografia |
|---|---|---|
| Reversível? | Não, descarta informação | Sim, com a chave certa |
| Usa chave? | Não | Sim |
| Para que serve | Guardar senhas, verificar integridade | Proteger mensagens e arquivos que preciso ler depois |

## Criptografia Simétrica (Chave Secreta)

Quem envia e quem recebe usam a mesma chave, tanto para criptografar quanto para descriptografar.

### Cifra de César

Cifra de rotação: cada letra anda um número fixo de posições no alfabeto, e esse número é a chave.

- Chave 1: `A` vira `B`, `B` vira `C`, `Z` volta para `A` (`SEGURO` vira `TFHVSP`).
- Chave 13: `A` vira `N`. É o ROT13, usado na internet para esconder spoilers, não para segurança.
- Chave 26: não muda nada, dá a volta completa no alfabeto.

Para descriptografar é só fazer o contrário, subtraindo a chave.

Não é segura: só existem 25 chaves úteis, dá para testar todas com papel e caneta. Tentar quebrar cifras assim se chama criptoanálise (cryptanalysis).

### Algoritmos reais

- **AES:** o padrão atual.
- **Triple DES (3DES):** ainda aparece em sistemas antigos.

> Atualização: o NIST [não permite mais usar 3DES para criptografar](https://csrc.nist.gov/news/2023/nist-to-withdraw-sp-800-67-rev-2) desde o fim de 2023, só para ler dados que já estavam protegidos com ele. Hoje, usar AES.

### O problema da chave compartilhada

As duas partes precisam ter a mesma chave, mas como combinar essa chave com um site que estou visitando pela primeira vez? Para enviar a chave com segurança eu já precisaria de uma conexão segura. É o problema do ovo e da galinha, e quem resolve é a criptografia assimétrica.

## Criptografia Assimétrica (Chave Pública)

Cada pessoa tem um par de chaves, geradas pelo próprio dispositivo e relacionadas matematicamente:

- **Chave pública:** posso divulgar para qualquer um (site, assinatura de e-mail, redes sociais).
- **Chave privada:** fica só comigo, nunca é compartilhada.

Quem quer me enviar uma mensagem criptografa com a minha chave pública, e só a minha chave privada consegue descriptografar.

### RSA

Um dos algoritmos mais conhecidos. A segurança vem de que multiplicar dois números primos enormes é fácil, mas descobrir quais eram os primos a partir do resultado é extremamente difícil.

1. O computador escolhe dois primos muito grandes, `p` e `q`, e calcula `n = p × q`.
2. A partir deles, gera a chave pública (`e`) e a chave privada (`d`).
3. Para criptografar a mensagem `m`: `c = mᵉ mod n`.
4. Para descriptografar: `m = cᵈ mod n`.

`mod` é o resto da divisão.

### Troca de Chaves (Diffie-Hellman)

Permite que Alice e Bob cheguem ao mesmo segredo sem nunca enviá-lo pela internet:

1. Os dois combinam publicamente um número `g` e um primo grande `p`.
2. Alice escolhe um número privado `a` e envia `A = gᵃ mod p`.
3. Bob escolhe um número privado `b` e envia `B = gᵇ mod p`.
4. Alice calcula `Bᵃ mod p` e Bob calcula `Aᵇ mod p`. Os dois chegam ao mesmo valor `s = gᵃᵇ mod p`.

Exemplo com números pequenos: `g = 5`, `p = 23`, `a = 6` e `b = 15`. Alice envia 8, Bob envia 19, e os dois chegam ao segredo 2.

Quem intercepta vê `g`, `p`, `A` e `B`, mas não consegue calcular `s` na prática. Esse segredo vira a chave de uma cifra simétrica, como o AES. É a ideia por trás do HTTPS: a parte assimétrica resolve o início da conversa e a simétrica, que é mais rápida, protege o resto.

## Assinaturas Digitais

Servem para provar que fui eu que assinei um documento e que ele não foi alterado. Aqui a lógica das chaves se inverte: assino com a privada e verificam com a pública.

Para assinar:

1. Calculo o hash do documento (assim o tamanho dele não importa).
2. Uso minha chave privada nesse hash, e o resultado é a assinatura.
3. Envio o documento e a assinatura.

Para verificar:

1. Quem recebe calcula o hash do documento com a mesma função.
2. Usa a minha chave pública para recuperar o hash que está na assinatura.
3. Se os dois forem iguais, o documento foi assinado com a minha chave privada e não mudou.

Algoritmos comuns: RSA, DSA e ECDSA (os detalhes da verificação mudam de um para outro, mas a ideia é a mesma).

Diferente da assinatura no papel, não dá para copiar ou imitar, desde que a chave privada não seja roubada. E quem verifica precisa confiar que a chave pública é mesmo minha, por isso existem entidades que confirmam de quem é cada chave.

A assinatura não esconde o conteúdo, ela só garante autoria e integridade.

## Passkeys

Implementação do padrão WebAuthn (web authentication) que usa assinaturas digitais para substituir as senhas.

No cadastro:

1. Confirmo que sou eu no dispositivo (digital, rosto ou PIN).
2. O dispositivo gera um par de chaves exclusivo para aquele site.
3. O site recebe só o meu usuário e a chave pública, a privada fica comigo.

No login:

1. O site envia um desafio (challenge), um valor aleatório.
2. Meu dispositivo assina o desafio com a chave privada.
3. O site verifica a assinatura com a chave pública que guardou.

Não existe senha para lembrar, reutilizar ou vazar. O cuidado é não perder o acesso aos dispositivos, por isso as passkeys podem ser sincronizadas pela nuvem (Apple, Google, Microsoft).

## Criptografia em Trânsito e de Ponta a Ponta

### Em trânsito (in transit)

Os dados são criptografados enquanto viajam entre mim e o serviço (ex. HTTPS). Isso impede que alguém no meio do caminho leia, mas o próprio serviço continua tendo acesso.

Exemplo: Alice tem uma conexão segura com o Gmail e Bob também, mas isso não significa que a conexão entre Alice e Bob é segura. O Gmail está no meio e tecnicamente consegue ler as mensagens.

### De ponta a ponta (end-to-end)

Só quem envia e quem recebe consegue ler. O serviço no meio vê apenas o ciphertext. Exemplos: WhatsApp e iMessage.

É uma garantia mais forte, mas o serviço precisa oferecer (e às vezes é preciso ativar). Nem sempre é do interesse da empresa, já que ela perde o acesso aos dados.

## Exclusão de Arquivos

Quando apago um arquivo e esvazio a lixeira, ele normalmente não é apagado de verdade. O sistema só esquece onde ele estava e marca aquele espaço como livre. Os 0s e 1s continuam lá até serem sobrescritos por outros arquivos, então partes dele ainda podem ser recuperadas.

### Exclusão segura

É sobrescrever os bits do arquivo com 0s, com 1s ou com valores aleatórios.

Em SSDs e pendrives isso não é garantido: partes do dispositivo se desgastam, e o firmware pode deixar de permitir alterações nelas, mantendo os dados antigos ali. Por isso a melhor defesa é criptografar o disco desde o primeiro uso.

## Criptografia em Repouso (Full-Disk Encryption)

Criptografa tudo o que está guardado no dispositivo. Os dados só são descriptografados quando eu entro com senha, digital ou rosto. Bloqueado ou desligado, o disco parece só um monte de 0s e 1s aleatórios.

Exemplos: BitLocker (Windows), FileVault (macOS) e LUKS (Linux).

- Se o notebook for roubado bloqueado, o ladrão pode até apagar e vender, mas não ler os dados.
- Se eu vender ou doar o aparelho, os dados já estão protegidos, desde que a senha seja forte.
- O lado ruim é que, se eu perder a senha (e a chave de recuperação), perco meus dados também (de novo, usabilidade x segurança).

### Ransomware

É o lado mau da mesma tecnologia: o atacante invade o sistema, criptografa todos os dados e cobra um resgate, normalmente em criptomoeda, para entregar a chave. Hospitais, prefeituras, empresas e universidades são alvos comuns, e pagar não garante receber a chave.

Defesa: manter backups fora do alcance do sistema (desconectados da rede) e testar a restauração.

## Computação Quântica

Um bit é 0 ou 1. Um qubit pode representar os dois estados ao mesmo tempo, então 2 qubits representam 4 estados, 3 representam 8 e 32 representam cerca de 4 bilhões.

A ameaça: a segurança de hoje depende de o ataque demorar demais. Se um atacante tiver um computador quântico potente antes de nós, parte dessas garantias cai.

> Atualização: o maior risco é para a criptografia assimétrica (RSA, Diffie-Hellman, ECDSA). AES e as funções de hash atuais são bem menos afetadas. O NIST já publicou padrões pós-quânticos em 2024 (ML-KEM, ML-DSA e SLH-DSA) e, no [plano de transição](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), os algoritmos vulneráveis passam a ser desaconselhados depois de 2030 e proibidos depois de 2035.

## Para lembrar

- Senha nunca se guarda em texto puro: guarda-se o hash, com um salt diferente para cada usuário.
- Hash é de mão única; criptografia é reversível com a chave.
- Para senhas, usar funções lentas (Argon2id, scrypt, bcrypt), não SHA-256 puro.
- Se um site me envia a minha senha original por e-mail, ele não é seguro.
- O algoritmo é público, a chave é secreta. Nunca inventar a própria criptografia.
- Simétrica = mesma chave dos dois lados (AES); assimétrica = par de chaves pública e privada (RSA).
- Criptografar para alguém = chave pública da pessoa; assinar = minha chave privada.
- Em trânsito, o serviço ainda pode ler; de ponta a ponta, só quem envia e quem recebe.
- Esvaziar a lixeira não apaga o arquivo de verdade: ativar a criptografia de disco desde o primeiro uso.
