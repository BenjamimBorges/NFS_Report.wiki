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


Repare que após o caminho da pasta que criei para ser montada há **nfs rw 0 0**. **nfs** - _Network File System_, **rw** - _read write, sistema de arquivos para leitura e escrita_ , o  primeiro "0" define se o dump do usuario de backup fará backup do sistema de arquivos. Se for definido como sistema de arquivos "0" deve ser ignorado, o sistema de arquivos "1" será copiado, já o segundo "0" - o Fsck order diz ao fsck em qual ordem verificar os sistemas de arquivos, se for definido como "0" o sistema de arquivos será ignorado. 
> para mais informações [aqui](https://help.ubuntu.com/community/Fstab).


4º `AVISO` antes de montar definitivamente o diretório, configure o IP da sua placa com IP na classe do server, eu demonstro aqui com o comando `ifconfig`:

![ifconfig](https://user-images.githubusercontent.com/61894277/204956775-9e74f120-2296-4d06-b5b2-321f6505155c.png)


logo apos chequei minha conexão com o server através do comando `ping`

![ping_server](https://user-images.githubusercontent.com/61894277/204956868-56cc4596-55bc-4c2b-8e9e-05d4f25aa1d8.png)

5º Feito as configurações e a checagem de conexão com o servidor, o proximo passo é a montagem com o seguinte comando:
> `mount 192.168.0.1:/fast /media/fast`

![montagem](https://user-images.githubusercontent.com/61894277/204957746-a8063802-cb07-4a8c-bfd8-7b077fd59f0a.png)

______________________________________________________________________________________________________________________________________

## TESTES
### Como foi testado?

O teste de NFS foi feito usando um cabo cat5e, foram transferidos arquivos de aproximadamente 1MB, 10MB, 50MB, 100MB, 1GB, 5GB e 10GB. Será medido o tempo decorrido com o comando `time rsync -avh --info=progress2 --stats pastaorigem pastadestino`

`1MB`

![teste_1mb](https://user-images.githubusercontent.com/61894277/204959314-ef7eab25-1d76-45bc-8528-19b2474cc823.png)


`10MB`

![TESTE_10MB](https://user-images.githubusercontent.com/61894277/204961230-05d6d755-7518-4980-a6b2-78538a2a4a8a.png)


`50MB`

![teste_50mb](https://user-images.githubusercontent.com/61894277/204959362-c7267064-7f5f-402b-9400-0d2aa10c2e6c.png)


`100MB`

![teste_100mb](https://user-images.githubusercontent.com/61894277/204959377-b8a47649-8f7d-4e84-9ec0-eb0814bc2fa8.png)


`1GB`

![teste_1GB](https://user-images.githubusercontent.com/61894277/204959394-7a81f3af-2c6d-472d-9ccc-db1ae64cb033.png)


`5GB`

![teste_5gb2](https://user-images.githubusercontent.com/61894277/204965490-1c0cbf3c-721c-4c2d-97bd-c20f920b2cbd.png)


`10GB`

![teste_10GB](https://user-images.githubusercontent.com/61894277/204959474-3734b1ca-8bb0-4cfd-8c60-6fe59b9ec5a2.png)


ao utiliar o comando `iptraf` é possivel ver o trafego do arquivo.

![Captura de tela de 2022-11-30 21-07-24](https://user-images.githubusercontent.com/61894277/204960270-197a530b-6ede-451b-a8f3-a8d7690a0a96.png)
___________________________________________________________________________________________________________________________________________
## CONCLUSÃO

| ARQUIVO | TEMPO DE TRANSFERENCIA/s | TAXA DE TRANSFERENCIA (MB/S) |
|--- |--- |--- |
| 1MB| 15,54| 0,07380 |
| 10MB | 10,2 | 6,13 |
| 50MB| 8,58| 8,34|
| 100MB | 21,02 | 4,98 |
| 1GB| 480| 2,24|
| 5GB | 484 | 11,37 |
| 10GB| 1046| 10,56|


Concluo que todo o sistema NFS obteve uma ótima performance, mesmo com periféricos inferiores(placa megabit) porém o cabo cat5e compensou essa descrepância.

