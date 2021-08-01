Criei o monorepo do projeto com três objetivos:

- Centralizar a aplicação frontend e backend no mesmo repositório;
- Reaproveitar os mesmos workflows do github e economizar tempo;
- Utilizar código comum entre as aplicações de front e back para podermos fazer atualizações rápidas

Esse repositório conta com diversos recursos. Temos workflows completamente automatizados que fazem linting do código, rastream dependências e criam atualizações quando há vulnerabilidades (dependabot), fazem análise estática de código para trazer uma ênfase a Cyber Segurança e também alertam quando eu abandono algum issue ou Pull Request.

Os workflows mencionados funcionam bem com Pull Requests e trazem qualidade e agilidade para produzir o código. Embora o Eslint indique falha a cada commit que fica sem ação, decidi manter ele do jeito que está porque apenas um `x` vermelho não é motivo suficiente para remove-lo, visto que o mesmo traz bastante conveniência.


