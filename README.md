# 🍕 Projeto Pizzas

**Última atualização:** 24 de dezembro de 2024

<div style="display: flex; justify-content: center; align-items: center;">
    <img src="./images/projeto-pizzas.gif" alt="Demonstração do projeto Pizzas" width="800" />
</div>

## 📌 Sobre o projeto

O projeto **Pizzas** é uma página de **cardápio e carrinho de compras de uma pizzaria**, feita com **HTML, CSS e JavaScript puro**. O usuário vê a lista de pizzas, abre os detalhes de cada uma, escolhe o **tamanho** e a **quantidade**, adiciona ao carrinho e acompanha o **subtotal, o desconto e o total** do pedido em tempo real.

Foi desenvolvido durante meus estudos, com o auxílio do **curso de JavaScript da [B7Web](https://b7web.com.br/)**. Na época, eu já estava mexendo com JavaScript também nos projetos da faculdade, então este foi um projeto mais simples, que andou em paralelo com os outros. Mesmo assim, ele ajudou a ampliar bastante a minha visão sobre programação: foi aqui que comecei a enxergar o JavaScript como a "inteligência" da página, controlando o que aparece na tela, guardando o estado do pedido e reagindo a cada clique do usuário.

A aplicação possui as seguintes funcionalidades:

- **Listagem de pizzas:** sete sabores, exibidos em cards com imagem, nome, descrição e preço.
- **Janela de detalhes (modal):** ao clicar em uma pizza, abre uma janela com a imagem ampliada, a descrição, a escolha do tamanho (**Pequena, Média ou Grande**, com o peso de cada um) e o seletor de quantidade.
- **Carrinho de compras:** painel lateral com as pizzas adicionadas, com botões para aumentar ou diminuir a quantidade. Se a quantidade chegar a zero, o item é removido. Adicionar a mesma pizza no mesmo tamanho soma a quantidade, em vez de duplicar o item.
- **Contador no cabeçalho:** o ícone do carrinho mostra quantos itens diferentes estão no pedido.
- **Resumo do pedido:** cálculo automático do **subtotal**, do **desconto de 10%** e do **total**.
- **Layout responsivo:** a grade de pizzas se adapta a diferentes tamanhos de tela, e a janela de detalhes ganha um botão **Voltar** nas telas menores.

### 🔄 Como funciona

1. **Dados:** o arquivo `pizzas.js` guarda um array de objetos (`pizzaJson`) com `id`, nome, imagem, preço, tamanhos e descrição de cada pizza.
2. **Template:** o `index.html` tem uma área `.models` com um card de pizza e um item de carrinho "de molde". O JavaScript clona esses moldes (`cloneNode`), preenche com os dados e insere na tela.
3. **Estado:** o `script.js` mantém o carrinho em um array (`cart`) e usa variáveis para controlar a pizza e a quantidade escolhidas no modal. Cada item do carrinho recebe um identificador no formato `id@tamanho` (ex.: `1@2`), usado para saber se aquela pizza naquele tamanho já está no pedido.
4. **Atualização da tela:** sempre que algo muda, a função `updateCart()` redesenha o carrinho e recalcula os valores.

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (ES6)
- [Google Fonts](https://fonts.google.com/) (Hepta Slab e Lato)

## 📚 O que aprendi

- **JavaScript:** primeiros passos para valer com a linguagem, usando variáveis, funções, condicionais, `switch`, laços de repetição e *template literals*.
- **Manipulação do DOM:** seleção de elementos com `querySelector` e `querySelectorAll`, criação de elementos a partir de moldes com `cloneNode`, e uso de `append`, `innerHTML`, `setAttribute`, `getAttribute` e `closest`.
- **Arrays e objetos:** uso de `map`, `forEach`, `find`, `findIndex`, `push` e `splice` para listar, buscar, adicionar e remover itens do carrinho.
- **Eventos:** reação a cliques para abrir e fechar o modal, trocar o tamanho, alterar quantidades, adicionar ao carrinho e abrir o painel do carrinho.
- **Gerenciamento de estado:** controle do que está no carrinho e do que está selecionado no modal, redesenhando a tela a cada mudança.
- **Separação de responsabilidades:** dados em um arquivo (`pizzas.js`), lógica em outro (`script.js`) e estrutura/estilo no HTML e CSS.
- **Cálculos e formatação:** subtotal, desconto percentual e total, com valores formatados em reais usando `toFixed`.
- **Animações com CSS e JS:** uso de `transition` junto com `setTimeout` para criar o efeito de aparecer e sumir do modal.
- **Flexbox e CSS Grid:** organização dos elementos do cabeçalho, do modal e do carrinho com Flexbox, e da lista de pizzas em colunas com Grid.
- **Responsividade:** uso de Media Queries para adaptar o layout a telas menores.
- **Tipografia:** importação e uso de fontes externas do Google Fonts.

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.