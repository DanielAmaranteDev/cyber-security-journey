Analogia: Uma chave e uma casa, quem possui a chave tem acesso a casa

Autenticação: processo digital de provar quem eu sou, mas isso por si só não é suficiente para manter um sistema seguro, não é porque eu sou eu que deveria ter acesso a toda a sua casa, talvez eu devesse ter acesso a apenas a entrada ou algo mais específico, um acesso mais restrito (provar quem sou eu)

Autorização: Diz respeito se devemos ter acesso ou não a algo depois de provar que eu sou eu, e que eu deveria de fato ter acesso a porta a qual acabei de passar (provar que eu posso)

usernames: São públicos
passwords: devem ser privadas, únicas e distintas e é essa senha que permite que eu me autentique, demonstre quem eu realmente sou

ou seja, se eu de fato, inserir uma senha e um nome de usuário ambos associados um a outro, nesse caso, eu de fato sou eu

essa senha deve ser uma boa senha

Não estar em um dicionário, existe uma ameaça de ataque de dicionário "Dictionary Attacks". Um hacker que quer entrar em uma conta poderia começar a digitar aleatoriamente para tentar descobrir minha senha, mas seria muito mais fácil usar um dicionário para testar uma por uma ou várias dessas combinações, incluir numeros, letras, pontuações ou algo nesse sentido dificulta quem está tentando invadir, mesmo assim, ainda estou vulnerável ao que chamamos de brute-force attacks, uso de um software para tentar digitalmente todas as senhas possíveis, mais comuns, de dicionários e etc... Aqui se a senha for curta demais, mesmo que com números, símbolos ou letras aleatórias, o tamanho da senha define exatamente qual o nível de dificuldade que um brute-force vai ter

uma senha de 4 digítos tem 10.000 possibilidades, se pensar nisso numericamente falando parece muito, mas um software testa isso em pouquíssimo tempo (menos de 1 segundo)

um exemplo de código brute force simplista para uma senha de 4 digítos em .\05-cs50-harvard\crack_4_digitos.py

uma senha de 4 dígitos mas agora com letras, temos 26 letras no alfabeto (em inglês) de A a Z isso nos dá 26 possibilidades para o primeiro dígito, 26 para o segundo, 26 para o terceiro e 26 para o quarto, ou, 26⁴, mas se for possível usar letras maiúsculas, esse número dobra 52⁴, isso daria aproximadamente 7 milhões de possibilidades (menos de 10 segundos)

um exemplo de código brute force simplista para uma senha de 4 digítos mas agora usando letras maiusculas e minusculas em .\05-cs50-harvard\crack_4_digitos_letras.py

uma senha agora contendo letras, números e pontuação seria 94⁴ (usando como referência o teclado dos EUA) ou seja, 94 possibilidades para o primeiro, 94 para o segundo, para o terceiro e para o quarto, isso daria aproximadamente 78 milhões de possibilidades

um exemplo de código brute force simplista para uma senha de 4 digítos mas agora usando letras maiusculas e minusculas, digitos e pontuações em .\05-cs50-harvard\crack_4_digitos_letras_pontuações.py

o ideal então é uma senha de 8 caracteres, pois se existem 94 possibilidades mas 8 caracteres no total isso daria 94⁸, ou seja, aproximadamente 6 quatrilhões de possibilidades

mas uma senha de 8 dígitos na grande maioria das vezes é difícil de lembrar, é importante manter o equilíbrio entre usabilidade e segurança, por isso muitos desenvolvedores ainda usam as senhas de 4 digítos, porque o objetivo é que o usuário volte várias vezes, então em alguns casos a segurança fica de lado e eles preferem a usabilidade

se aumentar a possibilidade do usuário perder ou esquecer a senha com frequência eles podem simplesmente parar de usar

o que pode ser feito então para se proteger dos ataques de força bruta ?

nos EUA existe a National Institute of Standards and Technology (NIST) eles compartilham recomendações de segurança 


