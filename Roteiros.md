[ Vídeo 01 ]

Bem-vindos ao canal Pessoa Programadora! Meu nome é Rubens Lyra e vou estar com vocês nessa jornada de aprendizado e desenvolvimento de habilidades para a Web.

Vamos começar com o básico: HTML, CSS e JavaScript.

- HTML é a linguagem de marcação de hipertexto, que é usada para criar páginas da web.
- CSS é a linguagem de folha de estilo em cascata, que é usada para estilizar páginas da web.
- JavaScript é a linguagem de programação que é usada para tornar as páginas da web interativas.

Vamos começar com HTML.

HTML é uma linguagem de marcação, não uma linguagem de programação. Isso significa que não podemos criar programas com HTML. Em vez disso, usamos HTML para marcar o conteúdo de uma página da web. Por exemplo, podemos usar HTML para marcar um título, um parágrafo ou uma imagem. O navegador usa essas marcações para exibir o conteúdo da página da web. Vamos ver um exemplo.


Para dar início, vamos criar a pasta raiz onde vamos guardar todos os arquivos dos nossos projetos.

Começando com HTML, vamos criar uma pasta chamada "html" e dentro dela, vamos criar uma pasta chamada "introducao".
Agora, vamos criar um arquivo chamado "index.html" dentro da pasta "introducao".
Vamos abrir o arquivo com o bloco de notas padrão do nosso sistema operacional.


- se estiver usando o sistema operacional windows, crie uma pasta chamada Development no disco local C:/;
- se estiver em uma distribuição Linux ou Mac, vá até a pasta home, e na pasta do seu usuário (insira o seu nome de usuário de aqui), cria a pasta Development. Sugerir esse nome para a pasta raiz dos nossos projetos por ser algo mais fácil de lembrar do seu propósito, mas pode escolher qualquer outro nome.
Agora, crie um arquivo chamado index.html (esse nome index é uma convenção para o primeiro arquivo a ser lido pelo browser, ou navegador...).

Abra um bloco de notas ou seu editor de texto favorito.
Crie um arquivo chamado "index.html".
Clique com o botão direito e abra no navegador.

Vamos abrir esse arquivo em dois ambientes:
Primeiro: clique com o botão direito do mouse sobre o arquivo e abra-o usando o bloco de notas padrão do seu sistema.
Segundo: clique novamente com o botão direito e abra em um navegador (no meu caso, escolhi trabalhar com o 
Firefox, mas pode escolher qualquer outro)...

Temos aqui um texto criado para esse exemplo.

Observe a estrutura: temos o título do texto na aba do bloco de notas, temos outro título no início do documento e seguimos com os parágrafos distribuídos pelo corpo da página. 
Podemos apresentar o texto com essa formatação em qualquer navegador; também podemos usar a formatação específica redações de blogues, e-commerces, sites institucionais e até oficiais a nível governamental. Para isso, usaremos algumas tags para marcar as posições do texto e informar ao navegador que queremos a formatação comum e adequada à leitura por humanos e não esse emaranhado de palavras e em um único bloco.

Vamos começar delimitando o espaço disponível na página, usando uma tag chamada BODY. 
Para isso, vamos abrir a tag <body> e fechá-la com a tag </body>. 
No que estamos usando um parêntese angular, também conhecido como sinal "menor que", para abrir a tag, e um parêntese angular invertido, também conhecido como sinal "maior que", para fechar a tag.

Dentro dessas tags, vamos criar mais alguns pares de tags: 
- <h1>...</h1> para o título principal; 
Aqui, usamos a tag <h1> para o título principal, mas também podemos usar as tags <h2>, <h3>, <h4>, <h5> e <h6> para títulos de subtítulos, sub-subtítulos e assim por diante.

- <h2>...</h2> para o subtítulo; 
Aqui, usamos a tag <h2> para o subtítulo. A tag <3> pode ser usada para o subtítulo do subtítulo, ou como título de tópico dentro de um bloco de texto.

- <p>...</p> para os parágrafos.
Aqui, usamos a tag <p> para os parágrafos. A tag <p> pode ser usada para qualquer bloco de texto, como um parágrafo, uma citação, um poema, uma letra de música, um trecho de código, entre outros. 

Perceba que o texto espera um salto de linha no final do primeiro bloco e o segundo "2. Aprendizado Personalizado". Para isso, vamos usar uma tag para quebra de linha <br /> (break row) que, diferente das anteriores, ela não tem par e seu fechamento é dentro dela mesma.

Pronto. Configuramos as tags <h1>, <h2>, <p> e podemos usar algumas tags para dar ênfase em algumas palavras, usando as tags <b>...</b> para negrito (bold) e <i>...</i> para itálico.

Tudo está pronto. Temos o texto pronto para uma pessoa ler. Mas ainda não está adequado ao nevador. Vamos começar incluindo no início da página, a tag principal que indica ao navegador que estamos trabalhando com conteúdo em HTML: 
<!DOCTYTPE html> ou seja: tipo de documento html. Indo além do óbvio, sua função é dizer ao navegar qual a versão do HTML está sendo utilizada.
Vamos incluir mais um par de tags html para envelopar todo o conteúdo delimitador pelas tags body:

```html
<!DOCTYTPE html>
<html>
	<body>
	...
	</body>
</html>
```

Temos o conteúdo delimitado entre as tags body, temos as instruções iniciais para o navegador e tudo está correndo bem, pois o Firefox é inteligente suficiente para executar e compreender os códigos que estamos passando aqui no documento HTML. Mas, para nos assegurarmos de tudo vair correr bem em outros navegadores, vamos declarar alguns metadados exigidos para o bom funcionamento em todos os navegadores: 
- <meta charset="UTF-8" />;
Essa declaração informa ao navegador que estamos usando a codificação UTF-8, que é a codificação padrão para a Web. Sem ela, os caracteres acentuados não seriam apresentados corretamente.

Por fim, o título que deve aparecer na aba do navegador:
- <title>Introdução ao HTML</title>;
Essa declaração informa ao navegador que estamos trabalhando com conteúdo responsivo, ou seja, que o conteúdo deve se adaptar ao tamanho da tela do dispositivo em que está sendo apresentado.

[Vídeo 02]

A tag Viewport é usada para informar ao navegador que o conteúdo deve se adaptar ao tamanho da tela do dispositivo em que está sendo apresentado. 
- <meta name="viewport" content="width=device-width, initial-scale=1.0" />;
Essa declaração informa ao navegador que estamos trabalhando com conteúdo responsivo, ou seja, que o conteúdo deve se adaptar ao tamanho da tela do dispositivo em que está sendo apresentado.

Pronto. Temos o documento HTML pronto para ser apresentado em qualquer navegador. Mas ainda não temos estilo. Para isso, vamos criar um arquivo CSS e vinculá-lo ao nosso documento HTML.

Vamos criar um arquivo chamado "style.css" no mesmo local.
Para vincular o arquivo CSS ao documento HTML, vamos usar a tag <link> dentro da tag <head>:
- <link rel="stylesheet" href="style.css" />;

Cada tag, também conhecida como elemento HTML, tem um propósito, sintaxe específica e traz consigo um conjunto de atributos que podem ser usados para configurar o elemento.
Podemos alterar a cor do texto, o tamanho da fonte, a cor de fundo, a largura e a altura de um elemento, entre outras coisas.
Para isso, usamos o atributo style, que é usado para adicionar estilos CSS a um elemento HTML.
O atributo style pode conter qualquer propriedade CSS - o nome da propriedade, seguido por dois pontos e o valor da propriedade.
O valor da propriedade deve ser uma propriedade CSS válida, ou seja, um nome de propriedade, seguido por dois pontos e um valor, terminado com um ponto e vírgula.


Cada tag HTML tem um propósito específico. 
A tag <link> é usada para vincular um documento externo ao documento HTML atual.
O atributo rel define o tipo de documento que está sendo vinculado.
O atributo href define o caminho para o documento que está sendo vinculado.
O atributo type define o tipo de documento que está sendo vinculado.
O atributo media define o tipo de dispositivo para o qual o documento está sendo vinculado.
O atributo sizes define os tamanhos de layout para o documento que está sendo vinculado.
O atributo hreflang define o idioma do documento que está sendo vinculado.
O atributo crossorigin define como o navegador deve lidar com solicitações de recursos de origem cruzada.
O atributo integrity define o hash de integridade do documento que está sendo vinculado.
O atributo referrerpolicy define a política de referência do documento que está sendo vinculado.
O atributo as define o tipo de recurso que está sendo vinculado.
O atributo imagesrcset define o conjunto de imagens que está sendo vinculado.
O atributo imagesizes define os tamanhos de layout para o conjunto de imagens que está sendo vinculado.
O atributo imagecrossorigin define como o navegador deve lidar com solicitações de recursos de origem cruzada para o conjunto de imagens que está sendo vinculado.
O atributo imagesrc define o caminho para a imagem que está sendo vinculada.
O atributo imagesrcset define o conjunto de imagens que está sendo vinculado.


Como saber se o documento está pronto para ser apresentado em qualquer navegador? 
Vamos usar o validador de HTML do W3C, o consórcio que define os padrões para a Web.	
Acesse o site: https://validator.w3.org/#validate_by_input
Cole o código HTML e clique em "Check".

O validador aponta alguns erros, mas são erros de formatação, não de sintaxe.
Vamos corrigir esses erros e validar novamente.

Agora, o validador não aponta mais erros.
Nosso documento HTML está pronto para ser apresentado em qualquer navegador.


- Prática Diária: 
Dedique um tempo todos os dias para criar pequenos projetos web, aplicando o que você aprendeu.
- Dica de Uso: 
Lembre-se de que a prática constante é a chave para se tornar um desenvolvedor web habilidoso.
Exercícios Propostos: Confira os exercícios na aba do nosso canal para aprimorar suas habilidades.


Referências:

HTML, CSS e Javascript:
- https://www.w3schools.com/html/html_headings.asp
- https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/Heading_Elements
- https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element
- https://rockcontent.com/br/blog/o-que-sao-heading-tags/
- https://www.freecodecamp.org/portuguese/news/o-que-e-a-declaracao-de-doctype-em-html/#:~:text=A%20declara%C3%A7%C3%A3o%20de%20DOCTYPE%20%C3%A9,por%20navegadores%20da%20web%20diferentes.
- https://pt.wikipedia.org/wiki/Doctype
- https://developer.mozilla.org/pt-BR/docs/Glossary/UTF-8
- https://www.w3schools.com/tags/tag_meta.asp

Língua portuguesa:
- https://www.academia.org.br/nossa-lingua/busca-no-vocabulario
- https://www.dicio.com.br/parentese/
