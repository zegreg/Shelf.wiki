 Autores: Hugo Leal, José Oliveira, Filipa Estiveira





<td align='justify'>


###Apresentação dos requisitos necessários para TeamWork03

----------
*> Servidor HTTP*
<br><br>
 
    Este projecto consiste na implementação de uma componente servidor HTTP e respectivos clientes.

<br>
Nesta fase do projecto será alterada a aplicação existente, para que passe a permitir a realização de pedidos HTTP, ao servidor previamente desenvolvido. Estes pedidos serão feitos através do rich client (user interface) e a resposta será devolvida em JSON.<br>
Vamos também permitir que a interacção com o servidor seja feita via browser, sendo que, neste caso a resposta deve ser devolvida em HTML.

<br>

**1 - Divisão em módulos:**

A *Shelf*(pom) foi partida em dois módulos, nomeadamente, *aplications*(pom) e *backend*(pom), o módulo *aplications* foi ainda partido em três sub-módulos, *commandline*(jar), *distributed*(pom) e *GUI*(jar). O módulo *distributed* foi ainda partido em dois sub-módulos, nomeadamente, *server*(jar) e *client*(jar).
Relativamente ao módulo *backend*, este também foi partido em dois sub-módulos, *domain*(jar) e *parser*(jar).<br><br>
O pom.xml pai, Shelf, apresenta-se da seguinte forma:<br><br>

	<groupId>Shelf</groupId>
	<artifactId>Shelf</artifactId>
	<version>1.0-SNAPSHOT</version>
	<packaging>pom</packaging>


	<modules>
		<module>backend</module>
		<module>applications</module>
	</modules>


	<properties>
		<sonar.jdbc.username>sonar</sonar.jdbc.username>
		<sonar.jdbc.password>sonar</sonar.jdbc.password>
		<!-- SERVER ON A REMOTE HOST -->
		<sonar.host.url>http://localhost:9000</sonar.host.url>
	</properties>

<br><br><br>

*> Dependecies (Framework):*



<li>JUnit - JUnit é uma framework open source projectada com a finalidade de escrita e execução de testes na linguagem de programação Java. JUnit permite que o programador construa incrementalmente conjuntos de testes para medir o progresso e detectar efeitos colaterais indesejados. Os testes podem ser executados de forma contínua. Os resultados são fornecidos imediatamente. Vários testes podem ser executados simultaneamente. Não são necessários julgamentos humanos subjectivos ou interpretações dos resultados dos testes. A simplicidade do JUnit torna possível para o programador tratar erros quando são detectados.
<li>SLF4J - Esta framework simples Logging para Java (SLF4J) serve como uma fachada simples ou abstração para vários quadros de registro, como java.util.logging, logback e log4j. SLF4J permite que o usuário final ligue o quadro de log desejado apenas no momento da implementação. Note-se que SLF4J-permitindo sua biblioteca / aplicação implica a adição de apenas uma única dependência obrigatória, ou seja, slf4j-api-1.7.10.jar.
Este *logger* vai permitir retornar, numa janela, as informações referentes a erros na aplicação.
<li>Jetty - Jetty é um servidor HTTP e Servlet Container 100% escrito em Java. A grande vantagem do Jetty é a sua fácil configuração. Ele também foi o pioneiro a usar I/O assíncrono para aguentar uma carga maior de usuários simultâneos sem depender da antiga estratégia thread-per-connection.
<li>Gson - Google Gson é uma biblioteca Java que pode ser usado para converter objectos Java em formato JSON. E também pode ser usado para converter o JSON em objectos Java equivalentes. Gson está entre poucos que não necessitam de quaisquer classes java pré-anotado OU sourcecode de classes Java.

<br>

*> Pom.xml (Applications):*<br><br>

	<parent>
		<groupId>Shelf</groupId>
		<artifactId>Shelf</artifactId>
		<version>1.0-SNAPSHOT</version>
	</parent>

	<modules>
		<module>cmdLine</module>
		<module>distributed</module>
		<module>gui</module>
	</modules>



<br>
----------
<br><br>


**2 - Conexão HTTP Client/Server:**


O que é o protocolo HTTP?<br><br>
O HTTP funciona como um protocolo de requisição-resposta no modelo computacional cliente-servidor. Um navegador web, por exemplo, pode ser o cliente e uma aplicação num computador que hospeda um sítio da web pode ser o servidor. O cliente submete uma mensagem de requisição HTTP para o servidor. O servidor, que fornece os recursos, como arquivos HTML e outros conteúdos, ou realiza outras funções de interesse do cliente, retorna uma mensagem resposta para o cliente. A resposta contém informações de estado completas sobre a requisição e pode também conter o conteúdo solicitado no corpo de sua mensagem.<br>
Um navegador web é um exemplo de agente de usuário. Outros tipos de agentes de usuário incluem o software de indexação usado por provedores de consulta (web crawler), navegadores vocais, aplicações móveis e outros software que acessam, consomem ou exibem conteúdo web.<br>
O HTTP é projectado para permitir intermediações de elementos de rede para melhorar ou habilitar comunicações entre clientes e servidores. Os sites web de alto tráfego geralmente beneficiam com servidores de cache web que entregam o conteúdo em nome de servidores de upstream para melhorar o tempo de resposta. Os navegadores web armazenam recursos web acessados anteriormente e reutilizam-nos quando possível para reduzir o tráfego de rede. Servidores proxy HTTP nas fronteiras de redes privadas podem facilitar a comunicação para o cliente sem um endereço globalmente roteável (onde é permitido interligar duas redes), transmitindo mensagens com servidores externos.<br>

O protocolo HTTP faz a comunicação entre o cliente e o servidor por meio de mensagens. O cliente envia uma mensagem de requisição de um recurso e o servidor envia uma mensagem de resposta ao cliente com a solicitação.<br>
Uma mensagem, tanto de requisição como de resposta, é composta por uma linha inicial, nenhuma ou mais linhas de cabeçalhos, uma linha em branco obrigatória finalizando o cabeçalho e por fim o corpo da mensagem, opcional em determinados casos. Vamos então apresntar os campos que compõem uma mensagem mais detalhadamente, ou seja, o HTTP apresenta o sítio ou local onde está a página da Internet.<br>

O cabeçalho da mensagem (header) é utilizado para transmitir informações adicionais entre o cliente e o servidor. Ele é especificado imediatamente após a linha inicial da transação (método), tanto para a requisição do cliente quanto para a resposta do servidor, seguido de dois pontos (:) e um valor. Existem quatro tipos de cabeçalhos que poderão ser incluídos na mensagem os quais são: general-header, request-header, response-header e entity-header.<br>

Uma mensagem HTTP pode conter um corpo de dados que são enviados abaixo das linhas de cabeçalho. Numa mensagem de resposta, o corpo da mensagem é o recurso que foi requisitado pelo cliente, ou ainda uma mensagem de erro, caso este recurso não seja possível. Já numa mensagem de requisição, o corpo pode conter dados que serão enviados directamente pelo usuário ou um arquivo que será enviado para o servidor. Quando uma mensagem HTTP tiver um corpo, poderão ser incluídos cabeçalhos de entidades que descrevem as suas características, por exemplo, o Content-Type que informa o tipo MIME (Multipurpose Internet Mail Extensions) dos dados no corpo da mensagem e o Content-Length que informa a quantidade de bytes que o corpo da mensagem contém. Seguem abaixo alguns tipos MIME:<br><br>

	Exemplo:			Descrição:

	text/plain -		Arquivo no formato texto (ASCII);
	text/html -			Arquivo no formato HTML, utilizado
						como padrão para documentos Web;
	Image/gif -			Imagem com o formato GIF;
	Image/jpeg -		Imagem com o formato JPEG;
	application/zip -	Arquivo compactado.

<br><br>

Uma mensagem de requisição do cliente é composta pelos seguintes campos: uma linha inicial (Request-Line); linhas de cabeçalhos (Request-header); uma linha em branco obrigatória e um corpo de mensagem opcional. A linha inicial de uma requisição é composta por três partes separadas por espaços: o método (Method), a identificação do URI (Request-URI) e a versão do HTTP (HTTP-Version) utilizado.<br>
O Request-URI é um identificador uniforme de recurso (Uniform Resource Identifier) que identifica sobre qual recurso será aplicada a requisição. No protocolo HTTP, o tipo de URI utilizado é chamado de URL (Uniform Resource Locater), composto pela identificação do protocolo, pelo endereço do computador servidor e pelo documento requisitado.<br>

O protocolo HTTP define oito métodos (GET, HEAD, POST, PUT, DELETE, TRACE, OPTIONS e CONNECT) que indicam a ação a ser realizada no recurso especificado. O método determina o que o servidor deve fazer com o URL fornecido no momento da requisição de um recurso. Um servidor HTTP deve implementar ao menos os métodos GET e HEAD.<br>


<li> GET - solicita algum recurso como um arquivo ou um script CGI (qualquer dado que estiver identificado pelo URI) por meio do protocolo HTTP;
<li> HEAD - é uma variação do GET em que o recurso não é retornado. É usado para obter metainformações por meio do cabeçalho da resposta, sem ter que recuperar todo o conteúdo;
<li> POST - envia dados para serem processados (por exemplo, dados de um formulário HTML) para o recurso especificado. Os dados são incluídos no corpo do comando. A sua utilização numa requisição ocorre quando é necessário enviar dados ao servidor para serem processados, geralmente por um programa script identificado no Request-URI. Uma requisição por meio desse método requer sempre que as informações submetidas sejam incluídas no corpo da mensagem e formatadas como uma query string, além de conter cabeçalhos adicionais especificando o seu tamanho (Content-Length) e o seu formato (Content-Type). Por isso, este método oferece uma maior segurança em relação aos dados transferidos, ao contrário do método GET que os dados são anexados a URL, ficando visíveis ao usuário;
<li> PUT - envia determinado recurso;
<li> DELETE - exclui o recurso;
<li> TRACE - ecoa o pedido, de maneira que o cliente possa saber o que os servidores intermediários estão mudando em seu pedido;
<li> OPTIONS - recupera os métodos HTTP que o servidor aceita;
<li> CONNECT - serve para uso com um proxy que possa se tornar um túnel SSL (um túnel pode ser usado, por exemplo, para criar uma conexão segura).<br><br>

A conexão/protocolo HTTP vai chamar a classe ShelfManagerServerApp, isto é, esta é a classe responsável por reconhecer o protocolo HTTP para fazer o tratamento de IO em conformidade.<br>
Esta classe é a classe responsável pela conexão ao URL, usando a porta 8081.<br>
O *handler* (do tipo Servlet Handler) tem a responsabilidade de chamar o ShelfManagerServlet (que estende HTTPServlet) que recebe tudo e tem os métodos *doGet* e *doPost*.<br>


**3 - Cliente:**

O módulo GUI é responsável por chamar a classe ActionCommand que por sua vez é responsável pela classe HTTPURLCommand que irá chamar/ligar ao servidor.<br>


**4 - Servidor:**

O módulo do Servidor é o módulo responsável por chamar a classe ShelfManagerServlet que por sua vez tem a respionsabilidade de chamar a classe referente ao Parser que posteriormente tem a responsabilidade de chamar a classe Response.<br>

**5 - Conexões URL:**

A URLConnection é uma classe abstracta que representa as conexões activas para o recurso especificado pela URL.<br>

<li> Proporciona mais controlo sobre a interacção com o servidor do que a classe URL. Pode inspeccionar os cabeçalhos enviados por um servidor e, posteriormente, determinar os campos dos cabeçalhos do cliente. Pode enviar dados/informação para um servidor *web* com métodos de pedidos HTTP.
<li> URLConnection é uma parte determinante do protocolo *Java* referente ao mecanismo de resposta.<br>
O protocolo responsável pelas respostas distingue os detalhes de processar um protocolo das outras actividades que um cliente web poderá efectuar.<br>
Se o *browser* encontra algum esquema desconhecido, pode eventualmente fazer o *download* do respectivo protocolo(de resposta) e continuar o processo.<br><br>

Devido à especificidade das características das conexões URL, muitos dos métodos e campos da classe URLConnection são *protected*.<br>
Os objectos desta classe, geralmente, não são instanciados directamente, são, geralmente, criados em ambiente de execução, conforme a necessidade.<br><br>

*> Para abrir conexões URL:*

Procedimento:

1. Construir objecto URL;
2. Invoca o seu método *openConnection()* para ir buscar um objecto do tipo URLConnection com o mesmo objectivo;
3. Configurar a URLConnection;
4. Fazer a leitura dos campos relativos aos cabeçalhos;
5. Obter *stream* de entrada, dados de leitura;
6. Obter *stream* de saída, dados de escrita;
7. Terminar ligação.<br><br>

Se os padrões(por defeito) forem aceitáveis, poderão saltar algumas etapas.<br><br>

*> Ler dados do Servidor:*

1. Construir um objecto URL;
2. Chamar o método *openConnection()* para obter a URLConnection;
3. Chamar o método *getInputStream()* da URLConnection;
4. Ler os dados do *stream* de entrada.
<br><br>

*> Leitura do cabeçalho:*
<br><br>
O cabeçalho tem muita informação útil, nomeadamente:<br>
1. Tipo de conteúdo;<br>
2. Comprimento;<br>
3. Conjunto de caracteres;<br>
4. Data de validade/expiração;<br>
5. Data de modificação.<br>
<br>

###Modelos UML:
<br><br>

Seguem abaixo os UML(4) relativos ao módulo cliente:
<br><br><br>

![](https://dl.dropboxusercontent.com/s/l6p5m4bhrd0lzmr/ClienteGetCommand.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 1 : Os comandos do cliente/utilizador, pedidos ao servidor.</b></font></li>

<br>
-
<br><br>

![](https://dl.dropboxusercontent.com/s/vgj7jubvkbenupq/clientepatch.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 2 : Os comandos do cliente/utilizador referentes à edição ou alteração de pedidos.</b></font></li>

<br>
-
<br><br>

![](https://dl.dropboxusercontent.com/s/rlu1hwuuulvfgfc/clienteservidor.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 3 : Os comandos do cliente/utilizador e os comandos do servidor e a ligação entre cliente e servidor.</b></font></li>

<br>
-
<br><br>

![](https://dl.dropboxusercontent.com/s/fz96izx3ofhr7lr/clientPOst.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 4 : Os comandos do cliente/utilizador referentes a adicionar dados.</b></font></li>
<br>
-
<br><br>

Os UML referentes à aplicação:<br><br>

![](https://dl.dropboxusercontent.com/s/qdzvloqbie8w6mf/createimage.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 5 : Relação entre as classes do módulo da guibase no package *imageui* para a criação da imagem da aplicação na UI.</b></font></li>
<br>
-
<br><br>

![](https://dl.dropboxusercontent.com/s/lsmw1i6mdiy60yp/imagepanel.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 6 : Relação entre as classes do módulo da guibase no package *imageui* para a criação do painel da imagem da aplicação na UI.</b></font></li>

<br>
-
<br><br>

![](https://dl.dropboxusercontent.com/s/oa8aptmf5z1akb0/Window.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 7 : Relação entre as classes do módulo da guibase, no package para a criação da *action window* da aplicação na UI.</b></font></li>

<br>
-
<br><br>

Os UML referentes aos módulos cliente e servidor:<br><br>

![](https://dl.dropboxusercontent.com/s/mx3varpgl0ddk2y/GUIstandAloneAndClient.gif?dl=0)
<font size="2"><b>
<br><br>
Figura 8 : Relação entre as classes do módulo *guiStandAlone*.</b></font></li>
<br>
-
<br><br>
###Sonar:

![](https://dl.dropboxusercontent.com/s/kchmjdlw6mztems/sonarfinal.jpg?dl=0)
<font size="2"><b>
<br><br>
Figura 9 : Resultado da análise do projecto pela ferramenta *Sonar*.</b></font></li>
<br>
-
<br>


###Método de trabalho

----------

A distribuição de tarefas no grupo tem vindo a seguir o mesmo método das etapas anteriores.


###Conclusão

----------

- Dúvidas:<br>

As dúvidas com que nos deparámos nesta fase do trabalho, foram sobretudo relativas às excepções (completar e enviar), o tratamanto a dar ao *logger* e a abordagem *multithread*;

- Aspectos a melhorar e/ou validar:<br>

Um dos aspectos validados nesta fase foi tornar todos os repositórios *threadsafe*, e relativamente à última etapa do trabalho, foram completados todos os comandos que não estavam a funcionar;<br>
Os aspectos a melhorar são todos aqueles que visem optimizar os métodos.

- Possíveis extensões ao modelo<br>

Completar com botões/comandos que ainda não funcionem ou que ainda não existam.