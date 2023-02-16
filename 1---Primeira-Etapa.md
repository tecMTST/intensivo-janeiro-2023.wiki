## Criar botão de adicionar nota

Dentro da tag body adicione o botão:
```html
<button>
  Adicionar Nota
</button>
```

Verifique que o botão está aparecendo na página mas por hora ele não faz nada.

Faça esse botão ter um identificador. Precisamos dele para fazer o HTML interagir com o javascript

```html
<button id="adicionar">
  Adicionar Nota
</button>
```

## Dar vida ao botão
No arquivo js, precisamos identificar o botão, colocá-lo em uma variável

```js

const botaoAddNota = document.getElementById('adicionar')

```

Agora podemos pensar em atribuir um **ouvido** nesse botão, para que ele identifique certas ações.

```js

botaoAddNota.addEventListener('click', () => console.log('fui clicado'))

```

Nesse momento, o nosso botão está constantemente atento para ouvir um *click*, e ele vai disparar uma mensagem no nosso console (fui clicado).

Podemos criar uma função e pedir para o click do botão executá-la. Por exemplo:


```js

function dizOi() {
  console.log('oi')
}

botaoAddNota.addEventListener('click', () => dizOi())

```


** Parabéns! Você terminou a primeira etapa do projeto! **

### Leitura complementar:

https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button

https://developer.mozilla.org/en-US/docs/Web/API/Document

https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById

https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions

https://developer.mozilla.org/en-US/docs/Web/API/console

https://developer.mozilla.org/en-US/docs/Web/API/console/log