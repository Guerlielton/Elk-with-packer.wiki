# Stack Elk
Projeto com hashicorp packer e terraform para criação da stack do elasticserch.

Objetivo deste projeto é coletar informações de logs da própria instância que será instalado o ELK como também coletar logs de outras instâncias sendo necessário a instalação do filebeat nas máquinas clientes deixarei um exemplo desta instalação com terraform. 

Pré-requisitos para o projeto.

- [Packer](https://www.packer.io/downloads)

- [Terraform](https://www.terraform.io/downloads.html)

- [Aws cli](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv1.html)

Escolha seu sistema operacional para instalação das ferramentas neste projeto utilizei o linux ubuntu 20.04 para todas as configurações.

Após a instalação dos pacotes iremos seguir com o processo de configuração para o aws cli utilizando o comando 
```aws configure``` ele irá solicitar o seu aws access key e secret access key e a região, caso a região não seja passada podemos definir em nosso código.
```
aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```
Após estes parâmetros serem informados o packer e o terraform conseguirá trabalhar de forma que não precisaremos passar esses dados sensíveis direto em nosso código.

Neste projeto estarei utilizando o packer e o terraform para criamos a imagem com o ELK, usando o packer iremos construir a imagem e instalar todos os componentes necessários para a stack do elasticsearch subir criando uma AMI Amazon machine image, depois com o terraform iremos construir toda a configuração de infra na aws.


# Packer

No packer iremos trabalhar com arquivos .json nele iremos definir cada passo do nosso build como tipo da instância, nome, vpc e subnet, imagem base, dentro desse arquivo .json iremos definir o ```provisioners``` que será a parte que vai por a mão na massa dentro do código através dele iremos realizar a cópia dos arquivos e script de configuração que serão instalados na máquina remota, neste lab utilizei uma instância ```t2.micro``` da aws tive que adicionar um swap de memória para o Elk subir com uma performance um pouco melhor, o ideal seria utilizarmos uma instância ```t2.medium``` mas neste caso aproveitei os recursos de free tier da aws para o lab. Ainda no packer iremos construir dois arquivos em shell script que serão responsáveis por criar a nossa configuração dentro da máquina remota e inicializar os serviços neste caso utilizei scripts um chamado ```install_elk.sh``` que realizar todo o processo de instalação da stack do elk e adição de swap para instância, e outro script  com nome ```start_services.sh``` Ele realizará o processo de inicialização dos serviços, nesses scripts definir os processos como usuário root para evitarmos qualquer erro na instalação e a inicialização dos serviços, esses scripts ficam definidos dentro do arquivo .json na parte de ```provisioners```.

Para construirmos a imagem iremos utilizar os seguintes comandos dentro da pasta onde se encontra os arquivos do packer. ubuntu:/Packer$ packer init o comando é usado para baixar os binários do plugin do Packer. (**Este é o primeiro comando que deve ser executado ao trabalhar com um modelo novo ou existente**,informação retirada da doc oficial do packer). Após isso utilizaremos o comando ``` ubuntu:/Packer$ packer build arquivo.json ``` ele será o responsável pela construção da nossa AMI na aws esse processo e um pouco demorado caso ocorra tudo certo dentro dos arquivos de configuração teremos sucesso na criação da nossa imagem e poderemos seguir para o próximos passo com o terraform, caso ocorra algum erro packer retornará o ponto onde a falha ocorreu para que possamos corrigir e seguir com o processo.

# Terraform

No terraform iremos trabalhar com arquivos na extensão .tf realizei a configuração de cada recurso em arquivos separados onde cada qual será responsável por construir um recurso dentro da aws, realizei a criação de um arquivo chamado variables.tf nele será definido as variáveis para nossos códigos. Após o processo de construção dos nossos scripts iremos entrar na pasta onde os arquivos .tf se encontram e iremos utilizar os seguintes comandos ```Ubuntu:/terraform$ terraform init``` o terraform init será responsável pelo processo de download dos arquivos necessários para o funcionamento do nosso script como por exemplo o provider aws que está definido no arquivo ```main.tf``` do nosso código podemos utilizar o comando ```Ubuntu:/terraform$terraform fmt``` para realizamos a formatação dos nosso codigos esse comando irá realizar a identação dos arquivos deixando todos no mesmo padrão, após essa verificação iremos inicia o plano de nossa infraestrutura com o comando ```Ubuntu:/terraform$ terraform plan``` esse comando irá listar todos os recursos que serão criados dentro da aws, após esta etapa iremos fazer o apply que efetivamente irá criar nossos recursos na Aws com o comando ```Ubuntu:/terraform$ terraform apply``` ele listará novamente os recursos e solicitará a confirmação para aplicar os recursos podemos passar esse comando com um auto-aprove mais temos que ter cuidado na utilizacao. Após todos os testes utilizaremos o comando ```Ubuntu:/terraform$ terraform destroy``` para remover todos os recursos criado para que não tenhamos nenhum tipo de cobrança.

Com o terraform realizamos a construção de toda infra necessária para que nossa AMI criada pelo packer funcione corretamente.

# ElasticSearch
Após a criação da infra com o terraform apply iremos logar no painel do kibana com o ip público e a porta 5601 Ex: 192.168.2.10:5601 gerado no processo, nesse ambiente definir uma política de acesso na criação do security group no terraform permitindo apenas meu ip público local o acesso ao painel do kibana.

![](https://uploaddeimagens.com.br/images/003/212/552/original/home_elastic.png?1619379583)

Após o acesso iremos selecionar a opção ```Manage``` e iremos para próxima tela para criação do index. 

![](https://uploaddeimagens.com.br/images/003/212/554/original/step1.png?1619379757)
Nesta tela selecionaremos a opção ```Kibana Index Patterns```  e iremos escrever de acordo como na imagem ```logstash-*``` para que possamos pegar qualquer versão do logstash passaremos para próxima tela clicando em next step.
![](https://uploaddeimagens.com.br/images/003/212/562/original/step2.png?1619380082)
Neste passo iremos selecionar a opção ```@timestamp``` e depois ```Create index pattern``` para finalizar o processo de criação dos index do Kibana e seguiremos para visualização dos logs na próxima tela.
![](https://uploaddeimagens.com.br/images/003/212/573/original/LogEC2web.png?1619380556)
Nesta tela iremos selecionar a opção Kibana e Discover e logo após selecionar nosso index criado nos passos anteriores esta opção se encontra no menu lateral, após isso iremos aguardar os logs das nossas instâncias serem carregados e assim finalizamos nosso processo de instalação.



