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
