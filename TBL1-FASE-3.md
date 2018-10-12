## Problematização

Imaginando o contexto onde vocês foram contratados para realizar a
inspeção em um projeto de banco de dados de uma farmácia, vocês irão ter em
mãos todos os artefatos gerados, sejam eles DER, lógico e metadados. O contexto
ao qual o banco foi inicialmente produzido segue a baixo.


O banco de dados deveria armazenar informações dos produtos vendidos,
referentes ao preço unitário do produto, quantidade em estoque, tipo de
embalagem, nome comercial e seu código de controle. Os produtos da farmácia são
categorizados em medicamento e perfumaria, sendo que um mesmo fabricante
pode fornecer diversos produtos para a farmácia. Os produtos identificados como
perfumaria contém informações de fragrância e tipo, sendo que os produtos
identificados como medicamento possuem tarja e fórmula. Os fabricantes
(fornecedores) possuem endereço de distribuição composto por rua, cep, número e
bairro, além de nome, telefone e CGC para identificação. Para controlar as vendas
da farmácia é necessário armazenar informações de impostos, preço total, data da
compra e número da nota fiscal para identificação. Para a compra de um
medicamento na farmácia é necessário apresentar uma receita, onde são
necessárias as informações de data de emissão da receita e o crm do médico. Para
a finalização do processo de venda são armazenados os dados do cliente da
mesma, sendo referentes a nome, cpf e id. Aplique a técnica de inspeção para
avaliação do projeto inicial apresentado abaixo, destacando e justificando os erros
encontrados nos diferentes níveis de projeto.


** O time deve analizar a problematica gerada na questão anterior, e produzir um relatório de correção. Com Base nas Inspeção feita no DER, lógico e dicionário de dados realizada pelo grupo, foi levantado os seguintes pontos: **

** Observação: **

Para a criticidade foi utilizado a pontuação de fibonacci e a unidade do prazo é em minutos.

A criticidade pode variar de 3 até 21. 


## Relatório de Correção

|Identificador |Descrição do Defeito|Criticidade|Proposta de reparo|Prazo sugerido para reparos|
|:-:|:--:|:-------:|:-----:|:-----:|
|#1-Lógico|Há uma cardinalidade sem necessidade na tabela de "VENDA"|8 pontos|Retirar a cardinalidade da tabela|a|
|#2-DER|Não há a seta de direcionamento na relação "possui"|8 pontos|"Colocar a seta para a esquerda no relacionamento "possui"|a|
|#3-DER|Os atributos "imposto" e "quantidade" devem ser atribuídos ao relacionamento "comercializa" e não à entidade "VENDA"|21 pontos|"Deve-se colocar os atributos "quantidade" e "imposto" no relacionamento "comercializa", adicionar na tabela "comercializa no Diagrama Lógico"|a|
|#4-DER|O relacionamento entre "MEDICAMENTO" e "RECEITA" não deve existir uma vez nem todo medicamento tem uma receita, mas sim é nescessário que vendas de medicamento tenham receita.|1 ponto **Finalizada**|"Criar um relacionamento ""possui"" de cardinalidade (1,N) entre as entidades ""VENDA"" e ""RECEITA"". Criar uma tabela para receita com a chave estrangeira de venda.|aaa|
|#5-DER|Está faltando um identificador para a entidade "RECEITA"|8 pontos|"Adicionar uma chave primária à entidade ""RECEITA"""|a|
|#6-DER|Entidade "MEDICAMENTO" não precisa de um identificador já que a a entidade especializada já tem um identificador|5 pontos|"Retirar o atributo ""id_medicamento"" da entidade ""MEDICAMENTO"""|a|
|#7-DER|Está faltando o símbolo de especialização total|8 pontos|Colocar um "T" na especialização|a|
|#8-DER|Nome do relacionamento entre produto e venda não está claro suficiente|8 pontos|"Trocar nome do relacionamento entre produto e venda de  comercializa para possui (com seta indicando que sai de venda e vai para produto)saindo de venda e indo para produto"|a|
|#9-Lógico|Entidade "MEDICAMENTO" não precisa de um identificador já que a entidade especializada já tem um identificador"|8 pontos|"Retirar id_medicamento da entidade ""MEDICAMENTO"" e tornar o atributo codigo_controle que atualmente é apenas chave estrangeira também em chave primária da entidade ""MEDICAMENTO"". Retirar o atributo do Dicionário."|a|
|#10-Lógico|Entidade "RECEITA" não se relaciona com a entidade "MEDICAMENTO" e sim com a entidade "VENDA"|a| Ligar a entidade "RECEITA" a entidade "VENDA"| a|
|#11-Lógico|Entidade que representa o relacionamento entre produto e venda não possui atributos corretos"|8 pontos|"Adicionar atriutos quantidade e imposto ao relaconamento entre as entidades "venda"" e ""produto"", além de todas chaves primárias das duas entidades como chaves estrangeiras"|a|
|#12-Lógico|atributos data_emissao e data_compra estão com seus tipos errados|8 pontos|"Mudar os tipos os atributos data_emissao e data_compra de VARCHAR(10) para DATE, mudar no Dicionário de dados."|a|
|#13-Dicionário|atributo cep da entidade Fabricante está com o tamanho do tipo de dado errado"|8 pontos|Trocar o tamanho de 30 para 8|a|
|#14-Lógico|O atributo fragancia da entidade "PERFUMARIA" tem tamanho do tipo de dado pequeno e imcompatível com o Dicionário"|8 pontos|"Alterar no Diagrama lógico o tipo do atributo de VARCHAR(10)para VARCHAR(30)"|a|
|#15-Dicionário|Está faltando o Dicionário de dados da tabela comercializa|8 pontos|"Criar o dicionário de dados da tabela comercializa, com as as chaves estrangeiras 'nmr_nota_fiscal', 'codigo_controle' e seus atributos 'quantidade' e 'imposto'"|a|
|#16-Dicionário|Está faltando o Dicionário de dados da tabela comercializa|8 pontos|"Criar o dicionário de dados da tabela comercializa, com as as chaves estrangeiras 'nmr_nota_fiscal', 'codigo_controle' e seus atributos 'quantidade' e 'imposto'"|a|
|#17-Dicionário|Está faltando o Dicionário de dados da tabela comercializa|8 pontos|"Criar o dicionário de dados da tabela comercializa, com as as chaves estrangeiras 'nmr_nota_fiscal', 'codigo_controle' e seus atributos 'quantidade' e 'imposto'"|a|
|#18-Dicionário|Está faltando o Dicionário de dados da tabela comercializa|8 pontos|"Criar o dicionário de dados da tabela comercializa, com as as chaves estrangeiras 'nmr_nota_fiscal', 'codigo_controle' e seus atributos 'quantidade' e 'imposto'"|a|
