## Técnicas Utilizadas
xxxx

## Requisitos Funcionais
* **[RF 001] Modulo de Empresas**  
Este modulo possuirá um CRUD para a realização do cadastro da matriz e de suas filiais, tais como, funções para editar, cadastrar e excluir.

* **[RF 002] Modulo de Pessoas** .     
A função deste modulo é gerenciar as pessoas do sistema, por intermedio do CRUD será possível a realização do cadastro de clientes, funcionários, tipos de pessoas e cargos, além de, realizar alterações cadastrais e exclusões. Este modulo também contribuirá para o controle de acesso ao sistema com base no tipo de pessoa e no cargo cadastrado.

* **[RF 003] Modulo de Produtos**  
O modulo de Produtos conterá todas as informações necessárias para que as mercadorias sejam comercializadas no <i>e-commerce</i>, tais como, código barras, descrição do produto, preço de custo, preço de venda, quantidade em estoque, marca, setor, etc.. Além de possuir controle de estoque e acesso as funções que possibilitem a realização do cadastro de novas mercadorias, realizar alterações diversas e exclusões.

* **[RF 004] Modulo de Fornecedores**   
Este modulo conterá os registros dos fornecedores das mercadorias comercializadas, tais como, seus dados cadastrais e de contato.

* **[RF 005] Modulo de Pedidos**  
Neste modulo será realizado o processamento dos pedidos emitidos e a atualização do status do mesmo, alem de, ser o responsável por enviar solicitações ao modulo de pagamento para saber a situação do pagamento e dar continuidade ou não ao envio do pedido.

* **[RF 006] Modulo de Pagamentos**  
Este modulo terá um CRUD com as opções de pagamento e será o responsável por realizar a conexão com a API e enviar os dados do pedido através de uma conexão segura.

* **[RF 007] Modulo de Entregas**  
O modulo de entrega terá um CRUD para o gerenciamento da frota de veículos que são utilizados para a realização das entregas. 

* **[RF 008] Filtros de Busca**  
Este modulo possibilitará ao cliente utilizar filtros na busca de produtos, tais como, filtro de marca, categoria, maior preço, menor preço e mais vendidos

* **[RF 009] Gerenciador de Relatórios**  
Este gerenciador será responsável por gerar relatórios que auxiliem na administração da empresa e controle de vendas, tais como, relatório de vendas, relatório de estoque, relatório de produtos mais vendidos, relatório de produtos com estoque mínimo...

* **[RF 010] Gerenciador de Gráficos**  
Este gerenciador ficará encarregado de coletar informações do banco e realizar projeções em formato de gráficos.  

## Requisitos Não Funcionais

* **[RNF 001] O sistema deve ser _web_**  
Por ser um sistema totalmente _web_ o usuário dependerá da conexão de internet para utilizar o mesmo
* **[RNF 002] O sistema deve ser responsivo**  
O Sistema deverá se adaptar a diferentes dispositivos com resolução e tamanho de tela diferentes  
* **[RNF 003] O sistema deve rodar nas versões mais recentes dos principais navegadores**  
Para poder atingir um público maior o sistema deve rodar nos principais navegadores em suas versões mais recentes
* **[RNF 004] O sistema deve ser distribuído**  
* **[RNF 005] O sistema deve salvar os _logs_ de toda a área administrativa com data/hora e alteração feita**  
Para oferecer um nível de segurança mais elevado o sistema deve armazenar os _logs_ de todas as transações realizadas no sistema para facilitar a realização de possíveis auditorias   