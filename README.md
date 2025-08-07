# Guia Definitivo Git e GitHub

## Iniciando um Repositório

- 1º Passo: Instalar o Git no Computador (Software de Versionamento Local)

- 2º Passo: Configurar o Software de Versionamento
    - git config --global user.name "UserName"
    - git config --global user.email "meu@email.com"

- 3º Passo: Iniciar o Repositório Local
    - git init (cria o ambiente de versionamento na pasta do Projeto)

- 4º Passo: Iniciar o Repositório Online (GitHub) GIT <-> GITHUB (linkar o repositório local com o da nuvem/remoto)
    - git remote add origin link_do_repositorio_github
    - git remote get-url origin (verificar qual link do repositorio remoto está conectado)
    - git remote set-url origin link_do_repositorio_github (alterar o link do repositorio remoto)

- 5º Passo: Adicionar meus Arquivos ao Repositório Local
    - git add nome_do_arquivo (um arquivo por vez)
    - git add . (adicionar todos os arquivos de uma única vez)

- 6º Passo: Git Commit - Criar o Versionamento Local
    - git commit -m "Sua Mensagem"

- 7º Passo: Sincronizar o Repositório Local com o GitHub
    - git push -u origin main (envia todos os commits do ramo "main" do repositório local para o repositório remoto chamado "origin")

- 8º Passo: - Clonar um Repositório da Nuvem (continuar os trabalhos em outro computador)
    - *Baixar e Configurar Git no computador novo (user.name e user.email)*
    - git clone link_do_repositorio_github

- 9º Passo: Atualizar um repositório Local (pegar as alterações feitas no repositório no outro computador)
    - git pull origin main

*Com tudo feito (depois do primeiro commit), sempre adicionar as arquivos, commitar e sincronizar:*

git add .
git commit -m "Mensagem"
git push 
