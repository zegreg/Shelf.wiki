 Autores: Hugo Leal, José Oliveira, Filipa Estiveira





<td align='justify'>


###Apresentação dos comandos necessários na segunda etapa.

----------
*> Descrição dos Comandos*
    
    Suporte a diversas formas de representação


**GET /accept** - Este comando faz a representação dos dados pedidos no GET em formato:


- *Hypertext MarkupLanguage* (HTML):  acrescentado o parâmetro adicional <u>*accept=text/html.*</u>

- Texto: acrescentado o parâmetro adicional <u>*accept=text/plain.*</u>  

- *Javascript Object Notation* (JSON): acrescentado o parâmetro adicional <u>*accept=application/json.*</u> 


**GET /output-file -** define a localização do ficheiro onde é colocado o resultado do comando. Caso o parâmetro não esteja presente, o resultado é apresentado no <u>*standard output*</u>.



    Editar e Remover 


**PATCH /USERS/ {username} -** Actualiza a palavra passe do utilizador identificado por  <u>*username*</u> introduzindo como parâmetro <u>*oldPassword=password actual&newPassword=nova password*</u>:

**PATCH /shelfs/{sid}/elements/{eid} -** Actualiza o elemento identificado por <u>*eid*</u> 
presente na estante identificada por <u>*sid*</u>. Num parâmetro adicional é passado o username e a password do administrador e as características específicas de um elemento:  <u>*loginName=username&loginPassword=password&name=nome do novo livro&author= autor do novo livro.*</u>

**DELETE /shelfs/{sid}/elements/{eid} -** Remove o elemento identificado por <u>*eid*</u> da estante identificada por <u>*sid*</u>.

**DELETE /shelfs/{sid} -** Remove a estante identificada por <u>*sid*</u> e todos os seus elementos.


<br><br><br>

*> Modelo de domínio, em UML*



![](https://dl.dropboxusercontent.com/s/lycaskikjz4pk80/AcceptManager.gif?dl=0)
<font size="2"><b>

Figura 1 : Representação gráfica UML do Accept Manager </b></font></li>


<br><br><br>
----------
<br><br><br>


![](https://dl.dropboxusercontent.com/s/8xg7p713x6zhyum/StrategyFormatter.gif?dl=0)
<font size="2"><b>
Figura 2 : Representação gráfica UML para o Parser em html, json e texto</b></font></li>

<br><br><br>
----------
<br><br><br>

![](https://dl.dropboxusercontent.com/s/8teesmsl9k85kca/NewCommands.jpg?dl=0)
<font size="2"><b>
Figura 3 : Representação gráfica UML dos comandos implementados </b></font></li>

<br><br><br>



###Descrição da solução:

----------


 >Decisões tomadas:

Começámos por implementar as operações de parser do parâmetro *accept* dos comandos GET de modo a permitir que os comandos utilizem as operações de modo independente. Decidimos implementar um padrão Strategy.

Este padrão Strategy define uma família de operações de parser, encapsula cada uma delas, tornando-as intercambiáveis.

É na interface StrategyFormatter que se encontra o contrato de *encode(Map<String, String>_map)* com todos as classes que a implementam. O *encode(Map<String, String>_map)* é um método com a função de retornar uma string num formato definido pelas classes: HtmlBuilder(), JsonBuilder() e PlainBuilder(). Na classe TextFormatterExecuter() configura-se o objecto HtmlBuider, JsonBuilder e PlainBuilder, mantendo sempre uma referência para o objecto StrategyFormatter. 

Os comandos GET podem receber como parametros opcionais: accept e o output-file. 

<ul><li>Para o accept implementámos o AcceptParserManager que declara o método de fabricação, o textFormatter(String format).

 O método textFormatter recebe a string format corresponde ao valor do *accept*, ou seja, se o parâmetro do comando for *accept*=text/html, a string format será o text/html.

 Caso não seja introduzido o parêmetro accept, na chamada do comando Get, este por definição irá converter em textPlain o resultado.

Este método vai retornar um objecto do tipo ParameterDecisionMarker, dando-lhe como argumentos, um Map de valores proveniente dos comandos e a string do tipo de formato.

A classe Accept é uma classe que implementam o ParameterDecisionMarker. A classe Accept tem a responsabilidade, por reflexão, de criar métodos que irão retornar objectos do tipo StrategyFormatter e mandar executar o método *encode(Map<String, String>_map)* da classe do tipo de formato pretendido.</ul></li>

<ul><li>Para o output-file implementámos o OutputPrinter que declara os métodos responsáveis por imprimir os resultados da execução dos comandos, estes resultados poderão ser apresentados na consola ou num ficheiro.*

A classe OutputPrinter recebe a string commandResult, que é o resultado da execução do comando, o modificador private deixará visível o atributo apenas para a classe em que se encontra.*

Esta classe tem três métodos implementados: printResult(String outputPath), printToConsole() e printToFile(String destination).
O método printResult(String outputPath) define a localização do ficheiro onde é colocado o resultado do comando. Caso o parâmetro (a string outputPath) não esteja presente, o resultado é apresentado no standard output.
O método printToConsole() vai imprimir o resultado da execução do comando para a consola.  
O método printToFile(String destination), este vai imprimir o resultado do comando executado para um ficheiro.</ul></li>

Como todos os Comandos GET têm de validar os parametros opcionais de *accept* e output-file, criamos à imagem dos comandos POST, uma classe abstracta que implementa BaseCommand, o BaseGetCommand. O método internalExecute() que é chamado pelo execute() da BaseCommand, chama o método abstracto actionExecute() que é concretizado nos comandos Get, retornando um Map de dados do comando. É também na BaseGetCommand que se declara o objecto AcceptParserManager.





Para implementar os comandos de Editar (PATCH) e Remover (DELETE), tivemos que fazer algumas implementações:

<ul>
<li> método remove(T t) no Repository<T extends DatabaseElements>;
<li> método setTitle(String newName) no Element;
<li> método setAuthro(String newAuthor) no Book;
<li> método setTracksNumber(int newTracksNumber) no CD;
<li> método setDuration(int newDuration) no DVD.

Por decisão do grupo, dada a importância destes comandos, 	o PATCH e o DELETE	extendem de BasePostCommand, com o intuito da execução destes comandos ter de ser validada por um user existente na base de dados.





 >Caracterização dos vários elementos da solução:


O HtmlBuider, JsonBuilder e o PlainBuilder recebem um conjunto de dados de pares valores, e através de iteração do mesmo, vão construindo uma Stringbuilder, utilizando para o efeito  as tags, caso existam, correspondentes à formatação à executar.

 
 >Identificação de técnicas, metodologias e padrões de desenho utilizados:
 
 
Como supracitado, o AcceptParserManager encaixa-se num Factory Pattern. Este é um padrão de projeto de software que permite as classes delegar para subclasses decidirem. O Factory Pattern permite delegar a instanciação para as subclasses.

O TextFormatterExecuter traduz um Strategy Pattern. O objetivo é representar uma operação a ser realizada sobre os elementos de uma estrutura de objetos. Este padrão permite definir novas operações sem alterar as classes dos elementos sobre os quais opera. Definir uma família de algoritmos e encapsular cada algoritmo como uma classe, permitindo assim que elas possam ser trocadas entre si. Este padrão permite que o algoritmo possa variar independentemente dos clientes que o utilizam.


<br><br><br>
###Método de trabalho

----------

A distribuição de tarefas para cada elemento do grupo seguiu o mesmo método da primeira parte deste trabalho.


<br><br><br>
###Conclusão

----------

Em relação à primeira parte:
<ul><li> O POST dos users foi resolvido, quando queremos adicionar um User primeiro adicionamos ao UserRepository e só depois é que adicionamos ao Repository;</ul></li>
<ul><li> O PostShelfCollectionElement adiciona colecções a colecções e  verfica se a coleção está na estante indicada.Este método, porém, deverá ser alvo de alterações futuras uma vez que é bastante extenso.</ul></li>

O desenho do codigo foi implementada tendo de modo a cumprir com os princípios SOLID. 
O SRP e o DIP foram tidos em conta com os padrões Strategy e Factory.
Os comandos continuam a violar o OCP, bem como o Accept, contudo pensámos que é uma violação necessária.

Tirámos a responsabilidade de imprimir aos comandos, transferimos para o OutputPrinter().


No HtmlBuilder e JsonBuilder a implementação demonstra cuidado com o SRP, criando muitos métodos com uma só responsabilidade, mas viola o OCP.(está desenhado unicamente para a nossa aplicação.)


A interface Callable é projetada para classes cujas instâncias são potencialmente executadas por outro thread. O que será de importante para a próxima etapa, a userinterface gráfica.
