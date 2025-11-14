# RLS e CLS no Databricks
Essa demo utiliza dados públicos disponíveis no repositório dbdemos da Databricks para adicionar uma tabela `customers` a um catálogo e schema alvos, e criar funções de filtro de linhas e mascaramento de colunas para serem atribuídos a essa tabela.

É necessário permissão para criar um grupo de usuários ou selecionar um grupo já existente no Workspace para realizar os testes, pois a função `is_account_group_member()` será utilizada como parâmetro dos filtros de RLS e CLS. Caso não seja possível, pode-se utilizar a função `current_user()` como alternativa, para que os filtros sejam aplicados de acordo com usuários específicos ao invés de grupos.

O repositório também contem um painel chamado `customer_dash` com uma sala Genie habilitada. O catálogo e schema origens da única tabela usada no painel (tabela `customers` referida inicialmente) devem ser atualizados de acordo com o catálogo e schema onde a demo será feita. O propósito desse painel combinado com uma sala Genie é demonstrar como os filtros criados previamente são respeitados na stack AI/BI.
