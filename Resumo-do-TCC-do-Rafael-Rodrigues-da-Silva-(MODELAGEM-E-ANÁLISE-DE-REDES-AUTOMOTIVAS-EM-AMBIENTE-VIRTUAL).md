## Introdução

Os sistemas eletroeletrônicos automotivos são constituídos por sensores, dispositivos auxiliares, atuadores e unidades de controle eletrônico _(ECU)_. E a quantidade média de ECU's presentes nos veículos mais que dobrou nos últimos 10 anos.

Uma rede de comunicação veicular conecta todas as ECU's no mesmo barramento e segue requisitos físicos e de software que possibilitam a troca de informações e a garantia do funcionamento dos sistemas automotivos.

Para o desenvolvimento e implementação de redes automotivas surgiram as ferramentas de simulação que abordam requisitos de hardware e software de um modelo real. Permitindo que o desenvolvedor analise o comportamento da rede baseando-se em parâmetros de desempenho, possibilitando o correto dimensionamento da rede, além da minimização e correção de erros que surgiriam na implementação do sistema físico.

## Objetivo

O trabalho objetiva modelar e analisar através de ferramentas de simulação sistemas de redes automotivas baseados no protocolo CAN _(Controller Area Network)_ e observar o seu comportamento com base nas métricas de desempenho.

## Revisão bibliográfica

Com o avanço da tecnologia presente nos veículos há também o aumento da quantidade de ECU's presentes no sistema automotivo. Com o passar dos anos diversos componentes mecânicos dos automóveis foram sendo substituídos por dispositivos controlados eletrônicamente. Ao passo em que os veículos possuem mais e mais subsistemas integrados, maior o número de unidades de controle e maior tem que ser a capacidade de comunicação da rede.

Como a quantidade de ECU's em um automóvel pode ser muito grande, é inviável que estas estejam interligadas através de conexões ponto-a-ponto. Diante deste cenário surgem as redes de comunicação veicular, no qual existem canais, denominados barramentos, em que diversas ECUs podem estar conectadas mutuamente para transmitir e obter informações necessárias para suas rotinas de funcionamento.

### Redes Automotivas 

Através das redes automotivas cada ECU conectada ao barramento tem acesso as informações que permitem executar suas tarefas. As redes automotivas são divididas em 3 categorias de acordo com a taxa de transmissão e funcionalidades, pela _Sociedade de Engenheiros Automotivos (SAE)_:

| Classe  	|        Velocidade       	|                               Aplicação                              	| Principais Protocolos  	|
|:-------:	|:-----------------------:	|:--------------------------------------------------------------------:	|------------------------	|
|    A    	|    menor que 10 kb/s    	| Áudio, ajuste dos espelhos retrovisores, travamento das portas e etc 	| ACP, BEAN, CCD, LIN    	|
|    B    	|  entre 10kb/s e 125kb/s 	|            Dados de sensores, informações do painel e etc.           	| VAN, J1850, ISO11519-2 	|
|    C    	|    acima de 125 kb/s    	|    Dados em tempo real, dinâmica do veículo, _brake by wire_ e etc.    	| CAN, J1939, FlexRay    	|

### Modelo OSI para Redes

|  **Camada**  |                                                                                           **Função**                                                                                           |
|:------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|   Aplicação  |                                                 Camada mais próxima do usuário, onde o usuário pode requisitar serviços das camadas inferiores.                                                |
| Apresentação |                                                             Obtém os dados da aplicação e os traduz para a linguagem comum á rede.                                                             |
|     Seção    |                               Estabelece a comunicação entre emissor e receptor a fim de iniciar, gerenciar e detectar erros durante a transmissão de mensagens.                               |
|  Transporte  | Recebe os pacotes de camadas superiores e os transmite para a camada de rede, oferecendo métodos para entrega de dados ponto-a-ponto como controle do tamanho dos pacotes e do fluxo de dados. |
|     Rede     |                                                           Realiza o roteamento dos pacotes e define os endereços de origem e destino.                                                          |
|    Enlace    |                                        Encapsula os dados em quadros _(frames)_ e  é responsável por detecção de erros durante a transmissão bit-a-bit.                                        |
|    Física    |                     Define os meios físicos para transmissão e recepção dos bits e especifica alguns parâmetros da rede como tempo de transmissão, cabos, conectores, etc.                     |

### Rede CAN

O protocolo CAN _Controller Area Network_ foi criado na década de 80 por Robert Bosh GmbH visando a comunicação entre dispositivo de controle de automóveis. Estima-se que aproximadamente 720 milhões de ECU's baseadas no protocolo CAN sejam comercializadas por ano.

O protocolo CAN especifica apenas as camadas física e enlace do modelo OSI/ISO. A utilização das camadas superiores ficam a cargo do desenvolvedor para ser projetados segundo a necessidade de cada aplicação.

O barramento CAN é composto por dois condutores, geralmente do tipo cabo de par trançado que proporciona a redução de ruídos. Os cabos são denominados _CAN\_H_ e _CAN\_L_ e podem assumir dois níveis lógicos de tensão **dominante** (0) ou **recessivo** (1).

A _dominância de bit_ é um conceito muito importante da utilizado no protocolo CAN e se assemelha a dominância genética onde a presença de um gene dominante inibe o efeito do gene recessivo. O estado do barramento pode ser dominante ou recessivo e é definido pela diferença entre os níveis de tensão dos dois fios. A referência elétrica é de 2.5V que indica o estado recessivo. O estado dominante é representado pelo nível elétrico do fio _CAN\_H_ para 3.5V e o nível reduzido de tensão para 1.5V do fio _CAN\_L_ gerando uma diferença de potencial de 2V que corresponde ao estado dominante. 

No protocolo CAN o método para arbitragem em casos de conflitos de transmissão simultânea se baseia no conceito de CSMA/CD _(Carrier Sensing Multiple Access with Collisiion Detection)_. Se um nó da rede transmite um bit dominante (0) ao mesmo tempo em que outro nó transmite um bit recessivo (1), o bit dominante vence. Isso significa que não existe atraso para as mensagens de mais alta prioridade.

As mensagens no protocolo CAN são encapsuladas em quadros _(frames)_

