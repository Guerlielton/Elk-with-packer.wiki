# Stack Elk
Projeto com hashicorp packer e terraform

Objetivo do projeto coletar informações de logs da própria instância que será criada como também coletar logs de outras instâncias sendo necessário a instalação do filebeat nas máquinas clientes ao servidor. 

Pré-requisitos para o projeto.

- Packer

- Terraform

- Aws Cli

Neste projeto estarei utilizando o packer e o terraform para criamos a imagem com o ELK, usando o packer iremos construir a imagem e instalar todos os componentes necessários para a stack do elasticsearch subir criando uma AMI Amazon machine image, depois com o terraform iremos construir toda a configuração de infra na aws.

Aqui estão os link para instalação do [Packer](https://www.packer.io/downloads),[Terraform](https://www.terraform.io/downloads.html),[Aws cli](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv1.html) escolha o seu sistema operacional para instalação das ferramentas neste projeto utilizei o linux ubuntu 20.04 para todas as configurações.

Após a instalação dos pacotes iremos seguir com o processo de configuração para o aws cli utilizando o comando 
```aws configure``` ele irá solicitar o seu access key e secret access key e a região, caso a região não seja passada podemos definir em nosso código.
```
aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```
Após estes parâmetros serem informados o packer e o terraform conseguirá trabalhar de forma que não precisaremos passar esses dados sensíveis direto em nosso código.
# Packer

No packer iremos trabalhar com um arquivos .json nele iremos definir cada passo do nosso build como tipo da instância, nome, vpc e subnet, imagem base, dentro desse arquivo .json iremos definir o provisioners que será a parte que vai por a mão na massa dentro do código através dele iremos realizar a cópia dos arquivos,script de configuração que serão instalados na máquina remota, neste lab utilizei uma instância ```t2.micro``` da aws tive que adicionar um swap de memória para o Elk subir com uma performance um pouco melhor, o ideal seria utilizarmos uma instância ```t2.medium``` mas neste caso aproveitei os recursos de free tier da aws para o lab. Ainda no packer iremos construir um arquivo em shell script ele que será responsável por criar a nossa configuração dentro da máquina remota neste caso utilizei dois scripts um chamado ```install_elk.sh``` que realizar todo o processo de instalação da stack do elk e adição de swap para instância, já no script ```start_services.sh``` Ele realizará o processo de start dos serviços nesse dois scripts definimos os processos como usuário root para evitarmos qualquer erro na instalação chamada para esses scripts e definada dentro do arquivo .json citado ateriomente.

# Terraform




