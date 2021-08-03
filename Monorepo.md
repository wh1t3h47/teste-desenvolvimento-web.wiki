Criei o monorepo do projeto com três objetivos:

- Centralizar a aplicação frontend e backend no mesmo repositório;
- Reaproveitar os mesmos workflows do github e economizar tempo;
- Utilizar código comum entre as aplicações de front e back para podermos fazer atualizações rápidas

Esse repositório conta com diversos recursos. Temos workflows completamente automatizados que fazem linting do código, rastream dependências e criam atualizações quando há vulnerabilidades (dependabot), fazem análise estática de código para trazer uma ênfase a Cyber Segurança, também alertam quando eu abandono algum issue ou Pull Request e, como se não bastasse tudo isso, tem mais um workflow para minificar as imagens automaticamente para um SEO melhor.

Os workflows mencionados funcionam bem com Pull Requests e trazem qualidade e agilidade para produzir o código. ~Embora o Eslint indique falha a cada commit que fica sem ação, decidi manter ele do jeito que está porque apenas um `x` vermelho não é motivo suficiente para remove-lo, visto que o mesmo traz bastante conveniência.~
## Edit:
Consegui consertar o workflow do Eslint, depois de adicionar o segredo DEBUG = true no ambiente do repositório aprendi que toda vez que o robô rodava o yarn install, ele mexia no yarn.lock, mas não conseguia comittar o arquivo, assim gerando falha. Minha solução foi um workaround que reseta o arquivo yarn.lock antes de fazer o linting.


