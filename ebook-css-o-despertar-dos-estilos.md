# CSS: O Despertar dos Estilos

> Um guia simples e prático sobre os principais seletores CSS.

## Introdução

O CSS é responsável pela aparência de uma página na internet. Com ele, podemos definir cores, tamanhos, espaçamentos, posições e efeitos visuais.

Para aplicar estilos corretamente, utilizamos os **seletores CSS**. Eles indicam quais elementos da página receberão determinada formatação.

Neste e-book, você conhecerá os principais seletores CSS por meio de explicações simples e exemplos aplicados a situações reais.

---

## 1. Seletor de elemento: estilizando todas as tags

O seletor de elemento aplica um estilo a todas as tags daquele tipo.

### Exemplo real

Imagine que todos os parágrafos de um site devem ter a mesma cor e tamanho.

```html
<p>Conheça nossos produtos.</p>
<p>Aproveite nossas ofertas especiais.</p>
```

```css
p {
  color: #333;
  font-size: 18px;
}
```

Todos os elementos `<p>` receberão o mesmo estilo.

---

## 2. Seletor de classe: reutilizando estilos

O seletor de classe é utilizado quando queremos aplicar o mesmo estilo a vários elementos.

No CSS, uma classe é identificada por um ponto antes do nome.

### Exemplo real

Vamos criar botões com a mesma aparência.

```html
<button class="botao-destaque">Comprar</button>
<button class="botao-destaque">Saiba mais</button>
```

```css
.botao-destaque {
  background-color: blue;
  color: white;
  padding: 12px 20px;
  border: none;
  border-radius: 6px;
}
```

Os dois botões recebem o mesmo estilo porque possuem a classe `botao-destaque`.

---

## 3. Seletor de ID: identificando um elemento único

O seletor de ID é utilizado para estilizar um elemento específico da página.

Ele é representado pelo símbolo `#`.

### Exemplo real

```html
<h1 id="titulo-principal">Loja Galáctica</h1>
```

```css
#titulo-principal {
  color: purple;
  text-align: center;
  font-size: 40px;
}
```

Um ID deve ser usado apenas uma vez na mesma página.

---

## 4. Seletor universal: atingindo todos os elementos

O seletor universal é representado pelo símbolo `*`.

Ele aplica estilos a todos os elementos da página.

### Exemplo real

É comum utilizá-lo para remover margens e espaçamentos automáticos do navegador.

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

Esse código ajuda a deixar o layout mais previsível e organizado.

---

## 5. Seletores agrupados: evitando repetição

Podemos agrupar seletores utilizando vírgulas.

### Exemplo real

```html
<h1>Produtos</h1>
<h2>Ofertas do dia</h2>
<h3>Mais vendidos</h3>
```

```css
h1,
h2,
h3 {
  font-family: Arial, sans-serif;
  color: #222;
}
```

Assim, não precisamos repetir o mesmo código para cada título.

---

## 6. Seletor descendente: encontrando elementos internos

O seletor descendente estiliza elementos que estão dentro de outro elemento.

### Exemplo real

```html
<nav class="menu">
  <a href="#">Início</a>
  <a href="#">Produtos</a>
  <a href="#">Contato</a>
</nav>

<a href="#">Link fora do menu</a>
```

```css
.menu a {
  color: white;
  text-decoration: none;
}
```

Somente os links que estão dentro da classe `menu` receberão o estilo.

---

## 7. Filho direto: controlando o primeiro nível

O símbolo `>` seleciona apenas os elementos que são filhos diretos de outro elemento.

### Exemplo real

```html
<section class="conteudo">
  <p>Este parágrafo é filho direto.</p>

  <div>
    <p>Este parágrafo está dentro de outra divisão.</p>
  </div>
</section>
```

```css
.conteudo > p {
  color: green;
}
```

Apenas o primeiro parágrafo ficará verde.

---

## 8. Irmão adjacente: estilizando o próximo elemento

O símbolo `+` seleciona o primeiro elemento que aparece logo depois de outro.

### Exemplo real

```html
<h2>Descrição do produto</h2>
<p>Este produto possui alta qualidade.</p>
<p>Entrega disponível para todo o Brasil.</p>
```

```css
h2 + p {
  margin-top: 20px;
  font-weight: bold;
}
```

Somente o primeiro parágrafo depois do título será alterado.

---

## 9. Irmãos gerais: alcançando vários elementos

O símbolo `~` seleciona os elementos irmãos que aparecem depois do elemento indicado.

### Exemplo real

```html
<h2>Informações importantes</h2>
<p>Produto sujeito à disponibilidade.</p>
<p>Prazo de entrega de até cinco dias.</p>
<p>Consulte as condições de pagamento.</p>
```

```css
h2 ~ p {
  color: gray;
}
```

Todos os parágrafos posteriores ao título receberão a cor cinza.

---

## 10. Seletor de atributo: buscando características específicas

O seletor de atributo permite estilizar elementos que possuem determinado atributo.

### Exemplo real

```html
<input type="text" placeholder="Nome" required>
<input type="text" placeholder="Apelido">
<input type="email" placeholder="E-mail" required>
```

```css
input[required] {
  border: 2px solid red;
}
```

Somente os campos com o atributo `required` receberão a borda vermelha.

Também podemos selecionar um valor específico:

```css
input[type="email"] {
  background-color: #f2f2f2;
}
```

---

## 11. Pseudoclasse `:hover`: criando interação

A pseudoclasse `:hover` aplica um estilo quando o usuário posiciona o cursor sobre um elemento.

### Exemplo real

```html
<button class="botao-comprar">Comprar agora</button>
```

```css
.botao-comprar {
  background-color: green;
  color: white;
  padding: 12px 24px;
}

.botao-comprar:hover {
  background-color: darkgreen;
  cursor: pointer;
}
```

O botão muda de cor quando o cursor passa sobre ele.

---

## 12. Pseudoclasse `:focus`: destacando campos ativos

A pseudoclasse `:focus` é aplicada quando um elemento recebe foco.

Ela é muito utilizada em formulários.

### Exemplo real

```html
<input class="campo" type="text" placeholder="Digite seu nome">
```

```css
.campo {
  border: 1px solid gray;
  padding: 10px;
}

.campo:focus {
  border-color: blue;
  outline: none;
}
```

Quando o usuário clicar no campo, a borda ficará azul.

---

## 13. `:first-child`: selecionando o primeiro item

A pseudoclasse `:first-child` seleciona o primeiro elemento dentro de um grupo.

### Exemplo real

```html
<ul class="lista-produtos">
  <li>Notebook</li>
  <li>Teclado</li>
  <li>Mouse</li>
</ul>
```

```css
.lista-produtos li:first-child {
  color: red;
  font-weight: bold;
}
```

Somente o primeiro item será destacado.

---

## 14. `:last-child`: selecionando o último item

A pseudoclasse `:last-child` seleciona o último elemento de um grupo.

### Exemplo real

```css
.lista-produtos li:last-child {
  border-bottom: none;
}
```

Esse recurso é útil quando todos os itens possuem uma borda, menos o último.

---

## 15. `:nth-child()`: escolhendo posições específicas

A pseudoclasse `:nth-child()` seleciona elementos com base em sua posição.

### Exemplo real

```html
<table>
  <tr><td>Produto 1</td></tr>
  <tr><td>Produto 2</td></tr>
  <tr><td>Produto 3</td></tr>
  <tr><td>Produto 4</td></tr>
</table>
```

```css
tr:nth-child(even) {
  background-color: #f2f2f2;
}
```

A palavra `even` seleciona as linhas pares.

Para selecionar as linhas ímpares:

```css
tr:nth-child(odd) {
  background-color: #e8e8e8;
}
```

---

## 16. `:not()`: excluindo elementos

A pseudoclasse `:not()` seleciona todos os elementos, exceto aquele indicado.

### Exemplo real

```html
<button class="botao">Salvar</button>
<button class="botao">Editar</button>
<button class="botao cancelar">Cancelar</button>
```

```css
.botao:not(.cancelar) {
  background-color: blue;
  color: white;
}
```

Os botões “Salvar” e “Editar” ficarão azuis, mas o botão “Cancelar” não será alterado.

---

## 17. Pseudoelemento `::before`: adicionando conteúdo antes

O pseudoelemento `::before` adiciona conteúdo antes de um elemento.

### Exemplo real

```html
<p class="aviso">Pagamento aprovado.</p>
```

```css
.aviso::before {
  content: "✓ ";
  color: green;
}
```

Um símbolo de confirmação será exibido antes da mensagem.

---

## 18. Pseudoelemento `::after`: adicionando conteúdo depois

O pseudoelemento `::after` adiciona conteúdo depois de um elemento.

### Exemplo real

```html
<span class="preco">49,90</span>
```

```css
.preco::after {
  content: " à vista";
  color: gray;
  font-size: 14px;
}
```

Na página, será exibido:

```text
49,90 à vista
```

---

## 19. Combinando seletores: aumentando a precisão

Os seletores podem ser combinados para alcançar elementos específicos.

### Exemplo real

```html
<div class="produto destaque">
  <h2>Notebook</h2>
  <p class="preco-produto">R$ 3.500,00</p>
</div>
```

```css
.produto.destaque {
  border: 2px solid gold;
}

.produto.destaque .preco-produto {
  color: green;
  font-size: 24px;
  font-weight: bold;
}
```

O primeiro seletor procura um elemento com as classes `produto` e `destaque`.

O segundo estiliza o preço localizado dentro desse elemento.

---

## Resumo dos principais seletores

```css
p                  /* Elemento */
.classe            /* Classe */
#identificador     /* ID */
*                  /* Universal */
.menu a            /* Descendente */
.conteudo > p      /* Filho direto */
h2 + p             /* Irmão adjacente */
h2 ~ p             /* Irmãos gerais */
input[required]    /* Atributo */
button:hover       /* Pseudoclasse */
.aviso::before     /* Pseudoelemento */
```

---

## Conclusão

Os seletores são a base do CSS. Eles permitem definir quais elementos devem receber determinado estilo.

Dominar esses recursos ajuda a criar páginas mais organizadas, bonitas e fáceis de manter.

A melhor forma de aprender é praticar: crie pequenos projetos, teste diferentes combinações e observe como cada seletor modifica a página.

---

## Autor

**Herbert**
