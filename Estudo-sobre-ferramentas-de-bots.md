## Introdução

A fim de identificar as ferramentas mais adequadas ao contexto do MINC, foram analisadas as seguintes ferramentas:
* botpress
* RASA
* IBM Bluemix

Levando em conta os seguintes critérios:

* Vantagens e Limitações
* Licença
* Analytics (indicadores e dados coletados sobre as interações com o bot)

## Botpress

![botpress](https://raw.githubusercontent.com/botpress/botpress/HEAD/assets/shot_01.png)

### Vantagens
* Permite que o bot faça perguntas ao usuário
* Permite que sejam enviadas opções para que o usuário selecione
* Possui ferramenta de análise
* Possibilita integração externa

### Limitações
* Não há NLP (Natural Language Processing) nativo, entretanto é fácil a integração com módulos com NLP, como RASA, API.AI (Dialogflow), WIT.AI, entre outros. 
* Apesar de possibilitar integração externa, é necessária a criação de um conector. Há conectores tanto oficiais, quanto criados pela comunidade. Já existe um conector para páginas web criado pela comunidade, porém em versão alpha, ainda não contemplando o envio de imagens, vídeos, áudios e etc.

### Licença
O bot utiliza duas licenças: [AGPLv3](https://github.com/botpress/botpress/blob/master/licenses/LICENSE_AGPL3) e a [Botpress Proprietary License](https://github.com/botpress/botpress/blob/master/licenses/LICENSE_BOTPRESS).

A Botpress Proprietary License permite que os módulos sejam usados apenas para a construção de chatbots, não podendo ser utilizados para construção de outras plataformas comerciais, como uma própria plataforma de desenvolvimento de chatbots, sem permissão prévia da Botpress. 

O core e os módulos utilizados em um projeto devem utilizar a mesma licensa.

Para mais detalhes, acesse o [FAQ](https://botpress.io/faq).

### Analytics
O botpress oferece uma dashborad onde é possível visualizar as seguintes informações:
* Número total de usuários por plataforma
* Uso por gênero
* Quantidade de usuários ativos nas últimas duas semanas
* Média de interações que os usuários têm com o bot em um dia
* Retenção por dia
* Horas em que o bot esteve ocupado para os últimos sete dias

### Exemplos

#### Integração com páginas web

Para integração do bot com páginas web é necessária a instalação do módulo botpress-web através do seguinte comando:

```
npm install botpress-web@next
```

Inclua o código abaixo dentro da tag `<body>` da página a qual você quer integrar o chat:

```javascript
<script>
    window.botpressSettings = {
        hostname: "localhost:3000" // <<-- Mude para o hostname do seu bot
    };
</script>
<script>
    !function() { 
        function t() { 
	    var t = n.createElement("script");
	    t.type="text/javascript", t.async=!0,t.src="http://"+a.hostname+"/api/botpress-web/inject.js";
	    var e = n.getElementsByTagName("script")[0];
	    e.parentNode.insertBefore(t,e) 
        }

	var e = window, a = e.botpressSettings,n = document;
	e.attachEvent ? e.attachEvent("onload",t): e.addEventListener("load",t,!1)
    }();
</script>
```
Se a URL do host não for https, dentro do diretório do seu projeto, vá até o diretório **node_modules/botpress-web/bin** e no arquivo **node.bundle.js** troque a URL da definição do host para http.

Reinicie a aplicação do bot e a janela de chat deverá aparecer na página web.

#### Integração com wit.ai

Para adicionar NLP ao bot é necessária a integração com algum módulo que forneça essas funcionalidades. A seguir será mostrado um exemplo de integração com o WIT.AI.

Primeiramente é necessária a instalação do módulo através do seguinte módulo:

```
botpress install wit
```

Crie uma aplicação no WIT.AI e cadastre os contextos com suas respectivas questões, conforme este [este tutorial](https://wit.ai/docs/quickstart).

Copie o **Service Access Token** na aba **Settings** do WIT.AI e cole no campo **Access Token** da opção Wit.ai no Botpress, marcando a opção Understanding.

[[images/witi-set.png]]

Neste exemplo, no arquivo content.yml foram configuradas as respostas para cada contexto definido no WIT.AI:

```yaml
projetos: 
  - typing: true
    text: |
      Para a Pessoa Física e para o Empresário Individual – EI com enquadramento em Microempresário Individual – MEI o valor máximo é de R$ 700.000,00 (setecentos mil reais).
      Para os demais enquadramentos de Empresário Individual – EI o valor máximo é de R$ 5.000.000,00 (cinco milhões de reais).
      Para a Empresa Individual de Responsabilidade Limitada – EIRELI, Sociedades Limitadas – Ltda. e demais Pessoas Jurídicas o valor máximo é de R$ 10.000.000,00 (dez milhões de reais). Referência inciso II e suas alíneas, da IN 01/17.

ingressos:
  - typing: true
    text: |
      A comercialização dos ingressos ou outros produtos culturais resultantes do projeto não possui teto de valor unitário, observando que esses valores estarão sempre sujeitos à aprovação do MinC com vistas a assegurar a democratização.
      O preço médio do produto cultural a ser vendido a critério do proponente referente à cota de 50% da tiragem total de produtos é que deve ser no máximo de três vezes o valor mensal do Vale-Cultura, o que hoje representa R$ 150,00.
      Rege a matéria o art. 53 da IN 01/17, em especial a alínea “e“ do inciso I e os §s 4º e 5º.
```

E por fim, foi feita a configuração para que quando o WIT.AI retornar que a frase feita pelo usuário representa um contexto, o bot identifique e retorne as respostas definidas para o contexto retornado:

```javascript
module.exports = function(bp) {

  bp.hear({'wit.entities.intent[0].value': 'ingressos'}, (event, next) => {
    event.reply('#ingressos')
  })

  bp.hear({'wit.entities.intent[0].value': 'projetos'}, (event, next) => {
    event.reply('#projetos')
  })
}
```

Teste o bot:

[[images/bot.png]]

Há ainda módulos prontos para a integração com outras ferramentas, além do [Botpress NLU](https://github.com/botpress/botpress-nlu) que permite a integração com o RASA ou LUIS de forma que possam ser configurados pela própria interface do Botpress:

![botpress nlu demo](https://raw.githubusercontent.com/botpress/botpress-nlu/master/assets/banner_demo.gif)

## IBM Watson Conversation

O [watson conversation](https://watson-conversation.ng.bluemix.net)
é a solução da IBM para chatbots. Há um
[curso online](https://cognitiveclass.ai/courses/how-to-build-a-chatbot/)
que dá uma breve introdução sobre os chatbots e o IBM watson

O fluxo de trabalho no Watson é:

1. Criar as `intents`: que são intenções que o usuário possui. Cada intenção é
formada por um conjunto de perguntas / frases, no mínimo 5, e um título identificador da
intenção. Nesta etapa é bom prever muitas variações das perguntas e possíveis erros
gramaticais que o usuário pode cometer para melhorar a acuracia do treinamento.
1. Criar as `entities`: repsentam partes elementares de uma mensagem, por exemplo,
um local, uma data ou um tipo de relação pessoal. Cada entidade possui um texto que
representa ela, e vários sinônimos.
1. Criar o diálogo: O diálogo é um fluxo de conversa com os passos em que ocorre um
fluxo natural de conversa real. Ele é descrito como uma sequencia de estatos, e
cada estado possui: intent ou ação, uma série de respostas para mostrar pro usuário,
uma ação que deve ser tomada ao fim daquele estado. A ação do fim pode ser pular para
um estado específico, pedir input para o o usuário, entre outras. Cada estado pode
ter sub-estados.

**Intents**

[[images/intents-watson.png]]

**Entities**

[[images/entities-watson.png]]

**Dialog**

[[images/dialog-watson.png]]

### Vantagens

* Tem integração por padrão com o Slack e o Facebook Messenger
* É possível integrar com outras aplicações
* Inteface simples e agradável
* Suporte a analytics, com poucas métricas

### Limitações

* Reconhecimento semi-automatico de entidades. Você precisa pré-cadastrar as opções
* Código fechado e precificação por uso

### Licença

Copyright - código fechado da IBM.

O Pricing é baseado no número de conversas feitas por mês.

### Analytics

O IBM Watson extrai as seginte métricas:

- Gráfico de número de chats por hora
- Número total de chats
- Número de mensagens sem classificação (não identificou intenção ou entidade)
- Top 3 intenções e entidades
