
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

Esse arquivo.getName() já podemos deduzir que retornará uma string com o nome do arquivo







