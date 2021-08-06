<div align="center"> <h1> Frontend Features </h1> </div>

<table align="center">
  <tr>
    <th> <span align="center"> <h2 align="center"> :metal: Tecnologias de alto desempenho e SEO: :metal: </h2> </span> <span align="center"> </th>
  </tr>
  <tr>
    <td>
      <img alt="Webpack" src="https://img.shields.io/badge/webpack-%238DD6F9.svg?style=for-the-badge&logo=webpack&logoColor=black" /> <img alt="react js" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> <img alt="sass" src="https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white" /> <img alt="bootstrap" src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" /> <img alt="typescript" src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
    </td>
  </th>
</table>


O template do Frontend é feito para tomar proveito do Webpack 5, enquanto o próprio create-react-app não suporta a versão mais recente. Com webpack 5 vêm várias vantagens, essas, por consequência, garantem uma nota maior de SEO do que Webpack 4.

A aplicação foi desenvolvida com o que chamo de `3-steps-loading`, primeiramente carregamos inline no HTML os estilos básicos e críticos (o fallback de uma barra de pesquisa e o spinner), isso garante com que a nota FCP de SEO seja boa, logo após isso, quando a aplicação já está sendo renderizada pelo React, os cartões de Pokémon carregam com fallback das imagens (o import de todas as imagens é feito de forma assíncrona).

O carregamento dos cartões é feito dinamicamente: Conforme o usuário vai deslizando na página, a aplicação baixa as imagens dos cartões e os dados deles. Além disso, utilizamos caching com ajuda do Localforage e axios-cache-adapter, esse cache garante que as requisições seguintes sejam até 10 vezes mais rápidas.

Antes de mexer nesse projeto, que é um dos meus maiores feitos até hoje, não sabia utilizar grid direito. Então decidi aprender na marra, pois flex é muito mais limitado e só permite uma dimensão enquanto grid permite duas. Aliás, implementei o grid com base numa técnologia que no momento está sendo desenvolvida no Firefox: [Mansonry](https://masonry.desandro.com/), ou seja, descobri até as limitações do grid e dei um jeito de contornar essa limitação.

Embora esteja com uma ótima qualidade de código, o front ainda está imcompleto, algumas questões que ficaram para resolver são:
- Prover toasts em casos de erros;
- No scroll infinito, trazer um carregamento dinâmico bidimensional, ou seja, quando baixo mais ítens, removo os ítens do topo;
- Criar um mecanismo de pesquisa e filtro para os Pokémons;
- Implementar os outros métodos da CRUD, que já estão feitos no backend;
- Criar um mecanismo de autenticação 2FA, bem como um ReCaptcha;
- Dar um jeito de resolver o roteador sem remover as transições de animação e também sem injetar ComputedMatch na div #main-wrapper.


Todos os plugins foram escolhidos criteriosamente para prover uma boa experiência de SEO a baixo custo (sem sacrificar funcionalidade), por exemplo, estou usando o algorítmo Brotli no compressionPlugin, esse algorítmo foi desenvolvido pela Google e promete compressão muito melhor que o gzip, mas o Github Pages não o suporta ainda.