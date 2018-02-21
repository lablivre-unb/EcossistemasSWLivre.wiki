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


