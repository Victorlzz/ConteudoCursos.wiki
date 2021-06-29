Fluxograma
É um tipo de diagrama, ferramenta para representar graficamente o algoritmo. Inicio > Entrada...
Diagrama entendido como representação esquemática da documentação dos passos necessários para execução do processo.
Utiliza blocos diferentes para determinadas representações. 

Variáveis
È um espaço na memória do pc destinado a um dado que é alterado durante a execução do algoritmo.
Numericas, Caracteres, Alfanumericas, Logicas.
Tomada de Decisão
Ao escrever o programa decidimos o que fazer dependendo de alguma situação.
Concatenação
Termo usado para designar a operação de juntar duas strings, utiliza o +

Estrutura de Repetição
Logica que permite executar a mesma coisa diversas vezes sem precisar repetir o código.
Linguagem de programação
É uma linguagem escrita e formal que especifica um conjunto de instruções e regras usadas para programas
A funação é servir do meio de comunicaçãp entre o humano e o computador
Alto Nível
São aquelas cuja sintaxe mais se aproxima da nossa linguagem e distancia da maquina. C, PHP, etc
Baixo Nivel
Se aproxima da linguagem da maquina, precisa ter o conhecimento da arquitetura do computador para fazer alguma coisa. Assembly
Compiladas
Linguagem em que o código fonte e executado diretamente pelo sistema operacional ou pelo processador . após ser traduzido por meio de compilação.. Delphi, C#
Interpretadas
É uma linguagem que o código fonte executado por um programa do computador chamado interpretador, que em seguida é executado pelo sistema operacional... Javscript, PHP
Matriz
Coleção de variáveis do memo tipo e acessíveis com um único nome armazenados contiguamente na memoria
Vetores são matrizes de uma só dimensão

Git e GitHub
Controle de versão, armazenamento em nuvem, trabalho em equipe, melhorar seu código, reconhecimento.

Git
Software para versionamento de código, controle de versões. Criado por Linus, mesmo criador do Linux
•	Comando no terminal
o	É um CLI, comand line interface (linha de comando), 
Windows
	Cd, dir, mkdir, del/rmdir
Unix
	Cd, ls, mkdir, rm-rf

Esses comandos podem receber flags que alteram suas funções,
Conceito silence is suceffuly (se o sistema não falarn ada é pq deu certo).
Listar o que tem na pasta
Windows –“ dir”
Linux –“ Ls”

Cd – Change DIrection 
Windows – “CD /” (volta pra base), “cd Windows” (vai para apasta windows),  “cd ..” (volta uma pasta no diretório)
Limpar o terminal – Windows -  “cls”, Linux-  “clear” ou “Crtl+L”.
Tab – autocompletar 
Criar uma pasta
	Mkdir – make a directory. “MKDIR WORKSPACE”
	
“Echo”  - devolve o que foi digitado 
Del – deleta arquivos mas não deleta repositório, ex del hello.txt.
Rmdir – remove o diretório – rmdir workspace /S /Q
SHA1 – Secure Hash Algorith – Algoritmo de Hash Seguro , um algoritmo de encriptação, a saída da encriptação gera uma saída de conjunto de caracter de 40 digitos. A forma curta de representar um arquivo, sempre que roda o arquivo gera uma chave diferente.
Clicar com o botão direito e Git bash here – abre na pasta que escolheu abrir.
Objetos fundamentais Git
Blobs (bolha)– Contem meta dados neles, tipo objeto, tamanho arquivo
Tree( arvores) – Armazena e aponta para blobs e commits, também tem metadados, aponta para um blobo que tem Sha1, a arvore também guarda o nome doa rquivo. Responsável por montar toda a estrutura de onde está o arquivo. 
Commit – aponta pra aarvore e blobs, qlq ateração nestes causa mudanças no commit,

Sistema distribuído seguro – em todas as máquinas de mantenedores tem versões do Git e tem o SHA1 paara segurança

Criando um repositório
Git init – inicializar um repositório do git na pasta em que der o comando
A pasta .git não aparece pq é uma pasta oculta, gerencial do git
Para visualizar a pasta utilizar o –a  mostra arquivos ocultos
Se é a primeira vez que está usando o Git precisa configurar algumas coisas.
Username e email
Git config --global user.email”xxx”
Git config –global user.name”xxx”
Git add *
Git commit –m “commit inicial”
Git Status

Staged -  Arquivos que estão se preparando
O git add moveu o arquivo de untracked para o staged
Mv – comando para mover arquivos.. mv “arquivo” ./”ONDE IRÁ”
Git push origin master
Git pull origin master
Conflito de versão, precisa fazer o pull e editar o arquivo manualmente e fazer o add, commit novamente e depois o push.
Para clonar o repositório do GitHub utilizar, o git clone “url”

SQL Server
Banco relacionais
Atomicidade – Garantir que todos os dados estaõ corretos para colocar na tabela.
Consistência de Dados – Só vai persistir quando a informação estiver completa e pronta pra ser persistidas em todos os bancos. 







 Entity Framework
É um ORM (mapeador relacional de objeto) permite qu desenvolvedores trabalhem com um banco de dados usando objetos. Elimina anecessidade da maioria do código de acesso a dados
Database First
Banco de dados criados antes da aplicação
Le o banco de dados e faz uma enganharia reversa criando as classes
Model first
Cria primeiro o modelo e depois a base de dados – EDM
Code first
Primeiro cria as classes e oEntity cria o banco de dados, classes POCO (Plan Old clr Objects)

Data Annotation
Permite criar atributos e métodos em nossas classes para alterar convenções padrão e personalizar comopramentos
Principais atributos
Recquired
Regular expression. – valida o campo por expressão regular
Display – Nome a ser mostrado em todas interfaces de usuário
StringLength – determina a quantidade máxima de caracteres que poderá ser informada
MinLength – determina quantidade mínima de caracteres que poderá ser informada.
Display format
Range

Migrations – É um recurso que oeferecu uma maneira de atualizar de forma incremental o esquema de banco de dados par manter em sincronia com o modelo de classe, pode fazer downgrade caso desse voltar o banco de dados para a versão anterior

CreateDatabaseifnot – só cria o banco de dados caso ele não exista, se utilizar essa estratégia e realizar atualização no modelo de classes, perde todos os dados
DropCreatDatabaseALways – apaga o banco de dados e remove o banco dedadso e cria outro
DropCreatdatabaseifmodelchanges – apaga o banco e recria sempre que identifica uma alteração e cria de novo
-_______________
ASP .NET MVC
MVC
Padrao de arquitetura – 
Model, Controller, View
Muito utilizado pq divido o projeto em camadas
Isolamento das regras de negócios,
Camada Model – reponsavel pela leitura e escrita de dados e validações
View – Interaç´~ao com usuário, aprenas exibe os dados
COntroller – recebe as requisições e controla qual model usar e qual vire sera mostrado

ROutes – 
Requisições  são enviadas para uma ação da controler, sem a necessidade de cada url possuir arquivo físico
Quando uma aplicação ASP .NET MVC é criada já é configurado um padrão de rota default
url:”{controller}/{action}/{id}
defaults: new {controller = “Home”. Action =”Index”. Id =”UrlParameter.Optional
Mas é possivel criar custom routes – o que torna url mais amigável para o usuário e mais acessível

ACtion Results
Resultado de uma ação feita pela controller
HTTP Verbs
Get, POSTO, PUT/PATCH, Delete
Razor 
View engine utilizada no ASP. NET MVC
Simplifica o desenvolvimento deixa mais legivel o código
Middlewares – Componentes(classes) que é executado em todas as solicitações na aplicação ASP NET, normalmente existem vários e nos determinados a ordem emque são executados. Cada middleware adiciona ou modifica a solicitação HTTP
Startup
Classe responsável por iniciar o projeto
ConfigureServices, é o método responsável por registrar as classes ao contêiner de injeção de dependência após isso a classe pode ser usada em qualquer lugar da aplicação desde que incluída no construtor da classe que deseja usar
Configure
Controla o pipeline da apicação, ele que define os middlewares que serão utilizados.


API 
Integração entre sistemas
Rest – Conjuntos de princípios que quando aplicados de maneiora correta em uma pliacação beneficia com a arquitetura e padrões da própria web, uma aplicação que é capaz de aplicar tais princípios eh chamada de Restrul
Swagger – é um projeto composto por algumas ferramentas para auxiliar o desenvolvedor de API em algumas tarefas

