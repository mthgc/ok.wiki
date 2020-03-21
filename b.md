      ##   DOWNLOAD:

Para realizar o download é simples, basta  clonar o repositório Git através de linha de comando:

`git clone -b thesis_version https://github.com/fernnf/vsdnemul.git `


       ##   INSTALAÇÃO:

Para realizar a instalação do vSDNEmul é substancial o uso do Sistema Operacional Linux (4.3 ou posterior) e o Python (3.6 ou posterior). Para auxiliar a instalação segue o [video de instalação](https://www.youtube.com/watch?v=WLKJm7KhurI).

De início é necessário verificar se os requisitos de software necessários para o uso da ferramenta estão instalados na máquina. Os requisitos são:

* Docker (17.12.0-ce ou posterior)
* OpenvSwitch (2.9 ou posterior)
* IPRoute2 (4.11.0 ou posterior)
* Ryu (4.28 ou posterior)


Caso não estejam instalados os itens ou parte deles, é necessário executar os comandos a seguir para que ocorra a instalação dos softwares necessários para executar corretamente a biblioteca vSDNEmul. Primeiro acessar o diretório e depois instalar os requisitos:

 `cd vsdnemul`
 `pip3 install -r requirements.txt`

Entretanto, caso os softwares estejam de acordo com o necessário, então basta seguir a instalação. Primeiro acessar o diretório vsdnemul e, em seguida,  executar o comando de instalação da biblioteca vSDNEmul.

 ` cd vsdnemul`

 `./install.sh all`

Se a instalação ocorreu de maneira adequada, é possível utilizar a ferramenta e executar topologias. Para testar se o vSDNEmul estar funcionando, basta acessar o diretório de exemplos e executar uma das topologias presentes nele.

 `cd examples`

 `sudo python3 script.py`
 
Se ocorrer algum erro de inicialização da topologia ou ser fechada forçadamente, os comandos que solucionam esses problemas são

`docker stop $(docker ps -a -q)`

`docker rm $(docker ps -a -q)`

`rm -rf /var/run/netns/`

E assim é possível rodar a topologia novamente.
