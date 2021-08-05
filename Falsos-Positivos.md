No caso abaixo, o algorítmo SHA-1 não é utilizado para nenhum dado sensível, ele apenas serve para observar se há mudanças no arquivo de planilha. Além disso, escolhi-o por possuir menos chance de colisão que o algorítmo MD5;

<div align="center">
  <img alt="Problema com SHA1" align="center" src="https://iili.io/A4s0dX.png" />
</div>
<br />
<br />

Já ouvi falar em análise diferencial de tempo, embora com muitos exemplares de requisições possam ser feitas estatísticas, o problema é pequeno, pois a latência das requisições e o delta de tempo entre elas gera muita instabilidade para extrair informações sensíveis. Aliás, estou utilizando essas comparações para dados não sensíveis;

<div align="center">
  <img alt="Problema com comparação temporal de strings" align="center" src="https://iili.io/A4QZzJ.png">
</div>

Aha! sabia que viria esse... Não tem problema, a base de dados é pública :)

<div align="center">
  <img alt="MongoDB exposto no .env" src="https://iili.io/AL1lja.png" />
Bem, a nossa base de dados não armazena cadastros ou dados sensíveis, serve apenas para facilitar o deploy
</div>