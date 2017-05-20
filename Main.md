
# A classe Main

Você pode localizá-la facilmente na pasta application. Você logo perceberá que ela herda de uma classe do JavaFX: **Application**. O JavaFX precisa de alguma classe para iniciar. Fazemos isso herdando da Application e implementando o método start, que é chamado quando uma aplicação JavaFX é iniciada. Ela recebe uma **Stage** como parâmetro, você pode pensar nela como sendo a janela do nosso programa. Nós podemos mudar o tamanho, título, fechar e mais um monte de coisas com ela. 

![](http://i.imgur.com/XV1xTko.jpg)

Observando as primeiras linhas, verá que temos uma lista de nome fxml e uma variável do tipo **Pane** root, nomeada root. Porém, o que quero começar a explicar agora é a seguinte linha de comando:

`Controlador.setListaProdutos(carregarProdutos());`

### Carregando os produtos iniciais da loja.

Primeiramente, vamos dar uma olhada no comentário da função...
> /**
> * Método que irá carregar as imagens dos
> * produtos e as informações no nome do mesmo (Preço, autor...)
> * 
> * @return List<Produto> - Uma lista com os produtos carregados.
>
> */
>
> public List<Produto> carregarProdutos()

Bom, a julgar pela descrição, parece ser simples sua funcionalidade. A função irá carregar os produtos que estão na pasta imagens, pegar as informações do seu nome e colocá-las nos objetos que criar. Porém, se dermos uma olhada no código dela, veremos que algumas coisas parecerão difíceis de entender. Para resolver isso, gostaria de lhe apresentar o algoritmo básico dessa função:

> Pegar o diretório da pasta de imagens do projeto.
> Pegar o diretório das pastas livros, dvds e cds.
> Criar uma lista de produtos.
> Entrar em cada uma das pastas e, para cada arquivo encontrado, carregar sua imagem e pegar informações (Nome, autor, preço...) contidas no nome.
> Fazer uma instância do objeto e adicioná-la à lista de produtos.
> Feito isso, retornar a lista.

Até aí tudo bem. Porém, para realizar muitas dessas ações, utilizaremos funções que não nos foram apresentadas em sala de aula.

A primeira é essa:

> diretorioLocal = getClass().getResource("imagens").getPath();	

Aí você me pergunta: 
> O que caralhos é tal de esse getClass().getResource()?

Ele é muito utilizado quando vamos carregar arquivos, qualquer que seja sua extensão. Ele irá pegar algum recurso (Arquivo, diretório...) do nosso projeto. Tendo ele em mãos, podemos fazer várias coisas, como pegar o caminho dele para ter acesso as outras pastas, como é o nosso caso. o getPath() irá retornar uma string com o diretório. A primeira parte do algoritmo já está concluida.

Nas linhas seguintes, fazemos a instância da nossa lista de produtos e de uma tal classe **File**. Estaremos usando essa classe para usar sua função listFiles(), que irá retornar um vetor de arquivos com os arquivos dentro de um diretório, que é justamente o que estamos precisando para fazer o código.

Muito bem, vamos ver o que tem nas próximas linhas...

![](http://i.imgur.com/4g8fxxn.jpg)

Isso condiz com um daqueles laços de repetição do nosso algoritmo. Nesse caso, para cada elemento do vetor retornado por pastaLivros.listFiles(), ele vai atribuir na nossa variável arquivo e entrar no laço.

Vamos entender a primeira linha: 
> informacoes = arquivo.getName().split("-");

Esse arquivo.getName() já podemos deduzir que retornará uma string com o nome do arquivo, mas ainda não sabemos o que seria esse split("-"). O que ela faz é simples: ela irá dividir o nome do arquivo em outras Strings de acordo com o que foi passado por parâmetro. Por exemplo, se eu tiver uma string de conteúdo um-dois-três, ela "cortará" o caractere "-" e retornará um vetor de três posições, sendo a primeira "um", a segunda "dois" e a terceira "três". Isso é útil para pegar as informações do nosso produto. Se você for na pasta imagens e for em alguma das pastas, perceberá que os arquivos estão nomeados com um padrão. Explicarei melhor esse padrão mais em baixo. Por agora, vamos continuar a execução do código...

![](http://i.imgur.com/v7abnEF.jpg)

A próxima linha é:
> capa = new Image(arquivo.toPath().toUri().toString());

Eu vou ser bem sincero aqui com você: eu não entendo quase porra nenhuma do que esse Uri deve ser. Só sabia que, na hora que estava escrevendo, o construtor da classe Image precisava de um parâmetro com uma String formata com esse tal de Uri. Eu só fui tentando achar nas funções algo que fizesse o que ela queria. Se quiser ler sobre esse Uri, pode ser uma boa ideia olhar no link https://pt.stackoverflow.com/questions/43224/qual-a-diferen%C3%A7a-entre-url-e-uri. Mas não acho que será muito importante saber disso.

Vamos continuar...
> produtos.add(new Livro(informacoes[0], informacoes[1], informacoes[2], Double.parseDouble(informacoes[3]), capa));

Pronto. Aqui fazemos uma instância da classe Livro, passando como parâmetro as informações que ela precisa (Nome, autor, categoria, preço e imagem), informações essas que pegamos no nome do próprio arquivo.

Os outros laços são praticamente a mesma coisa, só que para as pasta de DVDs e CDs. Só mudam alguns nomes de variáveis. Terminamos essa parte de carregar os produtos, vamos voltar para a função start.

### Enviando nossa lista de produtos para a classe Controlador

Voltando para aquela linha...
> Controlador.setListaProdutos(carregarProdutos());

Agora temos o Controlador.setListaProdutos(carregarProdutos()) (Lembre que carregarProdutos() retorna a lista de produtos).

Essa classe Controlador será pai de todas as classes controladoras dos arquivos .fxml (A tela da página inicial, a tela do funcionário, a tela do carrinho de compras...). Se formos olhar esse método estático setListaProdutos, vemos que ele apenas atribui a lista passada como parâmetro na sua própria lista, que, por sinal, também é static. Ter uma variável static quer dizer que seu conteúdo será compartilhado por qualquer instância da classe (Ou subclasses). Isso significa que podemos ter uma lista de produtos que poderá ser acessada por todas as telas, sem precisar de mais funções. Isso também pode ser feito, futuramente, para a lista do carrinho de vendas, facilitando nosso trabalho.

### Sobre o carregamento de produtos

Ai você para e me pergunta:
> E daí? Pra quê ter todo esse sistema de carregamento de produtos?

Tendo isso feito, nós podemos programar outras partes do sistema da loja (Cadastro, venda, carrinho) sem depender do sistema de cadastro de produtos. Se não a gente não tivesse esse sistema de carregamento, teríamos que esperar que outro integrante do grupo fizesse o sistema de cadastro e ainda ter que cadastrar toda hora que for rodar o projeto. Com esse sistema de carregar produtos, teremos mais agilidade nas próximas etapas do desenvolvimento do trabalho.

Agora, deixe-me explicar como funciona esses nomes estranhos que estão nos arquivos. Vamos com um exemplo. Suponha que você queira adicionar o clássico CD da Xuxa ao projeto.

![](https://upload.wikimedia.org/wikipedia/pt/b/bd/XSPB_2.jpg)

Dê uma olhada na classe CD. Ela precisa de um título, autor, ano, preço e a imagem.

Bom, já temos a imagem. O nome do CD é Só para Baixinhos 2, a autora é a Xuxa Meneghel, foi lançado em 2001 e o preço... digamos... R$ 9,99 reais.

Como fazemos pra colocar no nosso trabalho? Simples. Dê um clique direito, salve a imagem na pasta imagens/cds do trabalho e coloque o nome no padrão. Se você prestou atenção na explicação, perceberá que as informações estão separadas com o caractere "-" e na ordem do construtor da classe. No geral, a fórmula é: titulo-autor-ano-preço- (Sim, precisa desse último traço). Então, compilando todas as informações, o nome do arquivo ficará Só para Baixinhos 2-Xuxa Meneghel-2001-9.99-. Salve, dê f5 no Eclipse, compile e pronto, o exclusivo CD da Xuxa já está na nossa loja!

![](http://i.imgur.com/r8zcZ7X.jpg)

Bora continuar logo que eu quero terminar de escrever essa página hoje.

### Carregando os arquivos .fxml

Vamos ver o que temos pela frente...

![](http://i.imgur.com/uX5ue4Z.jpg)

Lembra do getClass.getResource()? Olha ele aí denovo. Dessa vez, estamos utilizando uma outra classe do JavaFX - **FXMLLoader** - para, como o próprio nome sugere, carregar os arquivos .fxml. Só que tem uma coisa: você percebeu que temos uma variável root e outra uma lista fxml. Por que o root não está nessa lista fxml?

Não tem muito segredo. Se você for no .fxml que está sendo carregado, verá que ele tem apenas uma barra superior e um grande espaço em branco, enquanto que, se você for nos outros .fxmls, irá perceber que eles tem um conteúdo em baixo e um espaço pequeno em cima.

A ideia é colocar o .fxml com a barra superior como elemento fixo da nossa cena, sendo os outros, consequentemente, passíveis de serem excluidos e adicionados, fazendo mudar o conteúdo da nossa aplicação a medida que o usuário interage com ele. Tudo isso será gerenciado pela classe GerenciadorCenas, que irá receber a janela, o root e os outros fxmls para tratar disso.

Acabou o Main por aqui. Se quiser continuar lendo, vá para a página da classe [**GerenciadorCenas**](https://github.com/Juniorr452/PEA/wiki/GerenciadorCenas).