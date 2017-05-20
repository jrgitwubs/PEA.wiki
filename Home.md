**Em construção**

Tô criando essa wiki pra explicar sobre o código do projeto e a organização de arquivos do mesmo. Se, ainda assim, ficarem com dúvidas, me avisem, por favor.
***
# Estrutura de arquivos

Primeiramente, o trabalho está dividido em duas pastas: **application** e **sistema_loja**. 

A pasta **application** possui classes, imagens e arquivos .fxml que fazem parte da interface gráfica do nosso trabalho, enquanto que a pasta **sistema_loja** trata de conter as classes que serão responsáveis por fazer a loja de fato funcionar. São aquelas classes que o professor recomendou na modelagem: Produto, Venda, Carrinho e por aí vai...

Vale lembrar que, nessa segunda pasta, elas não irão tratar de pegar **nenhuma** informação do usuário (Através da classe **Scanner**, por exemplo) para assim fazerem qualquer operação sobre elas. Isso é responsabilidade da nossa **interface gráfica**. Através dos controladores, iremos pegar informações digitadas pelo usuário em campos de texto e colocar essas informações em alguma instância das classes do sistema_loja. Dito isso, vamos prosseguir para a nossa classe **Main**.

***

# A classe Main

Você pode localizá-la facilmente na pasta application. Você logo perceberá que ela herda de uma classe do JavaFX: **Application**. O JavaFX precisa de alguma classe para iniciar. Fazemos isso herdando da Application e implementando o método start, que é chamado quando uma aplicação JavaFX é iniciada. Ela recebe uma **Stage** como parâmetro, você pode pensar nela como sendo a janela do nosso programa. Nós podemos mudar o tamanho, título, fechar e mais um monte de coisas com ela. 

`List<ScrollPane> fxml;`

`Pane root;`
		
`// Vamos mandar a lista de produtos para a classe Controlador`

`// antes mesmo de carregar os arquivos .fxml.`

`Controlador.setListaProdutos(carregarProdutos());`

Observando as primeiras linhas, verá que temos uma lista de nome fxml e uma variável do tipo **Pane** root, nomeada root. Porém, o que quero começar a explicar agora é a seguinte linha de comando:

`// Vamos mandar a lista de produtos para a classe Controlador antes mesmo de carregar os arquivos .fxml.`
`Controlador.setListaProdutos(carregarProdutos());`

### Carregando os produtos da loja.



