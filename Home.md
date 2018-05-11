<p align="center">
<img src="https://user-images.githubusercontent.com/22719369/29275550-e614a5be-80e1-11e7-8696-9ab7259a2255.jpg">

<p align="center">
<img src="http://oi65.tinypic.com/2q99ua8.jpg" width="260" height="180;"></p>

## **<p align="center"> **eMarket - E-Commerce para Supermercados**</p>**  

* <b>Disciplina:</b> TCC I
* <b>Discente:</b> Kelvin Ferreira Souza
* <b>Orientador:</b> Prof. Dr. Paulo Roberto Gomes Luzzardi
* <b>Professor:</b> Me. Angelo Gonçalves Luz 

***

## 1. Introdução  

<p align="justify">Atualmente as compras <i>online</i> estão crescendo exponencialmente após a popularização da internet e está cada vez mais presente na vida dos brasileiros. Para acompanhar este crescimento, a indústria de varejo, necessita de sistemas <i>online</i> cada vez mais completos e organizados que ofereçam uma experiência com maior conforto e simplicidade aos seus clientes.     

A cada dia que passa, mais pessoas procuram por soluções tecnológicas que possam agilizar as tarefas do seu dia-a-dia, tanto o público jovem quanto o público com idade mais avançada, principalmente aqueles que possuem problemas de locomoção e que dependem da ajuda de familiares para navegar na <i>internet</i> e realizar compras. 

Levando estes fatos em consideração, o objetivo deste projeto é tornar a experiência de usuário (UX) o mais simples possível, para que, qualquer usuário leigo consiga utilizar o sistema e realizar suas compras sem qualquer problema. Bem como, atender a necessidade de estabelecimentos que precisam de um <i>e-commerce</i> para divulgar seu negócio e alavancar suas vendas, possibilitando aos clientes realizar seus pedidos no <i>site</i> e receber as compras em sua residência sem a necessidade de deslocamento.</p>  

***

## 2. Motivação / Justificativa  

<p align="justify">Ciente que os canais de televendas e suporte ao cliente muitas vezes não conseguem suprir a demanda e não oferecem um número satisfatório de informações, além de terem a tendência de sofrer problemas operacionais e comprometimento da equipe o que afeta diretamente a resposta ao cliente, pensou-se em desenvolver uma plataforma digital que visa facilitar o acesso a estas informações de forma organizada e centralizada, criando um ambiente mais agradável para que os clientes possam realizar suas compras sem sair de casa.</p>  

***

## 3. Objetivos  
### 3.1 Objetivo Geral

<p align="justify">Este projeto tem como objetivo geral atender a necessidade de estabelecimentos que precisam de um <i>e-commerce</i> para divulgar seu negócio e alavancar suas vendas, possibilitando aos clientes realizar seus pedidos no <i>site</i> e receber as compras em sua residência sem a necessidade de deslocamento.</p>

### 3.2 Objetivos Específicos
Para chegar ao resultado esperado, os seguintes objetivos específicos serão necessários:

* Analisar sistemas com o mesmo objetivo
* Realizar o levantamento de Requisitos
* Desenvolver o Diagrama ER
* Aprofundar os conhecimentos na linguagem de programação PHP
* Estudar o _Framework_ Laravel
* Estudar o _Framework_ Bootstrap
* Estudar as APIs de Pagamento
* Estudar a API do Facebook
* Estudar a API do Correios
* Desenvolver Rotas e Migrations no Laravel
* Desenvolver o _hotsite_
* Desenvolver a área administrativa
* Desenvolver a área do cliente
* Desenvolver CRUD de Setores
* Desenvolver CRUD de Categorias 
* Desenvolver CRUD de Produtos
* Desenvolver CRUD de Cargos
* Desenvolver CRUD de Formas de Pagamento
* Desenvolver integração com API de Pagamento
* Desenvolver CRUD de Pedidos
* Desenvolver o compartilhamento de pedidos com familiares
* Desenvolver integração com API do Correios
* Desenvolver integração com API do Facebook
* Desenvolver CRUD de Frota de Veículos
* Desenvolver sistema de controle de permissões
* Desenvolver sistema de geração de relatórios e gráficos
* Escrever o Artigo

***

## 4. Levantamento de Requisitos

### 4.1 Requisitos Funcionais

A seguir serão apresentados os requisitos funcionais:

* **[RF 001] Módulo de Empresas**   
Este módulo possuirá um CRUD para a realização do cadastro da matriz e de suas filiais, tais como, funções para editar, cadastrar e excluir.

* **[RF 002] Módulo de Pessoas**    
A função deste modulo é gerenciar as pessoas do sistema, por intermedio do CRUD será possível a realização do cadastro de clientes, funcionários, tipos de pessoas e cargos, além de, realizar alterações cadastrais e exclusões. Este módulo também contribuirá para o controle de acesso ao sistema com base no tipo de pessoa e no cargo cadastrado.

* **[RF 003] Módulo de Produtos**  
O módulo de Produtos conterá todas as informações necessárias para que as mercadorias sejam comercializadas no <i>e-commerce</i>, tais como, código barras, descrição do produto, preço de custo, preço de venda, quantidade em estoque, marca, setor, etc.. Além de possuir controle de estoque e acesso as funções que possibilitem a realização do cadastro de novas mercadorias, realizar alterações diversas e exclusões.

* **[RF 004] Módulo de Pedidos**  
Neste módulo será realizado o processamento dos pedidos emitidos e a atualização do status do mesmo, alem de, ser o responsável por enviar solicitações ao modulo de pagamento para saber a situação do pagamento e dar continuidade ou não ao envio do pedido.

* **[RF 005] Módulo de Pagamentos**  
Este módulo terá um CRUD com as opções de pagamento e será o responsável por realizar a conexão com a API e enviar os dados do pedido através de uma conexão segura.

* **[RF 006] Módulo de Vendas**   
Este módulo vai realizar a validação dos dados de todos os módulos do pedido para poder liberar a venda e a entrega além de alimentar as tabelas de vendas. 

* **[RF 007] Módulo de Entregas**  
O módulo de entrega terá um CRUD para o gerenciamento da frota de veículos que são utilizados para a realização das entregas. 

* **[RF 008] Filtros de Busca**  
Este módulo possibilitará ao cliente utilizar filtros na busca de produtos, tais como, filtro de marca, categoria, maior preço, menor preço e mais vendidos.

* **[RF 009] Gerenciador de Relatórios**  
Este gerenciador será responsável por gerar relatórios que auxiliem na administração da empresa e controle de vendas, tais como, relatório de vendas, relatório de estoque, relatório de produtos mais vendidos, relatório de produtos com estoque mínimo...

* **[RF 010] Gerenciador de Gráficos**  
Este gerenciador ficará encarregado de coletar informações do banco e realizar projeções em formato de gráficos.  

### 4.2 Requisitos Não Funcionais

A seguir serão apresentados os requisitos não funcionais:

* **[RNF 001] O sistema deve ser _web_**  
Por ser um sistema totalmente _web_ o usuário dependerá da conexão de internet para utilizar o mesmo
* **[RNF 002] O sistema deve ser responsivo**  
O sistema deverá se adaptar a diferentes dispositivos com resolução e tamanho de tela diferentes  
* **[RNF 003] O sistema deve rodar nas versões mais recentes dos principais navegadores**  
Para poder atingir um público maior o sistema deve rodar nos principais navegadores em suas versões mais recentes
* **[RNF 004] O sistema deve salvar os _logs_ de toda a área administrativa com data/hora e alteração feita**  
Para oferecer um nível de segurança mais elevado o sistema deve armazenar os _logs_ de todas as transações realizadas no sistema para facilitar a realização de possíveis auditorias   

***

## 5. Diagrama ER

<a href="http://oi68.tinypic.com/30rlhkm.jpg"><img src="http://oi68.tinypic.com/30rlhkm.jpg" alt="Diagrama ER">

***

## 6. Tecnologias Utilizadas

* PHP
* HTML5
* CSS3
* Bootstrap
* JavaScript
* jQuery
* Ajax
* MySQL
* Laravel

***

## 7. Cronograma  

<table align="center" border="1" cellpadding="1" cellspacing="1" style="width:1000px">
  <tbody>
    <tr>
      <td align="center"><strong>Atividade</strong></td>
      <td><strong>Mar</strong></td>
      <td><strong>Abr</strong></td>
      <td><strong>Mai</strong></td>
      <td><strong>Jun</strong></td>
      <td><strong>Jul</strong></td>
      <td><strong>Ago</strong></td>
      <td><strong>Set</strong></td>
      <td><strong>Out</strong></td>
      <td><strong>Nov</strong></td>
      <td><strong>Dez</strong></td>
    </tr>
                <tr>
                      <td align="center">Analisar sistemas com mesmo objetivo</td>
                      <td align="center" name="marco">✔️</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                      <td align="center">Levantamento de Requisitos</td>
                     <td align="center" name="marco">✔️</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                      <td align="center">Desenvolver o Diagrama ER</td>
                      <td align="center" name="marco">✔️</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                      <td align="center">Aprofundar os conhecimentos em PHP</td>
                     <td align="center" name="marco">✔️</td>
                      <td align="center" name="abril">✔️</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">X</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">X</td>
                      <td align="center" name="novembro">X</td>
                      <td align="center" name="dezembro">X</td>
                </tr>
                <tr>
                 <td align="center">Estudar Framework Laravel</td>
                      <td align="center" name="marco">✔️</td>
                      <td align="center" name="abril">✔️</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">X</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">X</td>
                      <td align="center" name="novembro">X</td>
                      <td align="center" name="dezembro">X</td>
                </tr>
                <tr>
                 <td align="center">Estudar Framework Bootstrap</td>
                      <td align="center" name="marco">✔️</td>
                      <td align="center" name="abril">✔️</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">X</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">X</td>
                      <td align="center" name="novembro">X</td>
                      <td align="center" name="dezembro">X</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver Rotas e Migrations no Laravel</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">✔️</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>  
                <tr>
                 <td align="center">Desenvolver CRUD da Área Administrativa</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">✔️</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>   
                <tr>
                 <td align="center">Desenvolver CRUD de Produtos</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">✔️</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr> 
                <tr>
                 <td align="center">Estudar a API do Facebook</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio"><b>**</b></td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr> 
                 <tr>
                 <td align="center">Estudar a API do Correios</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr> 
                <tr>
                 <td align="center">Desenvolver CRUD de Setores</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver CRUD de Categorias</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver CRUD de Sub-Categorias</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio"><b>**</b></td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr> 
                <tr>
                 <td align="center">Desenvolver CRUD de Cargos</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver CRUD de Formas de Pagamento</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">X</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>  
                <tr>
                 <td align="center">Desenvolver CRUD de Marcas</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>  
                <tr>
                 <td align="center">Desenvolver CRUD de Unidades</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">✔️</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>  
                 <td align="center">Desenvolver Integração API Facebook</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio"><b>**</b></td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr> 
                <tr>
                 <td align="center">Desenvolver CRUD de Frota de Veículos</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho"><b>**</b></td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Estudar as APIs de Pagamento</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver o Hotsite</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver CRUD da Área do Cliente</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver CRUD de Pedidos</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">X</td>
                      <td align="center" name="julho">X</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>   
                <tr>
                 <td align="center">Desenvolver sistema de controle de permissões</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">X</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">X</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>                             
                <tr>
                 <td align="center">Desenvolver integração com API de Pagamento</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">X</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Desenvolver integração com API do Correios</td>
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">&nbsp;</td>
                      <td align="center" name="outubro">&nbsp;</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
                <tr>
                 <td align="center">Escrever o Artigo</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">X</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">X</td>
                      <td align="center" name="novembro">X</td>
                      <td align="center" name="dezembro">X</td>
                </tr>                
                <tr>
                 <td align="center">Desenvolver o sistema de geração de relatórios</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">X</td>
                      <td align="center" name="outubro">X</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
  </tbody>
</table>

### Legenda

✔️   - Tarefas realizadas  
**  - Tarefas em andamento   
X   - Tarefas a fazer  
!!  - Tarefas atrasadas   


***

## 8. Gerenciamento do Projeto

Para o gerenciamento do projeto está sendo utilizado a ferramenta Trello.  
[Link p/ Trello](https://trello.com/b/byBOlgMI/tcc-i)

## 9. Sistemas Similares

* [Delivery Treichel](https://delivery.atacadotreichel.com.br/)
* [Mago Drive](https://www.magodrive.com.br/)