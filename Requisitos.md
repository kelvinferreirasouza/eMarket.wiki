## Requisitos Funcionais

- [x] **[RF 001] Módulo de Pessoas**    
A função deste modulo é gerenciar as pessoas do sistema, por intermedio do CRUD será possível a realização do cadastro de clientes, funcionários, fornecedores, tipos de pessoas e cargos, além de, realizar alterações cadastrais e exclusões. Este módulo também contribuirá para o controle de acesso ao sistema com base no tipo de pessoa e no cargo cadastrado.

- [x] **[RF 002] Módulo de Produtos**  
O módulo de Produtos conterá todas as informações necessárias para que as mercadorias sejam comercializadas no <i>e-commerce</i>, tais como, código barras, descrição do produto, preço de custo, preço de venda, quantidade em estoque, marca, setor, etc.. Além de possuir controle de estoque e acesso as funções que possibilitem a realização do cadastro de novas mercadorias, realizar alterações diversas e exclusões.

- [x] **[RF 003] Módulo de Entregas**  
O módulo de entrega terá um CRUD para o gerenciamento de veículos que são utilizados para a realização das entregas. 

- [x] **[RF 004] Filtros de Busca**  
Este módulo possibilitará ao cliente utilizar filtros na busca de produtos, tais como, nome, categoria e setor.

- [x] **[RF 005] Módulo de Pagamentos**  
Este módulo terá um CRUD com as opções de pagamento e será o responsável por realizar a conexão com a API e enviar os dados do pedido através de uma conexão segura.

- [ ] **[RF 006] Módulo de Pedidos**  
Neste módulo será realizado o processamento dos pedidos emitidos e a atualização do status do mesmo, alem de, ser o responsável por enviar solicitações ao modulo de pagamento para saber a situação do pagamento e dar continuidade ou não ao envio do pedido.

- [ ] **[RF 007] Módulo de Vendas**  
Neste módulo será realizado o processamento dos dados recebidos dos pedidos realizados e será responsável por alimentar os relatórios e gráficos.

- [ ] **[RF 008] Módulo de Permissões**  
Neste módulo será responsável por controlar o acesso dos usuários as funcionalidades do sistema.

- [ ] **[RF 009] Gerenciador de Relatórios e Gráficos**  
Este gerenciador será responsável por gerar relatórios que auxiliem na administração da empresa e controle de vendas, tais como, relatório de vendas, relatório de estoque, relatório de produtos mais vendidos, relatório de produtos com estoque mínimo, além de, realizar projeções em gráficos.  

## Requisitos Não Funcionais

- [x] **[RNF 001] O sistema deve ser _web_**  
Por ser um sistema totalmente _web_ o usuário dependerá da conexão de internet para utilizar o mesmo
- [x] **[RNF 003] O sistema deve rodar nas versões mais recentes dos principais navegadores**  
Para poder atingir um público maior o sistema deve rodar nos principais navegadores em suas versões mais recentes
- [ ] **[RNF 004] O sistema deve salvar os _logs_ de toda a área administrativa com data/hora e alteração feita**  
Para oferecer um nível de segurança mais elevado o sistema deve armazenar os _logs_ de todas as transações realizadas no sistema para facilitar a realização de possíveis auditorias.  