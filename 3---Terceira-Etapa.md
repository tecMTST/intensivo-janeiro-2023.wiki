# Planejando Elementos

## Objetivos

Nesta aula, iremos aprender mais formas de interação entre o HTML e o JS. Ao fim deste documento, você tera visto sobre:

1. Planejamento da criação de um elemento
2. Criação de elementos HTML através do JS
3. `querySelector` como método de busca de elementos por classes

Ao final desta etapa nosso projeto estará pronto para adicionar seções com blocos de texto e botões de ação a cada clique de um botão.

## Refatorando as Tags `<p>`

A partir do código apresentado na última aula, vamos alterar as tags `<p>` um elemento mais próximo do nosso objetivo o `<textarea>`, de modo que a função `adicionarNota` ficará:
```js
function adicionarNota() {
  const novaNotaHTML = '<textarea></textarea>'
  const notasAtuais = notas.innerHTML
  const notasFinais = notasAtuais + novaNotaHTML
  notas.innerHTML = notasFinais
}
```

Agora ao clique do botão, uma área de texto é criada.


# Planejando a Criação do Elemento Bloco de Notas

Agora que a página é capaz de criar diversas áreas de anotação, é preciso planejar como serão construídos cada bloco de notas no HTML.

Observando o objetivo, podemos observar algumas caracteristicas que desejamos do elemento de notas:

<img src="https://www.codewithrandom.com/wp-content/uploads/2022/08/notye.jpg" width="300px">

O elemento poder ser divido em duas partes:
- Um cabeçalho, com uma cor distinta e dois botões.
- Uma área em branco para escrita de texto.

Como vimos antes, para dividir e organizar os elementos HTML podemos usar a tag `<div>` para encapsular outros elementos. Primeiro serão criadas as divisões:

```html
<div id="cabecalho"> </div>
<div id="nota"> </div>
```

Em seguida, vamos adicionar os botões usando a tag `<button>` no cabeçalho:

```html
<div id="cabecalho">
  <button id="editar">🖊️</button>
  <button id="apagar">🗑️</button>
</div>
<div id="nota"> </div>
```

Basta adicionar inserir uma área de texto para completar o elemento:

```html
<div id="cabecalho">
  <button id="editar">🖊️</button>
  <button id="apagar">🗑️</button>
</div>
<div id="area-nota">
  <textarea id="texto-nota"></textarea>
</div>
```

Por fim, para tratar este conjunto de duas `<div>` como um único elemento, podemos encapsulá-los em outra `<div>`:

```html
<div id="bloco-notas" style="border:solid 1px">
  <div id="cabecalho">
    <button id="editar">🖊️</button>
    <button id="apagar">🗑️</button>
  </div>
  <div id="area-nota">
    <textarea id="texto-nota"></textarea>
  </div>
</div>
```

Pronto! Conseguimos montar um protótipo no HTML do elemento que queremos criar, porém, nosso objetivo final é fazer este elemento surgir apenas apoós clicar em um botão, para isso, é preciso criar estes blocos através do JavaScript.

# Transportando o Bloco para JavaScript

Para facilitar o desenvolvimento, inicialmente será criado um elemento `div` no início na função `adicionarNota` utilizando o JS:

```js
 const nota = document.createElement('div')
```

A função `createElement` cria um elemento HTML, neste caso criamos um elemento `div`. que foi armazenado em uma variavel. Este elemento representará o `div` que encapsula o bloco de notas.
A partir do protótipo que criamos poderíamos passar o código dos blocos como o conteúdo de `nota.innerHTML` como uma string da seguinte maneira:

```js
nota.innerHTML = `
  <div id="cabecalho">
    <button id="editar">🖊️</button>
    <button id="apagar">🗑️</button>
  </div>
  <div id="area-nota">
    <textarea id="texto-nota"></textarea>
  </div>
`
```

Mas escrevendo o código desta forma teremos um problema. Toda vez que um bloco de notas for adicionado, ele receberá os mesmos `id` dos outros blocos que já existem, assim, não será possível controlar a página adequadamente.

Além do `id` existem outros métodos para definir e localizar elementos entre o HTML e JS, utilizando **classes**. Diferente do `id` ao usar o argumento `class` esperamos que existam diversos elementos que compartilhem as mesmas **classes**, dessa forma, vamos alterar os argumentos para `class`:

```js
nota.innerHTML = `
  <div class="cabecalho">
    <button class="editar">🖊️</button>
    <button class="apagar">🗑️</button>
  </div>
  <div class="area-nota">
    <textarea class="texto-nota"></textarea>
  </div>
`
```

Note que para considerar todo o código HTML como texto foram usadas crases ` `` `, isso por que se fossem usadas aspas `""`, um conflito ocorreria entre as aspas do começo e fim da string e as aspas de cada argumento dos elementos HTML.

Certo, o elemento foi criado e tem conteúdo mas ele está restrito ao JS, é preciso adicionar este elemento ao `body` do HTML. A função `appendChild` é usada para adicionar novos elementos dentro um já existente, iremos usá-la assim:

```js
document.body.appendChild(nota)
```

Nesta linha, a função `appendChild` adiciona o conteúdo da variável `nota` ao final conetúdo de `body`.

# querySelector

Agora que já conseguimos criar nossos elementos que contém as informações necessárias de uma nota, devemos acessar cada elemento criado para conseguirmos altera-lo via JS. Para isso, iremos utilizar a função `querySelector`. Esta função irá retornar o primeiro elemento que ela encontrar.

Por exemplo, caso quiséssemos acessar o botão de editar da nossa nota criada, iremos usar a função da seguinte maneira:

```js
const botaoEditar = nota.querySelector(".editar")
```

A partir deste comando, iremos criar uma constante `botaEditar` que irá armazenar o primeiro elemento que corresponda ao `"editar"`passado por parametro na função.



# Event Listener

Agora que já conseguimos acessar os elementos criados, podemos inserir `"escutas"` nos elementos de forma bem parecida com o que já fizemos com o botão de adicionar nota.

Estas `"escutas"` podem chamar funções quando um determinado evento acontecer, como por exemplo o click de um botão.

```js
botaoEditar.addEventListener('click', () => {
  console.log('o botao de editar foi clicado')
})
```

Neste exemplo, ao clicar no botão `botaEditar` ele irá exibir no console a mensagem que o botão foi clicado

# Para a próxima aula

Crie o `EventListener` que escreva no console a seguinte mensagem quando o botão de apagar for pressionado:

```js
  o botao de apagar foi clicado
```

#

Execute este código e brinque um pouco com o resultado. Após isto, retorne ao código e busque entendê-lo 100%. Este conceitos novos vão aparecer bastante no dia-a-dia trabalhando com programação.

**Parabéns! Seu projeto agora consegue receber e exibir uma lista simples de anotações!**. E tudo isto com poucas linhas de JavaScript e HTML 😄

## Leitura Complementar:

- https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/div
- https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/p
- https://developer.mozilla.org/en-US/docs/Web/CSS/border
- https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement
- https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/class
- https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild
- https://developer.mozilla.org/pt-BR/docs/Web/API/Console/log