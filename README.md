# Guia definitivo de GIT e GITHUB 

## Criando um repositório 

// 1º Passo - Instalar o GIT ( Software de Versionamento Local ) 

// 2º Passo - Configurar o GIT - ( Usar o terminal (Bash ou CMD) para configurar )
    - git config --global user.name "UserName"
    - git config --global user.email "meu@email.com"

// 3º Passo - Iniciar new Versionamento dentro das pasta do projeto
    - git init ( comando deve ser executado dentro da pasta do projeto a ser versionado )

// 4º Passo - Criar um repositório online ( GitHub ) 
    - Criar na página do GitHub

// 5º Passo - Linkar meu repositório Local com meu repositório Online ( Git <-> GitHub) 
    - git remote add origin htttps://link.domeu.repositorio.git
    - git remote get-url origin ( retorna o link do repositório online )
    - git remote set-url origin ( modifica o link do repositório online )

// 6º Passo - Adicionar arquivos ao versionamento 
    - git add +nomeDoArquivo 
    - git add . ( adicionar todos os arquivos da pasta do projeto)  

// 7º Passo - Criar o commit ( responsável pelo versionamento local )
    - git commit -m " Seu Comentário para o Versionamento "

// 8º Passo - Sincronização com o GitHub ( mandar para a nuvem )
    - git push -u origin main 


// 9º Passo - Clonando um repositório do GitHub
    - git clone +linkdorepositóriooonline

// 10º Passo - Atualizar arquivos locais com os da nuvem 
    - git pull 


## Criando um versionamento colaborativo 

