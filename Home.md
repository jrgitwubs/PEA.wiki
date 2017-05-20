**Em construção**

Tô criando essa wiki pra explicar sobre o código do projeto e a organização de arquivos do mesmo. Se, ainda assim, ficarem com dúvidas, me avisem porra.
***
# Estrutura de arquivos

Primeiramente, o trabalho está dividido em duas pastas: **application** e **sistema_loja**. 

A pasta **application** possui classes, imagens e arquivos .fxml que fazem parte da interface gráfica do nosso trabalho, enquanto que a pasta **sistema_loja** trata de conter as classes que serão responsáveis por fazer a loja de fato funcionar. São aquelas classes que o professor recomendou na modelagem: Produto, Venda, Carrinho e por aí vai...

Vale lembrar que, nessa segunda pasta, elas não irão tratar de pegar **nenhuma** informação do usuário (Através da classe **Scanner**, por exemplo) para assim fazerem qualquer operação sobre elas. Isso é responsabilidade da nossa **interface gráfica**. Através dos controladores, iremos pegar informações digitadas pelo usuário em campos de texto e colocar essas informações em alguma instância das classes do sistema_loja. Dito isso, vamos prosseguir para a nossa classe [**Main**](https://github.com/Juniorr452/PEA/wiki/Main). Clique nela para acessar a explicação.

***