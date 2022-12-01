# RELATÓRIO DO PROJETO NFS!
![6486bd691a537f281a91660a21a88902](https://user-images.githubusercontent.com/61894277/204932854-58881d2c-90a7-4801-a96e-0e28001cf8be.gif)
_______________________________________________________________________________________________________________________________________

### wiki destinada a apresentar as etapas de iniciação do sistema de arquivos NFS projeto esse passado pelo professor [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) que leciona a disciplina de Sistemas Operacionais do curso de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz (IFMA).
### Projeto feito pelo o discente do 6º período [Benjamim Alves da Silva Borges](https://github.com/BenjamimBorges)
_______________________________________________________________________________________________________________________________________

## SISTEMA NFS 
NFS (Network File System) sistema de arquivos distribuídos com protocolo, feito com base no RPC, com relacionamento client/server entre a máquina que possui um sistema de arquivo a ser distribuído e a máquina que aguarda o acesso a estes sistemas de arquivos.
NFS, é útil para o compartilhamento de diretórios de arquivos entre múltiplos usuários em uma mesma rede.
Não se tem burocracias como senhas ou comandos especiais para lembrar, os usuários trabalham como se o diretório estivesse em suas máquinas locais assim tendo um trabalho mais eficiente e rápido.
_______________________________________________________________________________________________________________________________________

## INCIO DA CONFIGURAÇÃO DO SETUP DE NFS

### FICHA TÉCNICA DO COMPUTADOR UTILIZADO
*  Processador: Intel® Core™ i7-2630QM CPU @ 2.00GHz × 8 
*  Memória ram: 8GB
*  Sistema operacioal: POP OS 22.04.1 LTS
*  Disco: HDD 256GB
*  Placa de rede: FastEthernet/megabit
_______________________________________________________________________________________________________________________________________

## Instalação
 1° baixe e instale o nfs-cliente com o seguinte comando
> `sudo apt install nfs-common`

![instalacao](https://user-images.githubusercontent.com/61894277/204939084-ddc90502-5f20-4739-8427-226e9ff571f7.png)

## Configuração
 2° crie um diretório com o comando `mkdir` ele será montado para o acesso."é indicado que seja o mesmo nome utilizado no server para melhor memorização dos diretórios", o diretório foi criado como mostra o comando `ls`:

![criacao_pasta](https://user-images.githubusercontent.com/61894277/204953346-3324483c-7656-4bdd-85fa-ca7fb18e19e3.png)
![ls](https://user-images.githubusercontent.com/61894277/204955024-e6900486-ebbb-4cc3-b8d9-b4004d4f00a2.png)



3° Logo após abra o arquivo `nano /etc/fstab` e adicione o link do server:
> abrindo o endereço com o nano:

![abrindo fstab](https://user-images.githubusercontent.com/61894277/204954281-d2fcbfd3-720d-474e-be79-f05ca98db2fa.png)


> configurando o server


![config_dispositivo](https://user-images.githubusercontent.com/61894277/204953851-8c6fe9d0-a6f8-4cee-a8c7-e6a99dac55c4.png)


Repare que após o caminho da pasta que criei para ser montada há **nfs rw 0 0**. **nfs** - _Network System File_, **rw** - _sistema de arquivos para leitura e escrita_ , o primeiro 0- Este campo define se o dump do utilitário de backup fará backup do sistema de arquivos. Se definido como o sistema de arquivos "0" ignorado, o sistema de arquivos "1" será copiado e o segundo 0 - o Fsck order informa ao fsck qual ordem verificar os sistemas de arquivos, se definido como "0" o sistema de arquivos será ignorado. Para saber mais veja [aqui](https://help.ubuntu.com/community/Fstab).

Antes de montar definitivamente o diretório /fast, configurei o IP da minha placa como 192.168.0.2 para ser da mesma classe de IP do servidor como mostra a imagem abaixo utilizando do comando ifconfig:


_______________________________________________________________________________________________________________________________________

## TESTES
### Como foi testado?
_______________________________________________________________________________________________________________________________________