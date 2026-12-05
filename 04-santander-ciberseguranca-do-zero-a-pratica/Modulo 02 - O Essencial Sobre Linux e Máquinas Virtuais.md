## O que é um sistema operacional (SO)

Sitema Operacional é um software ou conjunto de softwares que tem a função de gerenciar e administrar os recursos de um sistema. Esses recursos são: Componentes de Hardware, sistemas de arquivos, programas de terceiros, etc.

# Principal função

Estabelecer uma interface entre o hardware e o usuário

# Kernel ou núcleo do sistema operacional

O Kernel é a ponte entre o usuário e o hardware, o kernel compõe a parte central do SO e responde por tarefas cruciais como: 

* Estabelecer a camada de abstração de baixo nível (linguagem de máquina, como o hardware)
* Gerenciar recursos como processador, RAM, sistema de arquivos e dispositivos de entrada e saída
* Gerenciar processos (execução) de programas
* Gerenciar o uso de dispositivos, memória do sistema e programas, definindo quais têm prioridade

## Diferença entre um SO e um Kernel

O Kernel é o núcleo do sistema e o SO é o sistema completo (incluindo o kernel), seria como um carro e um motor, o carro é o sistema operacional e o kernel é o motor desse carro, o kernel sozinho não serve para o usuário final, ele precisa de uma interface, programas, ferramentas, instaladores, etc.

## O que é o linux

O linux é um dos sistemas operacionais mais populares e é amplamente utilizado no segmento de servidores e por desenvolvedores de software. O kernel (nucleo) do linux começou a ser desenvolvido por Linus Torvalds em 1991 inspirado no Unix, um outro SO criado nos anos 70. O desenvolvimento inicial do kernel do Linux começou ainda quando Linus estava na faculdade em Helsinki na Finlândia.

O linux, mais especificamente o kernel do sistema operacional, não é suportado por uma empresa individual, mas sim por uma comunidade internacional de desenvolvedores. O kernel do Linux está disponível gratuitamente e pode ser usado por qualquer pessoa, sem restrições.

O kernel do Linux é mantido pela Linux Foundation, que é uma organização sem fins lucrativos. Para manter o kernel atualizado e implementar melhorias, a fundação é mantida por doações de grandes empresas que utilizam o linux em seus produtos ou serviços.

https://linuxfoundation.org/

#Distribuições

Uma distribuição Linux é um pacote que consiste em um kernel linux, mais uma seleção de aplicativos mantidos por uma empresa ou uma comunidade de usuários, o objetivo de uma distro é otimizar o kernel e os aplicativos que rodam no sistema operacional para um determinado tipo de uso ou grupo de usuários

Basicamente uma empresa (fundação) pega o Linux (Kernel) e adiciona elementos para torná-lo semelhante a um Sistema Operacional

# Sistemas embarcados

Os sistemas embarcados são uma combinação de hardware e software projetados para cumprir uma função específica dentro de um sistema maior. Normalmente fazem parte de outros dispositivos e ajudam a controlá-los. Podem ser encontrados em aplicações automotivas, médicas e até militares. O android é um sistema operacional móvel desenvolvido principalmente pelo Google. A empresa inicialmente criou um sistema operacional destinado a rodar em câmeras digitais.

## Diferenças entre Linux Desktop e Linux Server

Modelo Cliente-Servidor

O modelo cliente-servidor é uma estrutura de aplicação que distribui as tarefas e cargas de trabalho entre os fornecedores de um recurso ou serviço, chamados de servidores, e os dispositivos ou programas que solicitam esses serviços, chamados de clientes.

Na prática, isso significa que um servidor disponibiliza recursos, como páginas de sites, arquivos, bancos de dados ou aplicações, enquanto os clientes fazem solicitações para acessar esses recursos. Por exemplo, quando você acessa um site pelo navegador, seu computador atua como cliente, enquanto o computador que hospeda o site atua como servidor, recebendo sua solicitação e enviando a página solicitada.

Linux Desktop

O Linux Desktop é voltado para o uso cotidiano de pessoas que interagem diretamente com o computador. Seu principal objetivo é oferecer um ambiente gráfico, no qual o usuário pode executar tarefas por meio de janelas, ícones, menus e aplicativos, sem precisar utilizar comandos no terminal o tempo todo.

É utilizado para atividades como navegar na internet, estudar, trabalhar com documentos, assistir a vídeos, programar e executar outros programas. Por isso, normalmente possui uma interface gráfica completa, além de aplicativos e recursos que facilitam a experiência do usuário.

Algumas distribuições bastante conhecidas são Ubuntu Desktop, Linux Mint e Fedora Workstation.

Linux Server

O Linux Server é voltado para administrar e disponibilizar serviços a outros computadores ou dispositivos por meio de uma rede. Diferentemente do Desktop, seu foco não é oferecer uma interface visual para o uso cotidiano, mas executar serviços de maneira estável, contínua e eficiente.

Ele pode ser utilizado para hospedar sites, armazenar arquivos, gerenciar bancos de dados, executar aplicações, controlar redes e disponibilizar serviços para diversos usuários ao mesmo tempo.

Por esse motivo, muitas instalações de Linux Server não possuem interface gráfica, sendo administradas principalmente por meio do terminal, geralmente com acesso remoto utilizando o protocolo SSH. Essa configuração reduz o consumo de recursos do computador e permite que eles sejam direcionados à execução dos serviços.

Algumas distribuições utilizadas em servidores são Ubuntu Server, Debian e Red Hat Enterprise Linux.

Principal diferença

A principal diferença entre Linux Desktop e Linux Server está na finalidade de cada um. Enquanto o Linux Desktop é desenvolvido e configurado para facilitar a interação direta de uma pessoa com o computador, o Linux Server é configurado para fornecer serviços e recursos a outros dispositivos, normalmente por meio de uma rede.

É importante entender que eles não são necessariamente sistemas operacionais completamente diferentes. Ambos utilizam o Linux e podem compartilhar muitas das mesmas tecnologias. A diferença está principalmente nos programas instalados, nas configurações e na forma como cada sistema é utilizado. Inclusive, um Linux Desktop pode funcionar como servidor, assim como um Linux Server pode receber uma interface gráfica, caso seja necessário.

# Manipulando Arquivos no Linux

Anotações do curso sobre navegação pelo sistema de arquivos, uso do root, gerenciamento de usuários, criação de usuários em lote com script, grupos e permissões.

## Navegando pelo sistema de arquivos

No Linux, arquivos e diretórios ficam em uma hierarquia que começa na raiz (`/`).

| Símbolo | Significado |
|---|---|
| `/` | Diretório raiz do sistema |
| `~` | Diretório pessoal do usuário |
| `.` | Diretório atual |
| `..` | Diretório acima do atual (diretório pai) |

### Navegação

| Comando | Função |
|---|---|
| `pwd` | Mostra o caminho completo do diretório atual |
| `ls` | Lista os arquivos e diretórios do local atual |
| `ls -la` | Lista também os itens ocultos, em formato detalhado |
| `ls \| more` | Mostra a listagem por partes; `Enter` avança uma linha e `q` sai |
| `cd nome_da_pasta` | Entra em um diretório |
| `cd ..` | Volta para o diretório pai |
| `cd /` | Vai para a raiz do sistema |
| `cd ~` ou `cd` | Vai para o diretório pessoal do usuário |
| `cat arquivo` | Exibe o conteúdo de um arquivo |

O `|` (*pipe*) passa a saída de um comando como entrada do próximo; é assim que o `more` exibe a listagem do `ls` aos poucos.

Os caminhos podem ser absolutos ou relativos:

- **Absolutos:** começam em `/` e indicam o caminho completo, independentemente do diretório atual. Exemplo: `/home/usuario/Downloads`.
- **Relativos:** partem do diretório atual. Exemplo: `Downloads`, se eu já estiver em `/home/usuario`.

### Criação e remoção

| Comando | Função |
|---|---|
| `touch arquivo.txt` | Cria um arquivo vazio ou, se já existir, atualiza sua data de modificação |
| `mkdir pasta` | Cria um diretório |
| `rmdir pasta` | Remove um diretório vazio |
| `rm arquivo.txt` | Remove um arquivo |

**Atenção:** o `rm` apaga direto, sem passar pela lixeira, então vale conferir o caminho antes de executar. A opção `-r` remove diretórios e todo o conteúdo deles, e a `-f` força a remoção sem pedir confirmação. Juntas ficam `rm -rf`, a combinação mais perigosa.

### Pesquisa de arquivos

O `find` procura arquivos e diretórios a partir do local informado:

```bash
find . -name "arquivo.txt"   # a partir do diretório atual
find ~ -name "*.pdf"         # arquivos .pdf dentro do diretório pessoal
```

| Opção | Função |
|---|---|
| `-name` | Pesquisa pelo nome, diferenciando maiúsculas de minúsculas |
| `-iname` | Pesquisa pelo nome, sem diferenciar maiúsculas de minúsculas |
| `-type f` | Pesquisa somente arquivos |
| `-type d` | Pesquisa somente diretórios |

### Ajuda dos comandos

| Recurso | Função |
|---|---|
| `comando --help` | Mostra uma ajuda resumida com opções e formas de uso, quando disponível |
| `man comando` | Abre o manual detalhado do comando; `q` para sair |

```bash
ls --help
man find
```

`--help` é uma opção usada junto a um comando. Já o `man` é um comando que abre a página de manual.

### Para lembrar

O Linux diferencia maiúsculas de minúsculas (*case sensitive*): `Downloads` e `downloads` podem ser nomes diferentes. O diretório atual influencia os comandos com caminho relativo. Não é preciso decorar todas as opções; o importante é entender a finalidade de cada comando e consultar a ajuda quando precisar.

## Terminal, Shell e Bash

Três termos que parecem a mesma coisa, mas não são:

- **Terminal:** a "janela" onde digito o texto. Ele captura o que foi digitado e mostra o resultado.
- **Shell:** o interpretador desse texto. Ele entende o comando e pede ao kernel do sistema operacional que o execute.
- **Bash** (*Bourne Again Shell*): um tipo de shell, o mais comum nas distribuições Linux.

## Executando tarefas administrativas como root

O `sudo` executa um comando com privilégios de administrador. No Ubuntu o usuário root já existe, mas vem sem senha definida, então não dá para entrar nele. Primeiro defino uma senha:

```bash
sudo passwd root
```

Depois o `su` troca para o root (pede a senha que acabei de definir):

```bash
su
```

Terminadas as tarefas como root, volto para o usuário comum:

```bash
su nome_do_usuario
```

Como root, um comando errado pode danificar o sistema, então só vale usá-lo quando necessário. Definir senha para o root é coisa de laboratório: em um sistema real o ideal é mantê-lo sem senha, como o Ubuntu faz por padrão, e usar o `sudo`.

## Gerenciando usuários

Os comandos desta seção precisam ser executados como root (ou com `sudo`).

### Criando e excluindo

| Comando | Função |
|---|---|
| `useradd nome_do_usuario` | Cria um usuário |
| `userdel -f nome_do_usuario` | Exclui um usuário (o `-f` força a exclusão) |

Atenção: o `userdel -f` não apaga a pasta pessoal do usuário, que continua em `/home`.

Do jeito mais simples, o `useradd` também não cria a pasta pessoal nem define o Bash como shell (no Ubuntu o padrão é o `/bin/sh`, mais limitado). Para criar o usuário já com tudo isso:

```bash
useradd joao -m -c "João da Silva" -s /bin/bash
```

| Opção | Função |
|---|---|
| `-m` | Cria a pasta pessoal (home) do usuário |
| `-c` | Define o nome completo do usuário |
| `-s` | Define o shell padrão do usuário |

### Senhas e shell de usuários existentes

| Comando | Função |
|---|---|
| `passwd joao` | Cadastra a senha do usuário; o mesmo comando serve para redefinir |
| `chsh -s /bin/bash joao` | Muda o shell do usuário (*change shell*) |
| `usermod joao -s /bin/bash` | Faz a mesma mudança; o `usermod` serve para alterar contas já existentes |

### Criando o usuário já com senha

Para definir a senha na própria criação, uso a opção `-p`:

```bash
useradd guest -m -c "Convidado1" -s /bin/bash -p $(openssl passwd -crypt senha123)
```

O `-p` espera a senha **já criptografada**: se eu passasse `senha123` direto, o texto puro seria gravado em `/etc/shadow` e o usuário não conseguiria logar. Por isso o `openssl passwd` gera a versão criptografada, e o `$( )` executa esse comando e usa o resultado no lugar.

**Atenção:** nas versões 3.x do OpenSSL (como a do Ubuntu 24.04) a opção `-crypt` não existe mais. O terminal mostra `Unknown option: -crypt`, o `$( )` fica vazio e o `useradd` falha com `option requires an argument -- 'p'`. A alternativa é o `-6`, que gera um hash SHA-512: `$(openssl passwd -6 senha123)`. O `-crypt` também usa um algoritmo antigo e fraco.

## Criando usuários em lote com script

Em vez de repetir o comando na mão, coloco todos em um script. Primeiro crio um diretório para guardá-lo e entro nele:

```bash
mkdir /scripts
cd /scripts
```

Como o `mkdir` usou o caminho absoluto, o `cd` também precisa usar. O `cd scripts` (relativo) só funcionaria se eu já estivesse em `/`.

Depois crio o arquivo com o nano:

```bash
nano criaruser.sh
```

O nano (GNU nano) é um editor de texto simples que roda no terminal e já vem instalado. É o usado no curso porque o Ubuntu Server não tem interface gráfica. O comando abre o arquivo para edição (ele só passa a existir de fato quando eu salvo).

A extensão `.sh` é só convenção. O que faz o arquivo funcionar como script é a primeira linha, que indica o interpretador (aqui, o Bash), e a permissão de execução, mais abaixo. Depois vem, para cada usuário, o `useradd` e, logo abaixo, o `passwd usuario -e`, que obriga a trocar a senha assim que logar. Para criar mais usuários, basta repetir o par de linhas:

```bash
#!/bin/bash

echo "criando usuários..."

useradd guest10 -m -c "Convidado" -s /bin/bash -p $(openssl passwd -crypt senha123)
passwd guest10 -e

useradd guest11 -m -c "Convidado" -s /bin/bash -p $(openssl passwd -crypt senha123)
passwd guest11 -e

useradd guest12 -m -c "Convidado" -s /bin/bash -p $(openssl passwd -crypt senha123)
passwd guest12 -e

useradd guest13 -m -c "Convidado" -s /bin/bash -p $(openssl passwd -crypt senha123)
passwd guest13 -e

echo "finalizado"
```

A senha `senha123` é provisória e fica em texto puro no script, por isso a troca no primeiro login é obrigatória. Se o `-crypt` der erro, veja a observação sobre o OpenSSL na seção anterior.

Para salvar no nano, `Ctrl+O`; para sair, `Ctrl+X`.

Por padrão, o arquivo criado não tem permissão para ser executado. Libero com:

```bash
chmod +x criaruser.sh
```

E executo (o `./` indica que o script está no diretório atual):

```bash
./criaruser.sh
```

O `echo "finalizado"` aparece mesmo que algum comando tenha falhado no meio do caminho, então vale conferir se os usuários foram mesmo criados.

### echo e touch

O `echo` imprime um texto na tela, e é isso que o script usa para mostrar as mensagens. Combinado com o `>` (como no módulo de Linux Fundamentals do tryhackme), esse texto vai para um arquivo em vez da tela. Já o `touch` cria um arquivo vazio ou, se ele já existir, só atualiza a data de modificação.

## Grupos de usuários

Para testar, crio uma usuária nova (o mesmo comando de antes, com a mesma observação sobre o `-crypt`):

```bash
useradd maria -m -c "Maria dos Santos" -s /bin/bash -p $(openssl passwd -crypt senha123)
```

Os grupos que já existem ficam listados em `/etc/group`:

```bash
cat /etc/group
```

Entre eles aparecem o `sudo` e o `adm`. Se eu logasse como maria e tentasse usar o `sudo`, daria erro, porque ela não pertence ao grupo `sudo`, que é o que libera esse uso no Ubuntu. O `adm` é outra coisa: dá acesso à leitura dos logs do sistema, mas não libera o `sudo`.

Para adicioná-la aos grupos, o `usermod --help` mostra as opções:

```bash
usermod -G adm,sudo maria
```

O `-G` (maiúsculo) define os grupos adicionais do usuário, um ou vários, separados por vírgula e sem espaços. Já o `-g` (minúsculo) troca o grupo **principal** do usuário, que não é o que quero aqui.

Também posso criar e excluir meus próprios grupos:

| Comando | Função |
|---|---|
| `groupadd admgroup` | Cria um grupo |
| `groupdel admgroup` | Exclui um grupo |

Um grupo novo nasce sem privilégio nenhum, e o nome `admgroup` é só um nome. As permissões do grupo vêm dos arquivos e diretórios associados a ele (assunto das próximas seções), e todo usuário adicionado ao grupo passa a ter esse acesso. No caso do `sudo`, o que libera o uso é uma regra do arquivo `/etc/sudoers` para o grupo `sudo`.

Supondo que a maria esteja no `sudo` e no `adm` e eu queira colocá-la também no `admgroup`: se eu rodar `usermod -G admgroup maria`, ela sai dos outros dois e fica só no `admgroup`, porque o `-G` substitui a lista de grupos em vez de acrescentar. Com o `usermod` eu teria que listar todos (`usermod -G sudo,adm,admgroup maria`). Para acrescentar ou remover um grupo sem mexer nos demais, existe um comando específico, o `gpasswd`:

| Comando | Função |
|---|---|
| `gpasswd -a maria admgroup` | Adiciona a maria ao `admgroup`; ela continua nos grupos em que já estava |
| `gpasswd -d maria admgroup` | Remove a maria do `admgroup`; ela continua nos demais |

A mudança de grupos só vale para sessões novas: se o usuário já estiver logado, precisa sair e entrar de novo.

## Conhecendo o sistema de permissões

Ao listar um local com `ls -l`, cada linha traz várias informações. Por exemplo:

```text
drwxr-xr-x  19 root root 4620 Nov 21 15:14 dev
```

| Campo | No exemplo | Significado |
|---|---|---|
| Tipo e permissões | `drwxr-xr-x` | O primeiro caractere é o tipo; os outros nove são as permissões |
| Links | `19` | Quantidade de links do item (não é essencial por enquanto) |
| Dono | `root` | Usuário dono do item |
| Grupo | `root` | Grupo dono do item |
| Tamanho | `4620` | Tamanho em bytes (em diretórios, não é o tamanho do conteúdo) |
| Data | `Nov 21 15:14` | Data e hora da última modificação |
| Nome | `dev` | Nome do arquivo ou diretório |

O primeiro caractere indica o tipo: `d` é um diretório e `-` é um arquivo comum. Existem outros, como o `l` (link simbólico).

Os nove caracteres seguintes são três blocos de três, sempre na ordem dono, grupo e outros (todos os demais usuários). Dentro de cada bloco as letras vêm na ordem `r`, `w`, `x`, e um `-` no lugar significa que aquela permissão não existe.

| Letra | Em um arquivo | Em um diretório |
|---|---|---|
| `r` | Ler o conteúdo | Listar o conteúdo |
| `w` | Alterar o conteúdo | Criar, renomear e apagar itens dentro dele |
| `x` | Executar como programa ou script | Entrar nele (`cd`) |

Lendo o exemplo, `rwx r-x r-x` quer dizer que o dono (`root`) pode tudo, e o grupo (`root`) e os demais usuários podem listar e entrar no diretório, mas não alterá-lo. É por isso que o script precisou do `chmod +x`: ele liga o `x` do arquivo.

Uma tabela de permissões em imagem está em `04-santander-ciberseguranca-do-zero-a-pratica/tabela-permissoes.jpeg`.

### Trocando o dono e o grupo

O `chown` (*change owner*) troca o usuário e o grupo donos de um arquivo ou diretório, no formato `usuario:grupo`:

```bash
chown debora:admgroup /adm/
```

Agora o diretório `/adm` tem a `debora` como dona e pertence ao grupo `admgroup`. O comando precisa ser executado como root (ou com `sudo`), e o usuário e o grupo já precisam existir.

### Alterando as permissões

Para mudar as permissões, o `chmod` usa números: cada permissão vale um valor, e a soma dos valores forma o número de cada bloco (dono, grupo e outros).

| Permissão | Valor |
|---|---|
| Ler (*read*) | 4 |
| Gravar (*write*) | 2 |
| Executar (*execute*) | 1 |
| Nenhuma (*none*) | 0 |

Por exemplo, supondo que o diretório `/adm` já exista:

```bash
chmod 750 /adm/
```

| Número | Conta | Resultado | Vale para |
|---|---|---|---|
| 7 | 4 + 2 + 1 | `rwx` | Dono |
| 5 | 4 + 1 | `r-x` | Grupo |
| 0 | 0 | `---` | Outros |

O resultado é `rwxr-x---`: o dono pode tudo, o grupo pode listar e entrar no diretório (sem alterá-lo) e os outros usuários não têm acesso nenhum.