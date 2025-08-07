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
