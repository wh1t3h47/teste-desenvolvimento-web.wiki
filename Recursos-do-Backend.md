<div align="center"> <h1> Backend Features </h1> </div>

<table align="center">
  <tr>
    <th> <span align="center"> <h2 align="center"> :metal: Tecnologias de alta escalabilidade: :metal: </h2> </span> <span align="center"> </th>
  </tr>
  <tr>
    <td>
      <img align="center" alt="typescript" src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" /> <img align="center" alt="typescript" src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" /> <img align="center" alt="typescript" src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" /> <img align="center" alt="typescript" src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" /> <img align="center" alt="typescript" src="https://img.shields.io/badge/Yarn-2C8EBB?style=for-the-badge&logo=yarn&logoColor=white" /> </span>
    </td>
  </th>
</table>



O backend do teste-desenvolvimento-web foi baseado soltamente no modelo da RocketSeat e no do [mwanago](https://github.com/mwanago/express-typescript), ele conta com diversos recursos:

Primeiramente, JSDoc, embora o projeto ainda não esteja 100% documentado, de acordo com o padrão da Google uma parte considerável da aplicação já possui documentação. (no momento que conferi foi dia 01/08/2021).

Outro recurso que considerei depois de escrever meu artigo sobre confusão de tipos e injeção de NoSQL no Express/ TypeScript/ Mongoose, foi a utilização do pacote `class-validator` e `class-transformer`. Não tinha entendido a necessidade desses pacotes até encontrar tais problemas em uma auditoria e entender que TypeScript não provem garantias de runtime nos tipos.

Além de tudo isso, utilizei lean queries em todos os métodos e repositórios, elas são mais difíceis de implementar em comparação ao documento hidratado do Mongoose, porém, são muito mais eficientes. Quando vi uma comparação que mostrava que as lean queries eram 50% mais perfomáticas do que as funções do Mongoose hidratadas, decidi que seria o melhor para o projeto. Falando em Mongo, eu fiz o deploy da base de dados no Atlas, para facilitar a experiência de desenvolvimento (não tenho o servidor de Mongo instalado em minha máquina).

Também comecei a implementar um watcher para a planilha, a ideia desse é assistir por mudanças no arquivo, e, caso haja mudanças, atualizar a base de dados de acordo. Embora não tenha terminado, o plano era trazer duas fontes de dados, o Atlas no Mongo e a planilha, isso seria para uma etapa de transição caso ainda tivessemos uma aplicação legato que interagisse com a planilha. Inclusive, quando importo a planilha utilizando a rota importAll, nenhum dado vai ser sobrescrito ou deletado, isso significa que temos uma aproximação conservativa no sistema.

E, finalmente, escrevi testes para todos os métodos da CRUD, para todas as rotas; temos dois tipos de testes, testes que devem falhar e os que devem suceder, embora eu não tenha automatizado todos em uma suíte única, gostaria de notar que está nos meus planos futuros - o que imaginei foi a seguinte ocasião:

1. Instalo Jest e implemento os shell scripts no Jest;
2. Torno as strings de erros globais e adiciono um type para erros;
3. Importo essas strings no Jest e utilizo-as para o expect.

Nesse caso, posso alterar as strings de erros e os testes reagirão de acordo, que maravilha!


Edit: Estou trazendo paginação no backend, mas sem utilizar `cursor.skip`, o motivo é que cursor.skip se torna preso ao IO e consome muito mais CPU do que utilizando `.limit()`. A melhor forma de fazer isso é utilizando o ID, pois o ID já vem otimizado para indexar por padrão, de acordo com a documentação do MongoDB. Por isso decidi implementar essa estratégia de paginação, que se mostrou incrivelmente eficiente.