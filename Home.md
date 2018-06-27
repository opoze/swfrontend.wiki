

# Sistema Teste Para SafeWeb

Procedimentos para instalação
Sistema testado no navegador Google Chrome.
Conforme pedido o sistem vem com um usuário cadastrado, do tipo Administrador
  - Usuário: admin@gmail.com
  - Senha: admin
Para acessar o sistema é necessário rodar o servidor PHP(1) e Angular(2)

A tarefa foi dividida em duas partes: FrontEnd e API.
Ambos estão disponíveis no GitHUb.

  -FrontEnd Angular:   https://github.com/opoze/swfrontend.git
  -API PHP:            https://github.com/opoze/swapi.git


(1) API: PHP (Procedimentos)

    (Dependências)
    - Depenência PHP em php.net
      php com suporte a MSsql. para tanto instalar módulo php-sybase
    - Composer gerenciador de pacoter para php em https://getcomposer.org/

    (instalação Window/Linux, comandos entre aspas)
    1 Abrir console
    2 Clonar repositório GIT com:                 "git clone https://github.com/opoze/swapi.git"
    3 Acessar o diretório raiz do projeto com:    "cd swapi"
    4 Instalar dependencias :                     "composer install"
    5 Configurar Banco de dados(OPCIONAL)         editar arquivo oculto .env na raiz do projeto (já esta configurado para usar MSSql online **)
    6 Criar estrutura no banco de daddos com:     "php artisan migrate"
    7 Inicializar dados de teste no banco com:    "php artisan db:seed"
    8 Rodar servidor de testes com:               "php artisan serve"

    * Os Comando 6, 7 só funcionam com o banco de dados criado.
      e a qualquer momento pode-se usar php artisan migrate:rollback para zerar o banco de dados e repetir os comando 6 e 7

    Se tudo ocorrer bem o servidor, API estara escutando em http://localhost:8000
    este enderaço já está configurado no FrontEnd Angular.
    Para procedimentos para utilização com webserve por favor consultar (Opcional)

(2) FrontEnd: Angular (Procedimentos)

  (Dependências)
    - Dependencia: Git (Obrigatório GIT client instalado)
        https://git-scm.com/
    - Dependência: Node Última Versão e Node Package Manager
        https://nodejs.org/en/

    (instalação Window/Linux, comandos entre aspas)
    1 Abrir console
    2 Clonar repositório GIT com:                 "git clone https://github.com/opoze/swfrontend.git"
    3 Acessar o diretório raiz do projeto com:    "cd swfrontend"
    4 Instalar Angular-Cli com :                  "npm install -g @angular/cli"
    5 Instalar dependencias node com :            "npm install"
    6 Rodar servidor de testes com:               "ng serve"

    Se tudo correr bem será possível acessar a url atravéz de um navegador: http://localhost:4200


(3) Não há a necessidade de instalar e configurar MSSql e Webserver
  ** MSSql:
    Não há necessidade de instal\r e configurar um servidor MSSql
    Pois já há um online configurado.
    Basta ter acesso a internet e nenhum bloqueio de tráfego na porta 1433.

    (Opcional) Outros Bancos
    (Opcional) Alterar arquivo .env na pasta raiz do projeto. Pode-se usar tanto MySql, PostgreSql ou Mssql
      - Obs: depos de alterado e preciso reiniciar o servidor com php artisan serve.
      DB_CONNECTION=sqlsrv
      DB_HOST=den1.mssql1.gear.host
      DB_PORT=1433
      DB_DATABASE=swmssql
      DB_USERNAME=swmssql
      DB_PASSWORD=Hl5dJ!19R~Yn

      O arquivo .env possui um exemplo de configuração ppara PostgreSql comentado.
