  Autores: Hugo Leal, José Oliveira, Filipa Estiveira





<td align='justify'>


###Apresentação dos requisitos necessários na terceira etapa.

----------
*> User Interface*
<br><br>
    
    Realizar uma aplicação com interface gráfica, utilizando os componentes da API swing.

<br>
Esta aplicação apenas disponibiliza as suas funcionalidades após autenticação (login), nomeadamente:
 
- Criação de novos utilizadores;

- Apresentação da lista dos utilizadores registados.

<br>

Para além da gestão de utilizadores:<ul>
<li> **Login**;
<li> **SaveUser** (Post User);
<li> **SearchUser** (Get User);
<li> **UserDetails** (Get Users);
<li> **PatchUser** (Patch User);
</li></ul>

A aplicação  suporta a execução de comandos implementados nas etapas anteriores.<br> 
Os comandos escolhidos são:

- **SaveShelf** (Post Shelf);
- **ShelfDetails** (Get Shelves);
- **ShelfElementsAvailability** (Get Shelf);
- **Book** (Post Book);
- **BookCollection** (Post BookCollection);
- **CD** (Post CD);
- **CDCollection** (Post CDCollection);
- **DVD** (Post DVDCollection);
- **DVDCollection** (Post DVDCollection);


<br><br><br>

*> Modelo de domínio, em UML*

<br>

![](https://dl.dropboxusercontent.com/s/tk4tcmhl88luqtt/uiuser.jpg?dl=0)


<font size="2"><b>

<br>

Figura 1 : Representação gráfica UML da UI para o User. </b></font></li>


<br><br>
----------
<br><br><br>



![](https://dl.dropboxusercontent.com/s/jnszbrov7jpbz3d/uishelf.jpg?dl=0)

<font size="2"><b>
<br>
Figura 2 : Representação gráfica UML da UI para a Shelf.</b></font></li>  

<br><br>
----------
<br><br><br>


![](https://dl.dropboxusercontent.com/s/c9dxlh1bhux1wrh/ui.jpg?dl=0)
<font size="2"><b>

<br>
Figura 3 : Representação gráfica UML dos comandos implementados para a UI. </b></font></li>

<br><br>
----------
<br><br><br>


![](https://dl.dropboxusercontent.com/s/x6jnc4y82swy3rj/UILogin.jpg?dl=0)
<font size="2"><b>

<br>
Figura 4 : Representação gráfica UML dos comandos implementados para o Login. </b></font></li>

<br><br><br>

*> Interface gráfica implementada*

<br><br>

![](https://dl.dropboxusercontent.com/s/x6jnc4y82swy3rj/UILogin.jpg?dl=0)
<font size="2"><b>

<br>
Figura 5 : *Login* - foi criado o utilizador *admin* (password *admin*) que permite ter acesso à aplicação. Caso seja o *user admin* a aceder, retorna uma mensagem de autenticação do sistema e fica com a aplicação disponível para editar, caso contrário, recebe uma mensagem de não autenticação e retorna à janela *login* (só tendo acesso à procura). </b></font></li>

![](https://dl.dropboxusercontent.com/s/yg19wt7zklr1xrc/GetShelf.jpg?dl=0)
<font size="2"><b>

<br>
Figura 6 : *GetShelf* - o utilizador encontra-se na janela referente ao ShelfRepository, e ao carregar no menu *Search* escolhe o submenu *Search by ShelfId*, onde só tem de preencher o espaço referente a *ShelfId* (nesta figura a capacidade das shelfs é de 10 elementos, a shelf com o ID 0 já está completa, não tendo espaço livre).   </b></font></li>

![](https://dl.dropboxusercontent.com/s/wcwbphc5ku2w2zf/GetShelvespng.jpg?dl=0)
<font size="2"><b>

<br>
Figura 7 : *GetShelves* -  o utilizador encontra-se na janela referente ao ShelfRepository, e ao carregar no menu *Edit* escolhe o submenu *Shelfs Details* que irá retornar a informação (IDElement, Number Elements, Free Space) referente a todas as shelves (na figura acima temos a shelf 0 com 10 elementos, não tendo espaço livre).   </b></font></li>

![](https://dl.dropboxusercontent.com/s/dls085wp5pvh2op/PostShelf.jpg?dl=0)
<font size="2"><b>

<br>
Figura 8 : *PostShelf* -  o utilizador encontra-se na janela referente ao ShelfRepository, e ao carregar no menu *Edit* escolhe o submenu *New Shelf* que irá permitir adicionar uma nova shelf (na figura acima, depois de salvar a informação pretendida, a aplicação devolve uma mensagem informativa a confirmar a operação).  </b></font></li>

![](https://dl.dropboxusercontent.com/s/vocded8w7nnoihq/GetUser.jpg?dl=0)
<font size="2"><b>

<br>
Figura 9 : *GetUser* - o utilizador encontra-se na janela referente a *Procura por nome*, onde só está disponível o campo referente a *Nome* (este campo terá de ser preenchido de modo a que o resultado pretendido seja o indicado, não faz procura parcial) e ao carregar no menu *Search* devolve informação do sistema em conformidade com o repositório. </b></font></li>

![](https://dl.dropboxusercontent.com/s/h3vq4wu9nze04wn/GetUsers.jpg?dl=0)
<font size="2"><b>

<br>
Figura 10 : *GetUsers* - o utilizador encontra-se na janela referente a *UserRepository*, escolhendo o menu *Edit* e o submenu *User List* a aplicação irá devolver toda a informação referente a todos os utilizadores (Nome, Password, FullName, E-mail). </b></font></li>

![](https://dl.dropboxusercontent.com/s/9wnkwas5ntc90u5/PacthUser.jpg?dl=0)
<font size="2"><b>

<br>
Figura 11 : *PatchUser* - o utilizador encontra-se na janela referente a *UserRepository*, escolhendo o menu *Edit* e o submenu *Patch User*, o utilizador pode pretender alterar algum dos parâmetros de outro utilizador (ou do próprio). Preenchendo os campos e salvando as alterações o sistema irá retornar uma mensagem de validação das alterações. </b></font></li>

![](https://dl.dropboxusercontent.com/s/1f7dwafsipir1ev/PostUser.jpg?dl=0)
<font size="2"><b>

<br>
Figura 12 : *PostUser* - o utilizador encontra-se na janela referente a *UserRepository*, escolhendo o menu *Edit* e o submenu *New User*, o utilizador vai então preencher os campos disponíveis e salvar no final para que o repositório seja actualizado, retornando uma mensagem do sistema a validar a informação. </b></font></li>

![](https://dl.dropboxusercontent.com/s/p76xvs1dia7rjkd/Help.jpg?dl=0)
<font size="2"><b>

<br>
Figura 13 : *Help* - o utilizador está na janela referente à Shelf e escolhendo o menu *Help* a aplicação retorna uma janela com as instruções para a utilização dos comandos. </b></font></li>

![](https://dl.dropboxusercontent.com/s/d5h4t2sdgdrwpah/sonar%20com%20gui.jpg?dl=0)
<font size="2"><b>

<br>
Figura 14 : *Sonar* - análise do *Sonar* ao projecto.</b></font></li>

![](https://dl.dropboxusercontent.com/s/tmse4l0r7l2bd3v/sonar%20components.jpg?dl=0)
<font size="2"><b>

<br>
Figura 15 : *Sonar* - análise do *Sonar* ao *technical debt* de cada componente do projecto.</b></font></li>

<br><br>
###Descrição da solução:

----------


 >Decisões tomadas:

O **look-and-feel** do *Swing* é único em todas as plataformas,grande parte da complexidade das classes e métodos do *Swing* está no facto da API ter sido desenvolvida tendo em mente o máximo de portabilidade possível. Por padrão, o *Java* vem com um look-and-feel próprio, que se comporta exactamente da mesma forma em todas as plataformas suportadas.<br>
Os componentes mais comuns estão frequentemente prontos e presentes na API do *Swing*. 
Utilizamos vários componentes, tais como: botões, entradas de texto, tabelas, janelas , scroll.
 
 <br>

 >Caracterização dos vários elementos da solução:

Utilizamos a  classe *JOptionPane* para mostrar janelas de mensagens, confirmação e erros.<br> 
*JOptionPane.showMessageDialog(null, "Mensagem!")*;<br><br>


Usamos frequentemente classes internas para responder aos eventos da classe principal (*SRP*, encapsulamento). Temos que ter um objecto de *listener* para cada evento e temos que ter classes diferentes para cada tipo de evento gerado.<br><br>

Distinguimos dois tipos de eventos:
<ul><li> para abrir novas janelas (AWT Event Thread);
<li> para executar os comandos do domínio (SwingWorker Thread), pela chamada do método call() dos comandos de domínio.
</ul></li>
<br><br>

O *Maven* é outra ferramenta de *build* do grupo *apache*. Tem tarefas pré-definidas, chamadas *goals*, que são agrupadas por plugins. Por exemplo, o plugin *compiler* possui *goals* como *compile*, que compila o código fonte, e o *testCompile*, que compila os nossos *unit tests*.<br>
A unidade básica do *Maven* é um arquivo XML, onde se declaram todas as informações do projecto. A partir do *pom*, o *Maven* vai poder compilar, testar, empacotar, etc. e criar o *jar*. Esse arquivo é conhecido como o **POM: Project Object Model**. A menor versão possível dele é como a que segue:<br>



         <project> 
          <modelVersion>4.0.0</modelVersion> 
          <groupId>gd.wa</groupId>   
          <artifactId>minimal-pom</artifactId>
          <version>1.0-SNAPSHOT</version>
         </project>



Aqui indicamos que queremos usar a versão 4.0.0 do formato dos *POM*s do *Maven*, que o grupo que representa o nosso id é gd.wa e que o nosso artefacto chama-se minimal-pom, de versão 1.0-SNAPSHOT. 
No *Maven*, podemos declarar que, para o GUI,  existe uma dependência com o domínio. Fazemos isso através da *tag* de dependências:<br>

       <dependencies>
        <dependency>
         <groupId>gd.wa</groupId>
         <artifactId>domain-pom</artifactId>
         <version>1.0-SNAPSHOT</version>
        </dependency>
       </dependencies>

Para a criação dos *.jar* de cada aplicação foi utilizado o plugin *shade*, que permitiu anexar ao *.jar* de cada aplicação os ficheiros do módulo *domain*.

![](https://dl.dropboxusercontent.com/s/hzli05n2twfbmrj/maven%20plugin%20shade.jpg?dl=0)
<font size="2"><b>

<br>
Figura 16 : *Maven shade plugin*.</b></font></li>





<br><br>


 
 >Identificação de técnicas, metodologias e padrões de desenho utilizados:
 
Toda a API do *Swing* é feita usando os mais variados padrões de desenho, procurando deixar sua arquitetura bastante flexível, extensível e modularizada. Um dos padrões base usados pelo *Swing* é o *Composite* aplicado aos componentes e contentores. A ideia é que todo componente é também um contentor de outros componentes.
O nosso aplicativo baseou-se na herança  e na composição, de modo a simplificar o trabalho com a API.<br> 
*JPanel* é um componente adicionado ao *JFrame*, mas o *JPanel* também é um contentor onde adicionamos outros componentes, os *JButtons*.<br><br>
O *Swing* apresenta o conceito de *Listeners* que são interfaces que implementamos para sobrescrever métodos que serão desencadeados pelas acções sobre um botão.  No nosso caso, para fazer um método ser desencadeado ao clique do botão, usamos a maioritariamente a interface *ActionListener*.<br> Essa interface dá-nos um método *actionPerformed*:<br><br>
public void *actionPerformed(ActionEvent e)* {<br>
  // ... tratamento do evento aqui... <br>
}
<br><br>
Quando executamos um programa com *Swing/AWT*, uma nova *thread* é criada, além da principal, para tratar do desenho da interface e da interacção do utilizador.
Gerenciar essas *threads* todas e conseguir sincronizar tudo correctamente, executando tudo no seu devido lugar, foi uma tarefa difícil. Como criamos vários *listeners* para eventos, criamos varias linhas de execução, para além da principal, os *listener* são executados pela *thread* do *AWT* e não pela *thread* do *main*.<br>
Para facilitar a nossa primeira abordagem a este tema complexo, decidimos utilizar a *SwingWorker*.<br>
A classe *SwingWorker*  permite executar códigos numa *thread* nova concorrentemente a outras tarefas da *thread* do *AWT*. Essa classe traz toda a infra-estrutura necessária para fazer a comunicação entre essas *threads* de forma segura - *Thread safe*.<br><br>
Para fazê-la funcionar, fizemos @Override de dois métodos:<br><br>
- *doInBackground*() - contém o código pesado que deve ser executado na *thread* concorrente. Pode devolver algum objecto que será enviado para a *thread* do *AWT*;<br>
- *done*() - é executado na *thread* do *AWT* logo que o *doInBackground* termina. Aqui podemos recuperar o objecto devolvido na outra *thread* e actualizar os itens da interface.<br><br>



<br>
###Método de trabalho

----------

A distribuição de tarefas no grupo tem vindo a seguir o mesmo método das etapas anteriores.


###Conclusão

----------

- Dúvidas<br>

Relativamente às dúvidas que surgiram nesta etapa do trabalho, estas relacionam-se maioritariamente com a melhor maneira de fazer código que seja simultâneamente eficaz para o programador e suficientemente claro/intuitivo para o utilizador.<br>
Na construção da aplicação, não foi clara nem fácil, a separação em módulos independentes das diversas partes, visto que esta separação "partia" muitas das classes anteriormente implementadas. Contudo conseguimos obter um projecto *Maven* com 3 módulos príncipais: *Domínio*, *GUI* e *Command Line*.
Tivemos que criar novos comandos de domínio que fazem a interface entre o *Domínio* e a *GUI*.
Um outro problema encontrado, foi a execução na linha de comando da aplicação *GUI*, isto porque as imagens e ficheiros utilizados e colocados na resources, não era encontrados. Uma solução encontrada foi a utilização do *ClassLoader()* e o método *getResources()*.

- Aspectos a melhorar e/ou validar<br>

Nesta etapa do trabalho, podemos considerar que os aspectos a melhorar são todos aqueles que são relativos à assimilação da matéria teórica (tempo).<br>
. Necessidade de separar os repositórios do domínio: para a construção da aplicação de modo a que seja dada a responsabilidade de atribuir os ID aos repositórios. Nesta etapa essa responsabilidade está nas classes AbstractShelf() e AbstractElement(). Esta separação será a confirmação da separação física dos diversos módulos do projecto. Ao falarmos de módulos não estamos a pensar em código, mas sim organização. E quando se pensa em organização, temos que conhecer os conceitos de pacote, camada, módulo. É como tentar arrumar a casa sem conhecer o conceito de caixa, e saber que existem vários tipos de caixa e que umas encaixam nas outras. <br>
. Eliminar codigo repetido: a existência de código repetido no projecto indica a não utilização dos princípios relativos a herança e polimorfismo. <br>
. Aplicar log às excepções: nesta etapa não foram aplicados quaisquer loggers às excepções. A ideia por trás deste tratamento das excepções é devolver, na UI as  mensagens relativas aos erros detectados ou então meramente informativas (estatísticas de *runtime*) para que possam ser posteriormente recuperadas e analizadas.  <br>
. Eliminar o ciclo de dependência (repositório, dominio e parser): foram detectadas, pelo *Sonar*, 5 dependências (1 entre directorias e 4 entre ficheiros) que deverão ser eliminadas. <br>


- Possíveis extensões ao modelo<br>

Podem ser acrescentadas à aplicação mais comandos, conforme a necessidade do cliente, tendo por base o domínio da aplicação.
