# Fundamentos da Cibersegurança

## O que é cibersegurança

A cibersegurança é um conjunto de ações e técnicas para proteger sistemas, programas, redes e equipamentos contra invasões. O foco é garantir que dados valiosos não vazem nem sejam violados em ataques cibernéticos.

Na prática, ela cobre software, hardware e redes, previne problemas na gestão das informações e protege os dados armazenados.

Para dar uma noção da dimensão do problema, uma pesquisa da Netscout de 2022 apontou que o Brasil era o 2º país do mundo em que mais ocorriam ciberataques, com mais de 439 mil tentativas de invasão e de ataques de negação de serviço distribuído (DDoS) registradas, atrás apenas dos EUA.

### Tipos de cibersegurança

Dependendo do contexto, a cibersegurança pode ser dividida em categorias:

| Tipo | O que faz |
|---|---|
| Segurança operacional | Protege os dados da empresa definindo quem pode acessá-los e com quais níveis de acesso |
| Segurança de rede | Protege a rede contra acessos indevidos e contra ataques como o DoS (*Denial of Service*) |
| Segurança de aplicativos | Responde às ameaças aos softwares instalados em computadores e dispositivos móveis, aplicando protocolos de segurança já durante o desenvolvimento |
| Educação do usuário final | Encontra e corrige comportamentos de risco dos usuários que podem expor dados sensíveis ou colocar a organização em risco |
| Recuperação de desastres | Define as práticas que a organização usa em caso de desastre para se recuperar o mais rápido possível e com o menor dano possível |

### Pilares da cibersegurança

São cinco, e funcionam como um ciclo: primeiro conheço o que preciso proteger, depois protejo, detecto, respondo e, se algo der errado, me recupero.

| Pilar | Função |
|---|---|
| *Identify* (identificar) | Entender os ativos e os riscos associados a eles |
| *Protect* (proteger) | Estabelecer salvaguardas contra eventos de cibersegurança |
| *Detect* (detectar) | Identificar e monitorar continuamente os eventos de cibersegurança |
| *Respond* (responder) | Responder rápido e de forma adequada para conter o impacto dos eventos |
| *Recover* (recuperar) | Restaurar capacidades e serviços após um ataque |

**Observação:** esses cinco pilares correspondem às funções do NIST Cybersecurity Framework (versão 1.1; a 2.0 acrescentou uma sexta, *Govern*). Não é a mesma coisa que a tríade CIA (confidencialidade, integridade e disponibilidade).

## O que é hacking

De forma geral, hacking significa comprometer sistemas de computador, contas pessoais, redes de computador ou dispositivos digitais. Isso não quer dizer, necessariamente, um ato mal-intencionado: o termo também pode ser usado para o emprego da tecnologia ou de um conhecimento para contornar um desafio. É um termo muitas vezes usado de forma equivocada.

O hacker é a pessoa que usa seus conhecimentos e tecnologias para driblar mecanismos e acessar ou comprometer informações e sistemas.

### Hacker vs cracker

Quando um hacker invade uma rede ou sistema, violando a segurança de forma maliciosa, o termo correto para ele é *cracker*.

### Tipos de hackers

Os hackers são classificados com base na legalidade do que fazem:

| Tipo | Descrição |
|---|---|
| *Black hat* (chapéu preto) | Usa conhecimento e tecnologia para fins maliciosos, como vazamento de dados, comprometimento de sistemas e extorsão |
| *White hat* (chapéu branco) | Também chamado de hacker ético. Usa conhecimento e tecnologia para detectar ameaças e proteger sistemas, com base em acordos e contratos |
| *Grey hat* (chapéu cinza) | Tipo intermediário: começa testando os sistemas ou softwares de uma empresa para identificar falhas de segurança e depois avisa a organização para oferecer uma solução |

### Legalidade

Todo hacking do tipo black hat é ilegal, porque não há consentimento prévio da parte invadida. Já o white hat é feito totalmente com base em acordos e limites estabelecidos entre as partes.

Não fica explícito como o grey hat se enquadra aqui. Em geral ele age sem autorização prévia, e é isso que o coloca na zona cinzenta: a intenção pode ser boa, mas o ato pode continuar sendo ilegal.

### Técnicas de hacking

Um resumo de cada técnica:

| Técnica | O que é |
|---|---|
| Phishing | Mensagem ou página falsa (e-mail, SMS, site) que engana a vítima para que ela entregue dados ou execute uma ação |
| Spoofing de DNS | Adulteração das respostas de DNS para levar a vítima a um site falso, mesmo digitando o endereço certo |
| Roubo de cookies | Roubo dos cookies de sessão do navegador para se passar pelo usuário sem precisar da senha |
| XSS (*Cross-Site Scripting*) | Injeção de um script malicioso em uma página web, que é executado no navegador de quem a acessa |
| SQL Injection | Inserção de comandos SQL em campos de entrada para que a aplicação os execute no banco de dados |

## Principais tipos de ameaças

As ameaças não são direcionadas apenas aos sistemas ou às redes de uma organização, mas também às pessoas que fazem parte dela. E podem surgir de uma variedade de lugares, pessoas e contextos.

### Fontes de ataques

Cada fonte de ataque tem uma motivação diferente:

| Fonte | Motivação |
|---|---|
| Estados-nação (*nation-states*) | Geopolítica |
| Cibercriminosos (*cybercriminals*) | Lucro |
| Hacktivistas (*hacktivists*) | Ideológica |
| Grupos terroristas (*terrorist groups*) | Violência ideológica |
| Buscadores de emoção (*thrill-seekers*) | Satisfação |
| Ameaças internas (*insider threats*) | Descontentamento |

Os hacktivistas combinam hacking com ativismo. As ameaças internas vêm de pessoas de dentro da própria organização.

### Tipos de ataques

O Top 15 de ameaças cibernéticas da ENISA (Agência da União Europeia para a Cibersegurança), do relatório *ENISA Threat Landscape 2020* (o ranking é daquele ano):

| Nº | Ameaça | Em português |
|---|---|---|
| 1 | *Malware* | Software malicioso |
| 2 | *Web-based attacks* | Ataques baseados na web |
| 3 | *Phishing* | Phishing |
| 4 | *Web application attacks* | Ataques a aplicações web |
| 5 | *Spam* | Spam |
| 6 | *DDoS* | Negação de serviço distribuída |
| 7 | *Identity theft* | Roubo de identidade |
| 8 | *Data breach* | Violação de dados |
| 9 | *Insider threat* | Ameaça interna |
| 10 | *Botnets* | Redes de dispositivos infectados controlados remotamente |
| 11 | *Physical manipulation, damage, theft and loss* | Manipulação física, dano, roubo e perda |
| 12 | *Information leakage* | Vazamento de informações |
| 13 | *Ransomware* | Sequestro de dados mediante pagamento de resgate |
| 14 | *Cyberespionage* | Ciberespionagem |
| 15 | *Cryptojacking* | Uso não autorizado de dispositivos para minerar criptomoedas |

Os ataques crescem em quantidade e em tipos, e isso, por outro lado, abre um leque enorme de oportunidades para os profissionais da área.

## Boas práticas em cibersegurança

Existem várias boas práticas, que vão do uso de sistemas seguros e confiáveis até a mudança de comportamento dos usuários. Podem ser divididas em cinco categorias:

| Categoria | Práticas |
|---|---|
| Conscientização de pessoas | Abordagem de segurança centrada nas pessoas; reduzir a negligência dos funcionários; informar os funcionários sobre técnicas comuns de phishing |
| Controle de acesso a ativos críticos | Proteger o acesso de dispositivos remotos; manipular as senhas com segurança; usar o princípio do privilégio mínimo |
| Proteção de dados confidenciais | Atenção aos usuários privilegiados; monitorar o acesso de terceiros aos dados; manter backup dos dados confidenciais |
| Segurança robusta e proteção de rede | Usar políticas hierárquicas de segurança cibernética; proteger a rede corporativa; fazer auditorias regulares de segurança cibernética |
| Gerenciamento de identidades | Empregar segurança biométrica; usar autenticação multifator |

### Complementos de cada categoria

Alguns detalhes a mais de cada categoria:

- **Conscientização:** o phishing é combatido em dois passos, usando um filtro de spam e ensinando os funcionários sobre as técnicas de phishing. Segundo o *Cost of Insider Threats Global Report* de 2022 (Ponemon Institute), 62% das violações de dados causadas por pessoas de dentro da organização vieram de negligência e erros de funcionários.
- **Dados confidenciais:** o acesso de terceiros pode ser restringido com senhas de uso único, aprovações manuais e listas separadas de direitos de acesso.
- **Segurança de rede:** as políticas hierárquicas partem de uma política de segurança centralizada, com políticas específicas para cada departamento (vendas, contabilidade, desenvolvimento de software e gerência).
- **Identidades:** a autenticação multifator combina a senha com outros fatores, como a biometria (impressão digital) e o celular.

Para o controle de acesso, três técnicas de equilíbrio entre privilégios e necessidades do usuário:

| Técnica | Quem recebe o acesso |
|---|---|
| *Zero trust* | Só usuários autenticados e verificados |
| Princípio do privilégio mínimo | Só o acesso às informações e recursos necessários para uma finalidade legítima |
| JIT PAM (*Just-in-Time Privileged Access Management*) | Só os usuários certos, para sistemas e recursos específicos, por um motivo válido e por um tempo determinado |

Resumindo a etapa: as boas práticas podem fazer a diferença entre a vida e a morte de uma organização, por causa do alto dano financeiro e de reputação que os ataques cibernéticos causam.

## Red Team, Blue Team e Purple Team

Com o aumento da quantidade e da complexidade das ameaças, as organizações passaram a adotar uma abordagem mais estratégica. Elas formam times, como o Red Team e o Blue Team, que ensaiam técnicas de ataque e de defesa para identificar e corrigir possíveis falhas de segurança.

### Red Team

É formado para realizar testes de ciberataque, com profissionais de alto conhecimento sobre as principais ameaças e ataques existentes, capazes de simular tentativas de penetrar na rede e/ou nos sistemas. É o lado ofensivo.

Associados a ele: segurança ofensiva, hacking ético, exploração de vulnerabilidades, testes de intrusão (*penetration tests*), testes de caixa-preta (*black box*), engenharia social e varredura de aplicações web.

### Blue Team

O papel do Blue Team é se opor aos ataques ensaiados pelo Red Team, desenvolvendo estratégias para aumentar as defesas e modificando e reagrupando os mecanismos de proteção da rede para que fiquem mais fortes. É o lado defensivo.

Associados a ele: segurança defensiva, proteção da infraestrutura, controle de danos, resposta a incidentes (*incident response*, IR), segurança operacional, *threat hunting* (caça a ameaças) e forense digital.

### Purple Team

É a fusão entre o Blue Team e o Red Team: uma combinação de profissionais de cibersegurança que atuam como uma única unidade. Desempenha as funções dos dois times, com vantagens como melhor comunicação, compartilhamento de conhecimento, melhoria da segurança e otimização do tempo.

Associado a ele: facilitar melhorias na detecção e na defesa, aprimorar as habilidades dos membros dos outros dois times e fazer verificações pontuais (*spot-checking*) em sistemas de organizações maiores.

## Para lembrar

Hacking não é sinônimo de crime: o que separa o white hat do black hat é a autorização das partes. As ameaças vêm de várias fontes, cada uma com sua motivação, inclusive de dentro da própria organização, e por isso as boas práticas combinam tecnologia e comportamento das pessoas. Quanto aos times, o Red Team ataca, o Blue Team defende e o Purple Team junta os dois para que um aprenda com o outro.

## Conceitos base sobre sistemas operacionais

Um sistema operacional (SO) é um software que atua como intermediário entre o usuário e o hardware do computador. Ele traduz as entradas do usuário para a linguagem de máquina, formando uma interface entre o usuário e o hardware, e também traduz para o usuário as saídas geradas pelo hardware.

A comunicação vai em camadas: usuário, aplicação, sistema operacional e hardware.

### Funções e recursos

As funções do SO são o gerenciamento de processos, de memória, de dispositivos e de arquivos, além de segurança, detecção de erros e agendamento de tarefas. Ele fica entre os aplicativos e a memória (cache, primária e secundária).

Entre os recursos que ele oferece estão:

- uma plataforma para executar aplicativos;
- gerenciamento de memória e CPU;
- abstração do sistema de arquivos;
- suporte de rede;
- recursos de segurança;
- interface de usuário;
- utilitários e serviços de sistema;
- suporte ao desenvolvimento de aplicativos.

### Componentes: shell e kernel

Para executar tarefas, o SO tem dois componentes.

| Componente | Descrição | Funções |
|---|---|---|
| Shell | Camada mais externa do SO. Trata das interações do usuário e gerencia a interação entre usuário e sistema operacional | Solicitar entradas do usuário; interpretar a entrada para o SO; manipular a saída do SO |
| Kernel | Componente central do SO, do qual todos os outros dependem para fornecer serviços essenciais. É a interface principal entre o SO e o hardware | Gerenciamento de entrada-saída, de memória, de processos (para execução de aplicativos) e de dispositivos; controle de chamadas do sistema |

O kernel fica entre os aplicativos e o hardware (CPU, memória e dispositivos). O shell já apareceu no "Manipulando Arquivos no Linux", onde o Bash é o interpretador dos comandos.

### Exemplos de SO's

Microsoft Windows, macOS, Linux e Android.

## Microsoft Windows

O Windows é o principal sistema operacional da Microsoft e o padrão de fato para computadores domésticos e empresariais. É um sistema baseado em interface gráfica do usuário (GUI), introduzido em 1985 e lançado em várias versões.

O código-fonte das várias versões é escrito principalmente em C, com algumas partes em C++ e Assembly.

Até a versão 3.11 ele rodava em 16 bits (com um update chamado Win32s adicionando suporte a 32 bits). As versões a partir do XP e do Server 2003 já estão preparadas para a tecnologia de 64 bits.

### Versões

| Versão | Ano |
|---|---|
| Windows 1.0 | 1985 |
| Windows 3.1 | 1992 |
| Windows 95 | 1995 |
| Windows XP | 2001 |
| Windows Vista | 2006 |
| Windows 7 | 2009 |
| Windows 8 | 2012 |
| Windows 10 | 2015 |
| Windows 11 | 2021 |

### Ameaças e prevenção

Por ser tão popular, o Windows é um grande alvo das ameaças cibernéticas. Exemplos de vírus: WinNT.Remote Explorer, WinNT.Infis, Win95.CIH, Win32.Kriz e Win95.Babylonia.

Para se prevenir:

- manter as atualizações do SO em dia;
- usar um bom antivírus;
- ter cuidado e bom senso com o que acessa.

## SO's baseados em Linux

### Antecedentes: o Unix

O Unix foi implementado em 1969 por Ken Thompson, Dennis Ritchie, Douglas McIlroy e Joe Ossanna. Foi lançado pela primeira vez em 1971, escrito em Assembly, e em 1973 foi reescrito em C por Dennis Ritchie.

### O que é Linux

De forma genérica, o Linux é um sistema operacional, assim como o Windows e o macOS, que permite executar programas em um computador e em outros dispositivos.

Em uma definição mais técnica, porém, **Linux é o nome dado apenas ao núcleo do sistema operacional, o kernel**. Ele foi escrito originalmente por Linus Torvalds, do Departamento de Ciência da Computação da Universidade de Helsinki (Finlândia), com a ajuda de vários programadores voluntários através da Usenet.

Os subsistemas do kernel Linux ficam entre os aplicativos e o hardware: gerenciamento de processos e de memória, VFS, rede, segurança, criptografia e os drivers de dispositivo.

O Linux é um SO *open source*: pode ser editado e distribuído sem o pagamento de royalties.

### Distribuições

Com base no kernel Linux foram criadas várias distribuições, com os mais diversos fins. Elas podem ser agrupadas por família:

| Família | Exemplos |
|---|---|
| Debian/Ubuntu | Debian, Ubuntu, Linux Mint, Kali Linux, Parrot Security OS, Tails, Raspbian, elementary OS |
| Arch | Arch Linux, Manjaro, ArchBang, Chakra |
| Red Hat/Fedora/Mandriva | Fedora, CentOS, RHEL, Oracle Linux, OpenMandriva |
| Slackware | Slackware Linux, Absolute Linux |
| Gentoo | Gentoo Linux, Sabayon, Calculate Linux |
| Outras | openSUSE, SLES, Alpine Linux, NixOS, Void, Puppy Linux |

### Vulnerabilidades do Linux

Nunca haverá um sistema operacional, ou qualquer outro software, infalível ou sem falhas, e o Linux não é exceção. Algumas vulnerabilidades descobertas em 2022:

O nível de risco de cada vulnerabilidade é definido pelo CVSS (*Common Vulnerability Scoring System*), com uma representação numérica de 0 a 10.

| CVE | CVSS |
|---|---|
| CVE-2022-0435 | 9.0 |
| CVE-2022-0492 | 7.8 |
| CVE-2022-28893 | 7.2 |
| CVE-2022-0998 | 7.2 |
| CVE-2022-0995 | 6.6 |

Na faixa usada pelo CVSS v3, de 9,0 a 10 a vulnerabilidade é crítica, de 7,0 a 8,9 é alta, de 4,0 a 6,9 é média e de 0,1 a 3,9 é baixa. Os detalhes de cada CVE ficam na base do NIST (link em Referências).

## VirtualBox e virtualização

A virtualização consiste em executar sistemas operacionais sobre outros SO's, consumindo os recursos deles de forma isolada. O *hypervisor* é a camada entre o hardware físico e as máquinas virtuais (VMs).

O VirtualBox é um software de virtualização desenvolvido pela empresa Innotek, que foi comprada pela Sun Microsystems e, por fim, pela Oracle. Pode ser usado de forma gratuita. Aqui ele é usado para emular as máquinas virtuais dos experimentos. O download fica em https://www.virtualbox.org/wiki/Downloads.

## Máquinas virtuais do laboratório

Instalei um sistema por vez em uma máquina virtual no VirtualBox: Windows XP, Windows 7, Windows 10 e Kali Linux, cada um a partir de uma imagem .ISO.

**Atenção:** o Windows XP, o 7 e o 10 já saíram do suporte padrão da Microsoft (em abril de 2014, janeiro de 2020 e outubro de 2025), então não recebem mais atualizações de segurança normais. Por isso só vale usá-los dentro da máquina virtual, como laboratório. Vale conferir a origem da imagem e o hash antes de usá-la.

### Kali Linux

O Kali é muito popular entre estudantes e profissionais de segurança da informação e traz várias ferramentas e aplicações nativas para testes de invasão, pentest, forense e outras áreas.

Quatro ferramentas, com um resumo de cada uma:

| Ferramenta | Para que serve |
|---|---|
| Metasploit | Framework para desenvolver e executar exploits em testes de invasão |
| Nmap | Mapeamento de rede, com varredura de hosts, portas e serviços |
| Wireshark | Captura e análise do tráfego de rede |
| Aircrack-ng | Auditoria de segurança de redes Wi-Fi |

As interfaces gráficas citadas são o Gnome Shell, o XFCE e o KDE Plasma.

## Para lembrar

O sistema operacional fica entre o usuário e o hardware, e o kernel é o centro dele, enquanto o shell é a camada de contato com o usuário. Linux, a rigor, é só o kernel; o que se instala no computador é uma distribuição baseada nele. Nenhum sistema é livre de falhas, e é por isso que existem CVEs e notas CVSS para medir o risco. E, como os laboratórios usam sistemas antigos e ferramentas de pentest, tudo isso fica dentro de máquinas virtuais.


## Fundamentos de Redes de Computadores

## Conceitos de redes de computadores

Uma rede de computadores é um conjunto de dispositivos de computação interconectados que trocam dados e compartilham recursos entre si. Para isso eles usam os protocolos de comunicação, um sistema de regras que permite transmitir informações por meios físicos ou sem fio.

### Composição da rede

| Elemento | Descrição |
|---|---|
| Nós | Equipamento conectado à rede (computador, hub, switch, terminal etc.) |
| Links | Meio de transmissão que conecta dois nós, podendo ser físico ou sem fio |
| Arquitetura | Define as especificações dos componentes físicos, a organização funcional, os protocolos e os procedimentos |

### Arquiteturas de rede

O design de uma rede se enquadra em duas categorias:

| Arquitetura | Como funciona |
|---|---|
| Cliente-servidor | Os nós são servidores ou clientes. Os servidores fornecem recursos, como memória, capacidade de processamento ou dados, aos clientes |
| Ponto a ponto (P2P) | Os computadores têm capacidades e privilégios iguais, sem um servidor central coordenando. Cada dispositivo pode atuar como cliente ou como servidor |

### Topologias

A disposição dos nós e links é a topologia da rede, e ela pode ser configurada de formas diferentes para obter resultados distintos. Quatro topologias:

| Topologia | Como funciona |
|---|---|
| Barramento | Os nós se ligam a um mesmo cabo central, por onde passam os dados (veja a observação abaixo) |
| Anel | Cada nó está ligado a dois outros, formando um anel. Os dados podem fluir nos dois sentidos, mas a falha de um único nó pode derrubar a rede inteira |
| Estrela | Um nó central está ligado a vários dispositivos clientes. Tem melhor desempenho, porque os dados não precisam passar por cada nó |
| Malha | Cada nó está conectado a muitos outros. Na malha completa, cada nó está conectado a todos os outros |

**Observação:** uma descrição do barramento diz que "cada nó está vinculado a apenas um outro nó" e que a transmissão ocorre em uma só direção, mas o desenho clássico do barramento é outro: vários nós ligados a um cabo compartilhado. Fiquei com essa segunda versão, porque a primeira descrição lembra mais uma ligação em cadeia. Na topologia em estrela, o nó central costuma aparecer como "servidor", mas na prática ele é um switch ou hub.

### Tipos de redes

| Tipo | Descrição |
|---|---|
| LAN (*Local Area Network*) | Conecta dispositivos próximos, em um mesmo ambiente |
| MAN (*Metropolitan Area Network*) | Conecta redes locais dentro de distâncias maiores |
| WAN (*Wide Area Network*) | Rede de longa distância, conecta dispositivos dentro de países ou continentes |
| SAN (*Storage Area Network*) | Armazena os dados da rede e faz a comunicação entre um servidor e os demais dispositivos |
| VLAN (*Virtual LAN*) | Reúne várias máquinas de forma lógica, e não física |

### Termos e conceitos

Três termos que voltam nas próximas etapas: o **endereço IP** é o número exclusivo atribuído a cada dispositivo conectado à rede; o **nó** é o equipamento que envia e/ou recebe dados; e a **porta** identifica uma conexão específica (os protocolos).

## Protocolos de redes de computadores

Protocolos de rede são um conjunto de normas que permitem que máquinas conectadas em rede se comuniquem entre si. Funcionam como uma linguagem universal, para que dispositivos espalhados pelo mundo conversem de forma padronizada.

### Modelos de camadas

Os modelos de camadas definem regras e orientações para a intercomunicação entre dispositivos de rede, independentemente de modelos ou fabricantes. Na transmissão, cada camada faz o seu trabalho e entrega o resultado para a camada inferior (na recepção o caminho é o inverso, de baixo para cima).

Dividir a comunicação em camadas facilita a análise do processo porque delimita as funções dos protocolos, dos serviços e das interfaces, e serve de referência para comparar protocolos ou serviços de pilhas diferentes.

Hoje são usados dois modelos: o OSI e o TCP/IP.

### Modelo OSI

Divide as funções em sete camadas, aqui do topo para a base: Aplicação, Apresentação, Sessão, Transporte, Rede, Enlace e Física.

As vantagens são a decomposição dos componentes da rede em partes menores, a padronização desses componentes, a comunicação entre vários tipos de hardware e software e o fato de que uma alteração em uma camada não afeta a configuração das outras.

### Modelo TCP/IP

Tem quatro camadas: Aplicação, Transporte, Internet e Acesso à rede. O OSI foi o primeiro a ser usado e serviu de base para as nomenclaturas, mas hoje o TCP/IP é o mais utilizado no mundo, tanto em redes internas quanto externas.

**Observação:** a rigor, o TCP/IP é anterior ao OSI (as especificações dele são do início dos anos 80, e a norma OSI da ISO é de 1984). O OSI não se firmou como pilha de protocolos e ficou como modelo de referência e de vocabulário, e é por isso que se fala em "camada 2" ou "camada 7" mesmo em redes que rodam TCP/IP.

### OSI vs TCP/IP

| Nº (OSI) | Camada no OSI | Camada equivalente no TCP/IP |
|---|---|---|
| 7 | Aplicação | Aplicação |
| 6 | Apresentação | Aplicação |
| 5 | Sessão | Aplicação |
| 4 | Transporte | Transporte |
| 3 | Rede | Internet |
| 2 | Enlace | Acesso à rede |
| 1 | Física | Acesso à rede |

**Atenção:** encontrei a afirmação de que "o TCP/IP mesclou as camadas 1 e 2 do OSI para a camada Aplicação", mas isso não está certo. Na verdade, a camada Aplicação do TCP/IP reúne as três de cima do OSI (Aplicação, Apresentação e Sessão), e as camadas 1 e 2 (Física e Enlace) é que viram o Acesso à rede. A tabela acima segue essa correspondência. Vale lembrar também que a camada Internet do TCP/IP é a que o OSI chama de Rede.

### Principais protocolos

Cada camada tem uma função específica, e os protocolos variam de acordo com o tipo de serviço e a camada correspondente. Agrupados pelas camadas do TCP/IP:

| Camada | Protocolos citados |
|---|---|
| Aplicação | WWW, HTTP, SMTP, Telnet, FTP, SSH, NNTP, RDP, IRC, SNMP, POP3, IMAP, SIP, DNS, PING |
| Transporte | TCP, UDP, RTP, DCCP, SCTP |
| Internet | IPv4, IPv6, IPsec, ICMP |
| Acesso à rede | Ethernet, Modem, PPP, FDDI |

Alguns itens da lista, como o WWW e o PING, são serviços ou utilitários que usam protocolos, e não protocolos em si (o ping usa o ICMP).

### Portas e protocolos

Na comunicação por protocolos são usadas portas numeradas: o IP identifica o dispositivo, e a porta identifica o serviço, dentro dele, que está sendo acessado. Um resumo de cada serviço:

| Porta | Protocolo | Transporte | Para que serve |
|---|---|---|---|
| 20 | FTP | TCP | Transferência de arquivos (dados) |
| 21 | FTP | TCP | Transferência de arquivos (controle) |
| 22 | SSH | TCP | Acesso remoto seguro, com criptografia |
| 23 | Telnet | TCP | Acesso remoto, sem criptografia |
| 25 | SMTP | TCP | Envio de e-mail |
| 53 | DNS | UDP / TCP | Traduz nomes de domínio em endereços IP |
| 67, 68 | DHCP | UDP | Atribuição automática de endereços IP (67 no servidor, 68 no cliente) |
| 69 | TFTP | UDP | Transferência de arquivos simplificada |
| 80 | HTTP | TCP | Páginas web |
| 110 | POP3 | TCP | Recebimento de e-mail |
| 161 | SNMP | UDP | Gerenciamento e monitoramento de dispositivos de rede |
| 443 | HTTPS | TCP | HTTP com criptografia |

O TCP é orientado à conexão e confirma a entrega dos dados, e o UDP não estabelece conexão nem confirma, o que o deixa mais leve.

**Observação:** em algumas tabelas, a porta 20 aparece como "FTP Client" e a 21 como "FTP Server". Na verdade as duas são do servidor: a 21 recebe os comandos (controle) e a 20 é usada para os dados, no modo ativo.

**Atenção:** Telnet, FTP, HTTP e POP3 trafegam em texto puro, então quem estiver na rede consegue ler o conteúdo, inclusive senhas. SSH e HTTPS são as versões criptografadas.

## Endereços de IP

### O que é IP

IP vem de *Internet Protocol*, o conjunto de regras que rege o formato dos dados enviados pela internet ou por uma rede local. O endereço IP é o endereço exclusivo que identifica um dispositivo na internet ou em uma rede local.

Na versão 4, ele é uma sequência de quatro números separados por pontos, chamados de **octetos**. Cada octeto tem 8 bits, então o endereço inteiro tem 32 bits. Exemplos:

```text
192 .      168 .      100 .      1
11000000 . 10101000 . 01100100 . 00000001

123 .      89 .       46 .       72
01111011 . 01011001 . 00101110 . 01001000
```

### Máscara de rede

A máscara de rede também tem 32 bits e serve para mascarar uma parte do endereço IP. Todo endereço IP tem uma máscara correspondente, que mostra qual parte do endereço é da **rede** e qual é do **host**.

A tabela relaciona o tamanho do bloco com a máscara de sub-rede e com a notação CIDR (o número depois da barra é a quantidade de bits ligados na máscara, então `/24` equivale a `255.255.255.0`):

| Hosts | Redes | CIDR | Máscara de sub-rede |
|---|---|---|---|
| 1 | 256 | /32 | 255.255.255.255 |
| 2 | 128 | /31 | 255.255.255.254 |
| 4 | 64 | /30 | 255.255.255.252 |
| 8 | 32 | /29 | 255.255.255.248 |
| 16 | 16 | /28 | 255.255.255.240 |
| 32 | 8 | /27 | 255.255.255.224 |
| 64 | 4 | /26 | 255.255.255.192 |
| 128 | 2 | /25 | 255.255.255.128 |
| 256 | 1 | /24 | 255.255.255.0 |

**Observação:** na tabela, "hosts" é o total de endereços do bloco, e "redes" é quantos blocos desse tamanho cabem em um `/24`. Em geral os endereços utilizáveis são o total menos 2, porque o primeiro identifica a rede e o último é o de broadcast (a própria tabela de classes, mais abaixo, desconta esses 2).

### Classes de IP

Originalmente, o espaço de endereçamento IP foi dividido em estruturas de tamanho fixo, as "classes de endereço". As principais são a A, a B e a C, e a classe de um endereço é definida pelos primeiros bits (o prefixo) dele. As máscaras padrão são `255.0.0.0` (A), `255.255.0.0` (B) e `255.255.255.0` (C).

| Classe | Primeiro octeto | Rede (N) e host (H) | Máscara | Redes / hosts por rede |
|---|---|---|---|---|
| A | 1 a 127 | N.H.H.H | 255.0.0.0 | 126 redes; 16.777.214 hosts por rede (2^24 − 2) |
| B | 128 a 191 | N.N.H.H | 255.255.0.0 | 16.384 redes (2^14); 65.534 hosts por rede (2^16 − 2) |
| C | 192 a 223 | N.N.N.H | 255.255.255.0 | 2.097.150 redes (2^21); 254 hosts por rede (2^8 − 2) |
| D | 224 a 239 | Multicast | NA | NA |
| E | 240 a 255 | Experimental | NA | NA |

**Observação:** os bits do prefixo são `0` na classe A, `10` na B, `110` na C, `1110` na D e `1111` na E. A classe A tem 126 redes, e não 127, porque o `127` é reservado para o loopback. Na classe C, 2^21 dá 2.097.152 (a conta exata), não 2.097.150. E esse modelo de classes é o original: hoje o endereçamento usa máscaras de tamanho variável (o CIDR da tabela anterior).

### IPv4 e IPv6

Comparação das duas versões:

| | IPv4 | IPv6 |
|---|---|---|
| Implantação | 1981 | 1998 |
| Tamanho do endereço | 32 bits | 128 bits |
| Quantidade de endereços | 4,3 bilhões; os endereços precisam ser reaproveitados e mascarados | 7,9×10^28; cada dispositivo pode ter um endereço único |
| Notação | Decimal com pontos, ex.: `192.168.5.18` | Hexadecimal, ex.: `50b2:6400:0000:0000:6c3a:b17d:0000:10a9` |
| Configuração | DHCP ou manual | Suporta autoconfiguração |

O exemplo de IPv6 também pode aparecer simplificado, `50b2:6400::6c3a:b17d:0:10a9`: os zeros à esquerda de cada grupo podem ser omitidos, e uma sequência de grupos só de zeros pode ser trocada por `::` (uma única vez no endereço).

**Observação:** o número 7,9×10^28 é 2^96, que é quantas vezes o IPv6 tem mais endereços que o IPv4. O total de endereços do IPv6 é 2^128, cerca de 3,4×10^38.

### Ataques contra IPs

Um resumo de cada ataque:

| Ataque | Em resumo |
|---|---|
| Engenharia social | Enganar a pessoa para obter dados ou acessos; saber o IP, a região e o provedor ajuda a dar credibilidade à abordagem |
| Ciberstalking | Perseguição e assédio pela internet |
| Download de conteúdo ilegal usando seu IP | O ato fica associado ao seu endereço, e não ao de quem baixou |
| Rastrear sua localização | O IP permite estimar a localização aproximada (cidade ou região), não o endereço exato |
| Ataque direto à sua rede | Explorar o que estiver exposto no IP público da rede |
| Ataques em seu dispositivo | Explorar falhas ou serviços do próprio dispositivo que responde naquele IP |

Os endereços de IP serão muito usados adiante para conectar a computadores-alvo nos testes.

## Privacidade com Proxy e VPN

A privacidade na internet é algo que as pessoas levam cada vez mais a sério, e muitos internautas comparam o proxy com a VPN, querendo saber qual usar para se proteger. As Redes Privadas Virtuais (VPNs) e os proxies são uma solução possível porque adicionam uma camada extra entre o navegador e qualquer empresa de rastreamento de dados ou governo.

### VPN

Uma VPN é uma rede privada que codifica os dados enviados para a internet e recebidos dela, o que permite acessar sites de forma segura e privada e usar programas e aplicativos, independentemente da rede utilizada.

Sem VPN, o tráfego vai do dispositivo ao provedor de internet e dali à internet, sem proteção. Com VPN, o dispositivo passa por um cliente de VPN e o tráfego segue criptografado, atravessando o provedor, até o servidor de VPN, que então o envia à internet.

As vantagens:

- como a VPN criptografa a conexão, possíveis hackers não conseguem "escutar" a transmissão para roubar dados vulneráveis;
- um provedor ou empregador também não consegue espiar o tráfego rastreando o roteador.

**Observação:** o trecho entre o servidor de VPN e a internet não é criptografado. A VPN protege o caminho até o servidor dela; depois disso o tráfego segue como seria normalmente (a proteção que sobra vem do HTTPS, por exemplo).

### Proxy

Um servidor proxy costuma ser um servidor público remoto, acessado por um aplicativo web ou por um programa desktop, que acessa as páginas web "em seu nome". O cliente não vai direto à internet: o caminho passa pelo proxy, que busca o conteúdo e devolve para o cliente.

Na maioria das vezes, "servidor proxy" se refere ao proxy HTTP: um servidor web que acessa a página pela internet e depois encaminha os dados para o navegador.

### Proxy x VPN

Os dois não costumam ser comparados de forma direta. Pelo que foi descrito, o resumo seria:

| | Proxy | VPN |
|---|---|---|
| Onde atua | Normalmente no navegador ou em um aplicativo configurado para usá-lo | Normalmente em todo o tráfego do dispositivo |
| Criptografia | Em geral não criptografa por conta própria, só repassa as páginas | Criptografa o tráfego entre o dispositivo e o servidor da VPN |
| Em resumo | Acessa as páginas em seu nome | Protege a conexão e a privacidade, mesmo em redes que não são de confiança |

**Atenção:** nos dois casos o tráfego passa por um terceiro, que enxerga o que trafega por ele. Por isso vale desconfiar de serviços gratuitos de proxy e VPN, sem saber quem os opera.

### Prática

A prática é a configuração de servidores de proxy e VPN para navegar na internet. As ferramentas e o passo a passo não estavam no material, então não documentei essa parte.

## Para lembrar

Uma rede é feita de nós ligados por links, organizados em uma arquitetura (cliente-servidor ou ponto a ponto) e em uma topologia (barramento, anel, estrela ou malha). Os protocolos funcionam em camadas, e na prática o modelo que vale é o TCP/IP, com o OSI como referência de vocabulário. O IP identifica o dispositivo, a máscara separa rede de host e a porta identifica o serviço, e é nesse trio que boa parte dos testes de segurança vai trabalhar. Proxy e VPN adicionam uma camada entre você e a internet, mas a VPN criptografa o caminho até o servidor dela e o proxy, em geral, não, e nos dois casos é preciso confiar em quem opera o serviço.

## Deep Web e Anonimização

## Deep Web ou Dark Web, o que é?

São termos muito populares, mas nem sempre bem compreendidos.

### Camadas na internet

A internet é composta de camadas, no que se refere ao nível de indexação dos sites. Perto da superfície ficam os sites mais conhecidos, como Amazon, Wikipedia e Google, e abaixo deles fica a Deep Web.

### Surface Web

Contém todos os sites voltados para o público comum, acessados por navegadores tradicionais como Google Chrome, Internet Explorer e Firefox. São sites de domínios comuns, como .com, .org, .net etc.

### Deep Web e Dark Web

Algumas pessoas tratam a Dark Web como se fosse um nível abaixo da Deep Web, mas em termos práticos são a mesma coisa.

A Deep Web é um conjunto de sites da internet que não são indexados pelos buscadores convencionais, e por isso é preciso um navegador especializado para navegar nela. Ela fica abaixo da superfície, e estima-se que estejam lá cerca de 90% de todos os sites, mas na prática não se sabe com exatidão o tamanho dela.

Ela é usada para manter atividades anônimas e privadas na internet, que podem ser tanto legais quanto ilegais. Na Deep Web há de tudo: "pirataria", sites com artigos acadêmicos, conteúdos ilegais, comércio de materiais ilegais etc.

### Redes da Deep Web

Três redes:

- Onion (Tor): a mais conhecida, acessada pelo Tor Browser; roteia o tráfego por vários relés e hospeda os sites `.onion`;
- Freenet: rede distribuída de armazenamento, em que o conteúdo fica espalhado (e cifrado) entre os computadores dos usuários;
- I2P (*Invisible Internet Project*): rede anônima voltada a serviços internos (os *eepsites*), com o tráfego criptografado ponta a ponta.

### Perigos e cuidados

Os perigos citados são software malicioso, monitoramento do governo e golpes. Os cuidados são:

- usar uma VPN;
- manter o antivírus atualizado;
- utilizar máquinas virtuais.

## Navegando na Deep Web com o Tor Browser

O Tor é uma rede de túneis virtuais que permite melhorar a privacidade e a segurança na internet. Ele envia o tráfego por três servidores aleatórios (os relés) da rede Tor, e o último relé do circuito, o "relé de saída", envia o tráfego para fora, na internet pública.

A página de download é https://www.torproject.org/download/.

### Prática

O Tor Browser é um aplicativo gráfico, então os passos são na interface.

1. Baixo o Tor Browser no site oficial (https://www.torproject.org/download/).
2. Extraio o pacote e abro o Tor Browser.
3. Clico em "Conectar" para estabelecer o circuito com a rede Tor.
4. Com a conexão ativa, acesso os links `.onion` da Deep Web.

## Instalando o Tails Linux no VirtualBox

O T.A.I.L.S. Linux é um sistema operacional para navegação com privacidade na internet. Pode ser utilizado a partir de um pendrive de *boot*, sem a necessidade de instalação.

Ficou conhecido por ter sido utilizado por Edward Snowden no caso da divulgação de dados da NSA.

O link para download é https://tails.boum.org/index.pt.html.

### Prática

1. Baixo a imagem (ISO) do Tails no site oficial (https://tails.boum.org/).
2. No VirtualBox, crio uma nova máquina virtual e aponto a ISO do Tails como mídia de *boot*.
3. Inicio a VM a partir da ISO e aguardo o Tails carregar.
4. Já no Tails, abro o Tor Browser para navegar com privacidade.

O Tails foi feito para rodar de um pendrive de *boot*; aqui uso a ISO em uma VM só para fins de laboratório.

## Navegação anônima com VPN

O exemplo usado é o Windscribe, uma VPN que tem modos gratuito e pago. O site é https://windscribe.com/.

### Prática

1. Crio uma conta gratuita no Windscribe e baixo o aplicativo em https://windscribe.com/.
2. Instalo e faço login no aplicativo.
3. Escolho um servidor e clico para conectar.
4. Com o túnel ativo, navego com o tráfego criptografado até o servidor da VPN.

## Navegação anônima com Proxy

O proxy usado é um gratuito, o Free Proxy, em http://free-proxy.cz/en/.

### Prática

1. Escolho um proxy na lista do Free Proxy (http://free-proxy.cz/en/) e anoto o IP e a porta.
2. No navegador (Firefox), abro as configurações de rede/proxy.
3. Seleciono "Configuração manual de proxy" e informo o IP e a porta anotados.
4. Salvo e navego; o tráfego passa a sair pelo proxy.

## Para lembrar

A Deep Web, também chamada de Dark Web, reúne os sites que os buscadores convencionais não indexam e que exigem um navegador especializado. Ela é usada para atividades anônimas e privadas, legais ou ilegais, e tem perigos (software malicioso, monitoramento do governo e golpes). Como cuidados, vale usar uma VPN, manter o antivírus atualizado e utilizar máquinas virtuais. Para navegar, usei o Tor Browser, que envia o tráfego por três relés, o T.A.I.L.S. Linux em uma máquina virtual, uma VPN (Windscribe) e um proxy (Free Proxy).

## Referências

- Base de vulnerabilidades (CVEs) do NIST — NVD: https://nvd.nist.gov/
- Linux Foundation: https://linuxfoundation.org/
- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- Tor Browser: https://www.torproject.org/download/
- Tails: https://tails.boum.org/
- Windscribe (VPN): https://windscribe.com/
- Free Proxy: http://free-proxy.cz/en/