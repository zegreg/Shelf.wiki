     Autores: Hugo Leal, José Oliveira, Filipa Estiveira




**Apresentação do Problema**

----------

<td align='justify'>

*> Descrição do domínio*


    Utilizadores

A interacção com o sistema de gestão de estantes é realizada por utilizadores. Cada utilizador é identificado por um nome, curto e único, intitulado de username. Cada utilizador é também caracterizado por uma palavra passe, que é utilizada na sua autenticação perante o sistema, um endereço de email, único no sistema, e um nome completo.


    Estantes

Uma estante é composta por um número limitado de elementos. Estes elementos podem ser livros, CDs, DVDs ou colecções de elementos, sendo que, uma colecção é apenas composta por elementos do mesmo tipo. Um livro é caracterizado por um nome e autor. Um CD é caracterizado por um nome, número de faixas e artista. Um DVD é caracterizado por um nome, duração e realizador.

    Aplicação de gestão

Nesta primeira etapa, a gestão do sistema é realizada através de comandos efectuados numa aplicação consola. Todos os comandos têm a seguinte estrutura genérica:

   {method} {path} {parameter list}

O método (method) indica o tipo de acção a realizar;
Os comandos de obtenção de informação estão associados ao método GET;
Os comandos de criação de informação utilizam o método POST;
O path representa o recurso sobre o qual é realizado o comando;
Cada parâmetro da parameter list é definido por um par nome=valor.
A lista de parâmetros (parameter list) é uma sequência de pares nome=valor, separados por &.


**> Apresentam-se em seguida os comandos necessários na primeira etapa.**

    Gestão de utilizadores

**POST /users** - cria um novo utilizador, dados os seguintes parâmetros:


- **username:** nome único do utilizador

- **password:** palavra-chave do utilizador 

- **email:** email único do utilizador 

- **fullname:** nome completo (opcional) 
*- Este comando retorna o sucesso ou insucesso da operação. Em caso de insucesso indica o motivo.*

**GET /users -** retorna a lista de utilizadores.

**GET /users/{username} -** retorna informação sobre o utilizador com nome de utilizador username.


    Gestão de estantes


**POST /shelfs -** cria uma nova estante, dados os seguintes parâmetros:

- **nbElements -** número de elementos que a estante pode conter.

	Este comando retorna o identificador da estante (sid).

**POST /shelfs/{sid}/elements/{type} -** cria um novo elemento do tipo type(Colecção, livro, CD ou DVD) na estante identificada por sid:

- **name -** nome do elemento.

	Os parâmetros anteriores representam as características de todos os elementos. Caracteristicas específicas de um elemento, devem ser passadas como parâmetros adicionais.Este comando retorna o identificador do elemento (eid).

**POST /shelfs/{sid}/elements/{eid}/{type} -** cria um novo element do tipo type (Colecção, livro, CD ou DVD) na colecção identificada por eid, que se encontra na estante identificada por sid:

- **name -** nome do elemento.

	Os parâmetros anteriores representam as características de todos os elementos. Caracteristicas específicas de um elemento, devem ser passadas como parâmetros adicionais.

	Este comando retorna o identificador da elemento (eid).

**GET /shelfs/{sid}/elements -** retorna todos os elementos presentes na estante sid, com clara distinção entre colecções de elementos e elementos.

**GET /shelfs/{sid}/elements/{eid} -** retorna o elemento eid que se encontra na estante sid.

**GET /shelfs/{sid}/details -** retorna os detalhes da estante identificada por sid.

**GET /shelfs/ -** retorna os detalhes de todas as estantes do estabelecimento.


    NOTAS:

Os comandos que requerem autenticação (todos os métodos POST) recebem os parâmetros loginName e loginPassword com os dados relativos às credenciais do utilizador.

Na primeira etapa, deve ser suportado o armazenamento de dados em memória. No entanto, a utilização de outro modo de armazenamento deve, no máximo, implicar a alteração de uma linha de código fonte, mas desejavelmente, nenhuma!

**Modelo de domínio, em UML**

----------


![](https://dl.dropboxusercontent.com/s/swu338twxu5dhm7/ElementRepositoryUML.jpg?dl=0)
<font size="1"><b>
Figura 1 : Representação gráfica UML dos repositórios </b></font></li>

----------

<br><br><br>

![](https://dl.dropboxusercontent.com/s/z7w58bp4j059kah/UserUML1.png?dl=0)
<font size="1"><b>
Figura 2 : Representação gráfica UML do modelo de domínio User </b></font></li>

----------

<br><br><br>

![](https://dl.dropboxusercontent.com/s/c9ru890ayuux97b/UmlCommands.jpg?dl=0)
<font size="1"><b>
Figura 3 : Representação gráfica UML dos comandos implementados </b></font></li>


**Descrição da solução:**

----------


 >Decisões tomadas:

Numa fase inicial tivemos que implementar os repositórios dos elementos, da estante e dos user, de modo a permitir criar os comandos. A shelf em si já é um repositório de elementos, contudo tivemos de criar um novo repositorio de elementos com a única  função de criar id. Porque sempre que procuramos um elemento, fazemo-lo na shelf,o que nos deixa apreensivos. A shelf original, tem varias funções uteis para este trabalho. Consegue adicionar elementos, verificar se já existem, fazer a requisição e o retorno dos elementos e avaliar a sua disponibilidade, bem como o espaço livre disponivel.
Decidimos não alterar esta classe, apesar de ter funções que não usamos, mas que poderão ser uteis no futuro.
Faltava então implementar a classe User, segundo o enunciado, um user é caracterizado por um nome, uma password, um email e fullname. Contudo pensamos que poderá haver outros tipos de user, por esse motivo criamos uma interface, de modo a permitir num futuro adicionar por ex: um administrador. Um user tem de ser univoco, dai a necessidade do equals e hash code nesta classe.
O contrato implementado na UserRepository foram os necesários para a criação dos comandos: getUserName(String), add(UserInterface), validatePassword(String, String) e o getSize().
É no InMemoryUserRepository que esse contrato  e onde é criado o Map<String, UserInterface>.

Depois dos repositórios, iniciamos a implementação dos comandos, pela utilização do CommandParser realizado em aulas.
Com base no que foi feito nas aulas teóricas, fomos fazendo uma criação e implementação dos comandos de forma análoga ao exercício da Travel Agency.
A criação da interface UserInterface irá permitir, posteriormente a inclusão de diferentes/diversos tipos de user, nomeadamente um admin.



 >Caracterização dos vários elementos da solução:

Quando começamos a implementar os comandos apercebemo-nos de dois tipos de comandos chave, o POST e os GET, e a sua implementação seria idêntica, deste modo criamos uma classe abstrata BaseCommand. Nos POST, teriamos que validar sempre o user com o nome e a password. Com isso desenvolvemos uma classe abstrata, de modo a não ser instanciada, com a validação dos user. 

A solução é dividida em três partes: 
<ul>
<li>1- CommandParser tem a função de interpretar as strings dos comandos e criar um caminho único caracterizados por nós(filhos fixos e placeholders). Em que um nó só poderá ter um único filho placeholder;
<li>2- Commands que chamam os repositórios(shelf, user e os elemets) e executa os respectivos objectos;
<li> 3 - Factory vai indexar um comando a um path e a um method.

</ul>

 >Identificação clara das diferenças entre a implementação realizada pelo grupo e a implementação original:
 
Como já foi referido anteriormente, a shelf é um repositório de elementos, com funções importantes de manipulação de dados. Não alteramos, porque tem um bom desempenho, acrescentámos código para os User e os Comandos.




 
 >Identificação de técnicas, metodologias e padrões de desenho utilizados:
 >
Ambos os comandos foram criados pela Factory, desenvolvida em aula. Os comandos têm em comum um método o execute(), encaixando-se num desenho padrão Command Pattern.

<i>O padrão comando permite encapsular um comando ou pedido num objecto. Assim, os clientes podem ser parametrizados com comandos variados e os comandos podem ser manipulados para atingir vários fins: é possível atrasar a sua execução, colocá-los em filas de espera e registar a sua execução. É ainda possível suportar a execução da inversão das acções das operações relativas a um comando (undo)</i>

Por outro lado utilizamos o Abstract Factory Pattern, com intuito de criar comandos  por meio de uma única interface e sem que a classe dos comandos seja especificada. Poderiamos ter utilizado uma Singleton Pattern,contudo este padrão garante a existência de apenas uma instância de uma classe, mantendo um ponto global de acesso ao seu objeto, ou seja vinculavamos o CommandParser a uma instância.


**Método de trabalho**

----------

A distribuição de tarefas a cada elemento do grupo pretendeu que todos os elementos participassem e estivessem a par de todas as vertentes, e numa fase posterior que cada um contribuísse com o seu melhor contributo. 

O formando *Hugo Leal* teve uma participação importante nas tarefas associadas à discussão do código e implementação do mesmo e relatório final. 

O formando *José Oliveira* teve uma participação importante nas tarefas associadas à discussão do código, implementação do mesmo e relatório final. 

A formanda *Filipa Estiveira* teve uma participação menos importante na discussão e implementação do código, com alguns testes e participando na documentação e na realização do relatório final. 



**Conclusões, incluindo:**

----------

Durante o desenvolvimento do projecto, deparamo-nos com algumas falhas cometidas e que posteriormente serão alvo de correcção. 

O método insert() no repositório geral, este método não faz distinção na adição de elementos e como tal, foi necessário implementar um método add() no InMemoryRepository. Contudo ao implementar esse método criámos uma Database de Map <String, UserInterface>, ou seja quando utilizamos o método insert(), funciona, isto é os user são adicionados na Repository, mas deixamos de ter os metodos de pesquisa implementados no InMemoryRepository. Mas o nosso objectivo é adicionar nos UserRepository, por isso utilizamos o método add(). Contudo ao utilizar o add(), não podemos fazer uma pesquisa nos Repository, pois este não os contém.

No comando PostShelfCollectionElement, alteramos a posição do placeholder, id pelo type, porque começo a entrar em conflito com o PostShelfElement. A explicação encontra-se nas funções do CommandParser, que não aceita dois  placeholders num nó. 
Este commando não adicina colecções a colecções e não verfica se a coleção está na estante indicada. Adiciona apenas um elemento a uma dada colecção.

No projecto faltou implementar algumas exceçoes, fazer mais testes, documentar correctamente os comandos e melhorar o desempenho da app, que irá ser motivo de melhoria numa fase posterior.