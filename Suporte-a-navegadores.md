A aplicação funciona melhor e foi escrita no Firefox, por algum motivo o Chrome não renderiza as cores corretamente.

O suporte ao Internet Explorer, Safari ou Opera não é esperado, vários recursos utilizados contam com propriedades que funcionam apenas em navegadores recentes, algumas tecnologias como Grid, Transitions e Opacity são conhecidas por não suportarem o Internet Explorer, porém, como utilizamos Sass, há uma possibilidade da ferramenta estar gerando CSS compatível.

Falando em cross-browser, utilizei um pacote bem famoso, o normalize.css, esse regulariza os estilos entre diferentes navegadores. Também fiz o frontend pensando em ser responsivo.