# TAP Rouanet Bot

## Visão

O objetivo deste projeto é produzir um chatbot capaz de atender parte das dúvidas relacionadas a Lei Rouanet e do sistema SALIC. O bot será inserido nestes sistemas e deve responder as perguntas de acordo com o seu contexto sem a ajuda externa de um humano. Caso o bot não consiga responder, o usuário deve ser encaminhado para uma outra forma de contato.

## Escopo

O bot é capaz de responder perguntas definidas nos arquivos de treinamento. Ele não será capaz de criar novas perguntas ou respostas. E também não conseguirá atender 100% dos chamados, pois existem perguntas que não serão mapeadas no treinamento.

Afim de melhorar a interação entre usuário e bot, algumas técnologias serão testadas com diferentes formas de "inteligencia".

Além disto, o bot terá uma personalidade prórpia para manter a consistência na escrita de suas respostas. No futuro irá se testar diferentes personalidades, via teste A/B, caso haja público o suficiente para o teste.

A forma de treinamento do bot, inicialmente, será feita via arquivos de texto `YAML`. Vindo a ser implementada uma forma diferente ao longo do ano, via interface gráfica e texto.

## Riscos

- O bot depende de dados vindos do Ministério da Cultura para ser alimentado e responder as perguntas. Caso estes dados sejam insuficientes, incompletos ou não fornecidos, o bot não terá a capacidade de responder de maneira satisfatória.
- Todas as tecnologias utilizados no projeto estão em evolução pela acadêmia e comunidade de software livre, caso a evolução delas cessem, ou se demonstre não própria para o uso em chatbots, o bot não poderá ser evoluido com elas. Isto requer uma troca de tecnologia. 

## Planejamento

### Meta 1: Adicionar bot na página da lei rouanet

Esta primeira meta do bot será feita utilizando o `hubot-natural` com o treinamento feito via texto YAML. Este bot será treinado com as dúvidas da ouvidoria da SEFIC. Esta será uma versão inicial que possui limitações devido a tecnologia que utiliza.

O bot contará com um módulo interno de coleta de métricas para o acompanhamento de sua eficiência.

### Meta 2: Re-implementar o bot usando tecnologias mais "inteligentes"

Nesta meta será feita um estudo de várias ferramentas de chatbot que estão no mercado. Para suprir as deficiências do `hubot-natural`. Após o estudo, será escolhida uma delas para ser implementada e testada. O teste será confrontado com os dados da primeira implementação, que já estará em uso.

Além das melhorias no bot, será dado início ao desenvolvimento da interface gráfica para treinamento do mesmo.

### Meta 3: Adicionar bot no sistema salic para auxiliar preenchimento dos formulários

Após a estabilização e uso da tecnolgia do bot no portal da Lei Rouanet, o bot será aplicado no SALIC com foco no preenchimento de proposta. Isto será feito com intuito de responder questões relacionadas ao preenchimento da proposta.

## Entregas

### Entrega 1 (3 meses)
- Versão inicial do bot com a tecnologia `hubot-natural`
- Evolução do `hubot-natural`
- Definição da nova tecnlogia utilizada para bots

### Entrega 2 (6 meses)

### Entrega 3 (9 meses)

### Entrega 4 (12 meses)
