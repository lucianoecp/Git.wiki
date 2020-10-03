### 2. Comandos básicos:

#### 2.1 Pedir ajuda

##### 2.1.1 Geral:

        git help
    
##### 2.1.2 Específico:

        git help <comando_git>
    
#### 2.2 Adicionar arquivos/diretórios
	
        git add . ()	(p/ adicionar arquivos/diretórios)

        git add nome_do_arquivo.txt (p/ adicionar um arquivo em específico)

        git add nome_do_diretorio (p/ adicionar um diretório em específico)

#### 2.3 Repositório Local

        git init (cria um novo repositório)

        git status (verifica o estado dos arquivos/diretórios)

#### 2.4 Repositório Remoto

        git remote (p/ exibir os repositórios remotos)

#### 2.5 Enviar arquivos/diretórios para o repositório remoto

        git push -u origin master (primero push)

        git push (demais push)

#### 2.6 Comitar arquivo/diretório

        git commit nome_do_arquivo.txt (p/ comitar um arquivo)

        git commit nome_do_arquivo1.txt nome_do_arquivo2.txt (p/ comitar vários arquivos)

        git commit nome_do_arquivo.txt -m "minha mensagem de commit" (p/ comitar informando mensagem)

### 3. Branches

#### 3.1 Criando um novo branch

        git branch branch-1
	
#### 3.2 Trocando para um branch antigo

        git checkout branch-1

#### 3.3 Voltar para o branch principal

        git checkout branch-1