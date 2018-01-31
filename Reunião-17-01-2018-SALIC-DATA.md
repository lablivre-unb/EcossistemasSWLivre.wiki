* Presentes: Carla, Maia, Ronaldo, Fabio, Joenio, Felipe, Luciano, Matheus M., Matheus F.
* Hora: 15h - 16h

Objetivo geral:
Realizar inferências sobre as propostas, proponentes, etc do SALIC

1. Reduzir divida técnica do salic-api (andamento)
   1. Documentação técnica da API e do banco de dados SALIC
   * acesso ao banco está pendente
   * previsão de prazo: codeclimate diz 200h, 4 sprints
1. Definir quais dados serão fornecidos/agregados (salic-data)
   * começar a implementar o salic-data e ter uma versão mínima
   * previsão de prazo: 5 sprints
1. Estudar e definir features e algoritmos para inferências sobre os dados (salic-ml)
   * previsão de prazo: 5 sprints (em paralelo ao salic-data)
1. Definir arquitetura da solução, como o ML será utilizado (exemplos de consumidores: salic, versalic, etc)
   * previsão de prazo: 2018.2

```
-----------     --------------
|    ML    | -- | banco novo |
-----------     --------------
     |
------------    --------------
| API+DATA | -- | banco novo |
------------    --------------
     |
-----------
|  BANCO  |
-----------
```

* salic-data traz dados do banco do SALIC e faz agregamento (criar um novo banco de dados para agregar os dados do SALIC)
  * versalic
  * salic-ml
* salic-api (salic-api já existe, vamos refatorar e evoluir)