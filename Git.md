# Git: Guia de comandos básicos

### 1. Configurações iniciais:

##### 1.1 Define o usuário do git

        git config --global user.name "Luciano Arruda"

##### 1.2 Define o email 

        git config --global user.email lucianoarruda@aluno.uema.br

##### 1.3 Define o editor

        git config --global core.editor vim

##### 1.4 Listar configurações

        git config --list

### 2. Comandos básicos:

#### 2.1 Pedir ajuda

##### 2.1.1 Geral:

        git help
    
##### 2.1.2 Específico:

        git help <comando_git>
    
#### 2.2 Adicionar arquivos/diretórios
	
##### P/ adicionar arquivos/diretórios:
        git add . ()

##### P/ adicionar um arquivo em específico:
        git add nome_do_arquivo.txt 

##### P/ adicionar um diretório em específico:
        git add nome_do_diretorio

#### 2.3 Repositório Local

##### P/ criar um novo repositório:
        git init

##### P/ verificar o estado dos arquivos/diretórios:
        git status

#### 2.4 Repositório Remoto

##### p/ exibir os repositórios remotos:
        git remote

#### 2.5 Enviar arquivos/diretórios para o repositório remoto

##### Primeiro push:
        git push -u origin master

##### P/ os Demais:
        git push

#### 2.6 Comitar arquivo/diretório

##### P/ comitar um arquivo:
        git commit nome_do_arquivo.txt 

##### P/ comitar vários arquivos:
        git commit nome_do_arquivo1.txt nome_do_arquivo2.txt 

##### P/ comitar informando uma mensagem
        git commit nome_do_arquivo.txt -m "minha mensagem de commit"

#### 2.7 Remover arquivo/diretório

##### p/ remover arquivo
	git rm meu_arquivo.txt

##### p/ remover diretório 
	git rm -r diretorio 

#### 2.8 Exibir histórico
	
	git log

#### 2.9 Atualizar repositório local de acordo com o repositório remoto

	git pull ## atualiza os arquivos no branch atual

#### 2.10 Clonar um repositório remoto já existente

	git clone https://github.com/lucianoecp/Poo20201.git

### 3. Branches

#### 3.1 Criando um novo branch

        git branch branch-1
	
#### 3.2 Trocando para um branch antigo

        git checkout branch-1

#### 3.3 Voltar para o branch principal

        git checkout branch-1