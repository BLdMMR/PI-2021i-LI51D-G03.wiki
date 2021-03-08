# Reltório Trabalho prático PI - 2021_i - Prof. Luís Falcão
## Parte 1

### Requisitos
 - Desenvolver uma aplicação de gestão de grupos de jogos podendo adicionar, remover e alterar grupos e respectivos jogos, bem como pesquisar jogos específicos e obter uma lista de jogos populares.
 - Para tal, foi disponibilizada uma API externa (API IGBD) 

### Desenho da aplicação
 - Foi então desenhada a aplicação de modo a haver a divisão de responsabilidades para cada módulo:
     - `covida-server.js` - ponto de entrada da aplicação
     - `covida-web-api.js` - Recepção e tratamento das rotas para pedidos HTTP
     - `covida-service.js` - implementação da lógica de cada funcionalidade
     - `covida-db.js` - acesso aos dados guardados em memória
     - `igdb-data.js` - acesso à API IGDB

### Desenvolvimento
 - Foi usado, nesta primeira fase, como repositório de dados, um _array_, o que implica que quando a aplicação for desligada, os dados serão perdidos.
 - Toda a aplicação foi implementada utilizando _callbacks_ como meio de assincronismo. 
 - O acesso aos dados da API foi feito utilizando o módulo `urllib`. Este acesso é feito apenas para os pedidos para obter detalhes sobre um jogo específico ou para obter os jogos mais populares.

## Parte 2
### Requisitos
 - Re-implementação da aplicação utilizando o idioma assíncrono baseado em _Promises_ e _async/await_. 
 - Remoção da utilização do módulo `urllib` e migração para utilização do módulo `node-fetch`, para realização de pedidos HTTP.
 - Reestruturação do módulo `covida_db` para que este passe a utilizar uma base de dados persistente, utilizando a tecnologia `ElasticSearch`.

### Desenho da aplicação e desenvolvimento
 - Os módulos que sofreram mais alterações foram os dedicados ao acesso a dados (`covida-db.js` e `igdb-data.js`).
    - O módulo `covida-db.js` passou a fazer o acesso a dados através de pedidos HTTP à base de dados disponibilizada pelo `ElasticSearch`. Para isso precisará de usar o módulo `node-fetch`.
    - O módulo `igdb-data.js` precisa então de substituir a utilização do módulo `urllib` pelo módulo `node-fetch`. 
    - Em ambos foi utilizada a abordagem `async/await` e o retorno de _Promises_.
 - O módulo `covida-web-api.js` foi alterado para deixar de utilizar _callbacks_ e passar a usar _Promises_. Para tal foi necessário passar o conteúdo dos métodos de _callback_ para as funções `.then()` e `.catch()` para lidar com as situações de sucesso e erro, respectivamente.

## Parte 3
### Requisitos
 - Criar uma interface gráfica na _web_ que disponibilize todas as funcionalidades da aplicação, utilizando as tecnologias `HTML`, `CSS`, `Bootstrap framework`, `fetch` e `Handlebars`.
 - Criar o a funcionalidade de registo e autenticação de utilizadores para restringir o acesso aos dados e segmentar os grupos por cada utilizador.

### Desenho da aplicação e desenvolvimento
 - Para a interface gráfica foram criadas páginas _web_ utilizando as tecnologias `HTML`, `CSS`, `Bootstrap framework` e `Handlebars`. Para cada página diferente apresentada foi criado um documento com a extensão `.hbs` para construção da página `HTML`.
 - Para que os pedidos HTTP de `DELETE` e `PUT` pudessem ser enviados através de forms, foi utilizado o _middleware_ `method_override` que realiza o pedido HTTP especificado na _querystring_ no campo `_method`.
 - Foi criado um novo módulo, `covida-web-site.js` que dispobibiliza os serviços da aplicação para a interface gráfica. Deste modo a aplicação continua a suportar pedidos HTTP que não venham de um _browser_ (e.g. _Postman_).
    - Adicionaram-se os métodos `loadHomePage()` e `searchGame()` para carregar uma página principal com os jogos mais populares e com a lista de grupos disponível para o utilizador atual e para carregar a página de pesquisa de jogos, respectivamente.
 - Foi criado também os módulos `user-web-page.js` e `user-db.js`.
    - O módulo `user-web-page.js` é responsável pela apresentação da página de _login_ e de _register_ para que um utilizador já registado possa entrar na aplicação e um utilizador não registado possa realizar o registo e utilizar a aplicação.
    - O módulo `user-db.js` trata de comunicar com a base de dados `ElasticSearch` para obter ou introduzir as credênciais de um utilizador.
 - Foi também reestruturada a organização dos ficheiros para uma mais organizada e intuitiva.

## Instruções de uso da aplicação
 - Correr `elasticsearch`
    - Abrir directoria de instalação do `elasticsearch`
    - Abrir pasta `bin` e correr o comando `./elasticsearch.bat`/`elasticsearch` (em macOS)
    - Correr os comandos:
        - `curl localhost:9200/users -X PUT` para criar o índice _users_ no `elasticsearch`
        - `curl localhost:9200/groups -X PUT` para criar o índice _groups_ no `elasticsearch`
 - Na directoria `./covida` correr o comando `node ./covida-server`
    - No caso de querer carregar dados de teste, deverá correr o programa com a opção `mock` (e.g. `node ./covida-server.js mock`)
       - Esta opção irá criar o perfil `admin@admin.adm` cuja _password_ é `admin`. Este perfil terá dois grupos de jogos criados.
 - Abrir o browser e aceder ao recurso `http://localhost:8080` irá redirecciona-lo para a página de _login_ onde serão postas as credênciais do perfil acima indicado. 