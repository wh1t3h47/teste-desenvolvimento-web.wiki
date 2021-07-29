<div align="center"> <h1> Mudanças descontinuadas: </h1> </div>

Eu trouxe um middleware de watcher para o arquivo dessa planilha, pois bem, explicarei o porquê:
Estamos fazendo a transição de uma planilha do Excel para uma CRUD completamente automatizada, mas no que isso implica? Quais sistemas dependem dessa planilha? Conseguimos fazer a transição de todos os sistemas dependentes?

A ideia inicialmente era trazer uma CRUD com duas fontes de dados, uma aplicação de transição entre a spreadsheet e a base de dados, de forma que, se uma aplicação legato ainda utilizasse a sheet, essa aplicação poderia continuar sendo usada e as mudanças dela iriam refletir na base de dados, o oposto também seria verdade: Qualquer mudança na base de dados refletiria na sheet.

Embora o middleware já tenha sido criado, decidi não sincronizar a base de dados com a planilha (já que queremos substituir completamente), dessa forma iremos trazer Breaking Changes na API.