Aula - HTML Avançado


Para acessar elementos inventados utilizar "data-num", e para acessar utilizar o elemento.dataSet ex"lista.dataSet.num"... Ele não pega como número, pega como String, precisa utilizar o parseInt();

Vídeo
Pode controlar o tamanho do vídeo utilizando width e height no html, alterando um o outro se adapta, caso tenha tamanhos não compatíveis fica uma faixa branca;
Alguns comandos de controle no html:
preload - metadate (quando a página estiver totalmente carregada ele traz somente os metadados, none (só carregas dado do vídeo após o play) e auto(carrega o vídeo todos após o carregamento da página)

Autoplay - inicia o vídeo assim que a página carregar, em alguns carregadores so funciona com o vídeo mutado.
muted - o som inicia sem som;
poster - seleciona a imagem para ser a thumb do vídeo;
loop - inicia automaticamente após o término;
controls - por padrão ficam escondidos, após declarado os comandos aparecem (play, som, tempo, etc)


video.currentTime
video.pause
video.playbackRate


iframe - coloca um vídeo na página, normalmente usado para video de plataformas como youtube, vimeo, etc.. No  youtube tem compartilhar ended <>;

_______________________________________
Audio 

usar a tag <audio src="" type"audio/ogg"
pode ser que o navegador do usuario nao reconheça o OGG então podemos passar o audio com outro source e type="audio/mpeg", ele não abre os dois, ele tenta um ou outro.

podemos incluir todos métodos e propriedades do áudio assim como o vídeo.



CSS

Pseudoelementos -  usamos ::

Exemplos: p::first-line (altera apenas a primeira linha)
first-line
first-letter
li::before (edita o que vem antes da lista);
li::after (edita o que vem deois da lista);
p::selection (muda o texto que estiver selecionado);


SELETORES
São maneiras de selecioanr algum elemento, class, id, e a tag. 

O * - seleciona todos os elementos da página;

div, header{} (os 2 tem a mesma definição);

div p{} (vai pegar todos os P dentro da Div);

#head > p {}(vai pegar só os que o Head é diretamente pai do P);

#head + p{} (vai pegar o elemento logo após o  id head);

header ~p{} (vai pegar todos os P que vem depis do Header);

Pegar o atributo como seletor -
[width]{}
[width"500"]{} ( vai pegar só o width que é igual 500);

title^="t"{} (pega todos os títulos que começam com a letra T)

title$="1"{} (pega todos os títulos que terminam com 1)

title*="tu"{} (pega todos que contenham este atributo);

document.querySelector("[titulo]") - pega os elementos e traz pro JS, pode ser classe, pode ser ID e pode ser todos os seletores.

document.querySelectorAll("[titulo]") - pega todos da categoria

# PSEUDOCLASSES
input:focus{} - Só leva um : o seletor levaa ::
aaaaa:first-child{da o elemento para o primeiro filho}
aaaa:nth-child(2) - o segundo item fica em foco;...(2n) -> pega os divisiveis por 2 no caso os pares
aaaa:nth-last-child(2) - o segundo item de trás pra frente fica em foco;


para pegar o par ou impar (even) (odd);


# Calc CSS
Tipo funções em CSS
width: calc(100% - 300px);

# Transformações
Coisas que podemos modifica na tela
transform: rotate (45deg)
scale: (2)

# Compatibilidade de navegadores
caniuse.com
whatcssprefixes

# Variáveis no CSS
 :root{
     -- var-color:aqua
}
.p2{
color: var(--var-color)
}


# Flex-box
Ao aplicar flex-direction: row (ele preenche uma coluna, ou todas as linhas)
flex-direction: column (preencher todas as colunas de uma linha), por padrão ele preenche o espaço necessário.
- Mudando uma classe filho é possível forçar o tamanho e a altura do flex-box.
## justify-content:## flex-start(default), flex-end, center, space-around, space-between.
## align-items:## flex-start, flex-end, center, baseline, stretch(default)
## flex-direction:## row (default), row-reverse, column, column-reverse.
## order:## -1,0, 1,2,3
## align-self:## flex-start, flex-end, center, baseline, stretch
## flex-wrap:## nowrap(default), wrap, wrap-reverse,
## flex-flow:## flex-direction flex-wrap;
## align-content:## flex-start, flex-end, center, baseline, stretch(default)
## flexboxfroggy.com - finalizado##

# GRID# 

grid-template-row:
grid-template-column:
grid-template: linhas / colunas;

Podemos usar a unidade de medidad ##FR (Fração)##

(espaço entre as colunas e linhas) grid-gap: 10px; 
grid-row-gap: (gap nas linhas)
grid-column-gap: (gap nas colunas)
grid-gap: (gap nos 2 do msm tamanho)


justify-items: (pega todos elementos da coluna e modifica a posição deles);
align-items: (alinha estes itens na vertical);
justify-content: (alinha o elemento no espaço da grid, na horizontal);
align-content:(alinha o elemento no espaço da grid, na vertical);

### grid-template-area: "a1 a1 a1"
                    "a2 a2 a2"
                     "a3 a3 a3"
.item1 {

     grid-area: a1;
}
.item2 {
     grid-area: a2;
}
.item3 {
     grid-area: a3;
}
####

# JS AVANÇADO
###"use strict"### obriga a qualquer variável ser declarada, evitando ex: x=7





