* Presentes: Marcos Ronaldo, Victor Navarro, Edson Ma, Luciano Go, Joenio, Maia, Peter, Nitai, Decko, Moisés, Marcos
* Início: 10:30
* Fim: 11:30
* Local: MinC

## Pauta

1. Entender o histórico do projeto
1. Levantar quais necessidades existem, quais são as prioridades, "Quero entender como está ocorrendo o investimento da cultura no Brasil - Jorge/Minc"
1. Quais são os principais indicadores
1. Quem são os stakeholders, definir perfis de usuários
1. Levantar referências de ferramentas similares

## Ata

### 1. Entender o histórico do projeto

Matheus, aluno da UFG, desenvolveu o VerSALIC através de uma iniciativa particular,
Leo Germani desta iniciativa e conectou com outra iniciativa de um APP que consome
a API do SALIC tb, em um mês Matheus desenvolveu o projeto, foi em Janeiro 2017.

O versalic é apenas uma "roupinha" para a API do Salic, não é uma aplicação grande,
irá possivelmente continuar neste caminho, dessa forma iremos concentar o desenvolvimento
da inteligência na própria API.

Do ponto de vista do Minc, o Matheus validou a hipótese de que um desenvolvedor
externo conseguiria criar aplicações rapidamente consumindo a API do Salic.

Como a SEFIC recebeu o VerSalic? Só chegou "reclamação" da SEFIC, mas o versalic
ficou, até hoje não abraçam a ideia, não falam no VerSalic, mas o ministro gosta,
a secretária executiva tb, etc.

Os dados de 2009 pra trás não estão exibidos no versalic, é preciso incluir e atualizar
os dados disponíveis.

### 2. Levantar quais necessidades existem, quais são as prioridades

Criar um dump de todos os dados, snapshot semanal? mensal? (útil para quem quiser fazer suas próprias análises).

Implementar monitoramento via Piwik no versalic (como a navegação é via ajax será um pouco diferenciado).

QRCode, tela do evento (hoje a visão é gerencial, a gente (minc) olha pro registro como um projeto,
é tudo orientado a gerência, de quem administra a política, no banco há agentes culturais, outras
entidades que não estão modeladas dessa forma porque o TCU exige algumas informações e dados.

Gastos poderia ter uma aba, os textos poderiam ser melhorados (existem issues sobre API mapeadas nos repositórios do minc).

O texto das abas ao final dos projetos são HTML rico e foi convertido para raw HTML "na mão" (mudar isso, apresentar melhor).

São muitas abas, reduzir o número de abas.

Nital e equipe fez uma reflexão do que deve haver na API.

Vitrine? O ideal é que a tela do projeto seja uma tela do projeto na lei rouanet.

Dimensões: social, econômica e simbólica (o social tem sido desenvolvido com wordpress).

Perguntas que o VerSalic poderia responder: "Quais os eventos/projetos que ocorreram no mesmo lugar?"

Jorge é o grande parceiro em questões estratégicas e políticas.

Página do projeto da lei é o grande filão. O caminho estratégico é esse, qual valor prático? QRCode,
para os realizadores dos eventos, proponentes, ao realizar peça teatral no CCBB preguem na porta um
cartaz para o público possa interagir e acessar os dados, discutir, reclamar, etc... (página do evento,
mas pode ser obra tb, outros projetos como fica isso?). É necessário aprimorar o conceito de projeto,
quais tipos de projetos? Podemos começar com um piloto implementando isso para peça teatral por exemplo,
e aos poucos ir abraçando os outros tipos de projetos.

Issue! Fazer os dados do VerSalic serem indexados no Google.

Outra coisa, relção com a mineração de dados, conhecer os paineis no metabase. É um baú que está
se abrindo agora no minc. metabase.lab.cultura.gov.br (exemplo de padrão de interface para inspirar o versalic)
(ver incentivadores e incentivadores2)

Os dados do metabase são dados consolidados, no VerSalic são dados brutos, mas há alguma sobreposição
de funcionalidades, há alguma relação entre os dois sistemas.

### 3. Quais são os principais indicadores

Metabase (BI) = visão gerencial. Tem uma frente que está levantando indicadores neste trabalho com metabase.

### 4. Quem são os stakeholders, definir perfis de usuários

* Jornalistas hackers
* Público da lei rouanet
* A preocupação não é fazer discussão em nível de dados abertos.

### 5. Levantar referências de ferramentas similares

* Analytics?
* Piwik
