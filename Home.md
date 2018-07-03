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

## 3. Referencial Teórico

O <i>e-commerce</i> no Brasil obteve um faturamento de R$ 21 bilhões só no primeiro semestre de 2017. Isso mostra que os consumidores estão optando por mais autonomia e comodidade para comprar [Sebrae 2017].

<p align="justify">Segundo a Associação Brasileira de Comércio Eletrônico (ABComm), o <i>e-commerce</i> brasileiro partiu de um faturamento de R$ 18,5 bilhões em 2011 para mais de R$ 60 bilhões em 2017, ano em que alcançou 12% de crescimento [Exame 2018].

O desenvolvimento dos <i>e-commerces</i> levou a uma ampliação da concorrência entre as lojas virtuais, de forma a melhorar a profissionalização dos serviços e, consequentemente, aumentar as experiências positivas dos usuários que realizam suas compras. De acordo com uma pesquisa realizada pela Ebit, os <i>e-commerces</i> chegaram a registrar 15,3% de crescimento em seu faturamento no período de um ano [Portal Terra 2018]. 

O mercado de <i>e-commerce</i> continua ganhando destaque na economia brasileira e deve crescer 12%, movimentando R$ 53,5 bilhões em 2018. As projeções são do relatório Webshoppers 37, divulgado pela Ebit. Mais de 60 milhões de consumidores farão compras <i>online</i> este ano, impulsionando o setor. [Revista E-commerce Brasil 2018].

Devido aos fatos que mostram o crescimento das compras <i>online</i>, os Supermercados, foco deste trabalho, precisam não somente acompanhar esse desenvolvimento, mas para ter um melhor atendimento a esta demanda, expandir sua área de atuação, trazendo a necessidade da utilização de sistemas de informação para poder organizar seus dados agilizando as tomadas de decisão.</p>

***

## 4. Objetivos  
### 4.1 Objetivo Geral

<p align="justify">Este projeto tem como objetivo geral atender a necessidade de estabelecimentos que precisam de um <i>e-commerce</i> para divulgar seu negócio e alavancar suas vendas, possibilitando aos clientes realizar seus pedidos no <i>site</i> e receber as compras em sua residência sem a necessidade de deslocamento.</p>

### 4.2 Objetivos Específicos
Para chegar ao resultado esperado, os seguintes objetivos específicos são necessários:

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
* Desenvolver CRUD de Sub-Categorias 
* Desenvolver CRUD de Produtos
* Desenvolver CRUD de Cargos
* Desenvolver CRUD de Formas de Pagamento 
* Desenvolver CRUD de Marcas
* Desenvolver CRUD de Unidades
* Desenvolver CRUD de Veículos
* Desenvolver CRUD de Pedidos  
* Desenvolver CRUD de Fornecedores  
* Desenvolver os Filtros de Busca
* Desenvolver integração com API de Pagamento  
* Desenvolver o compartilhamento de pedidos com familiares
* Desenvolver integração com API do Correios
* Desenvolver integração com API do Facebook 
* Desenvolver sistema de controle de permissões
* Desenvolver sistema de geração de relatórios e gráficos
* Escrever o Artigo

***

## 5. Levantamento de Requisitos

### 5.1 Requisitos Funcionais

A seguir são apresentados os requisitos funcionais:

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
O módulo de entrega terá um CRUD para o gerenciamento de veículos que são utilizados para a realização das entregas. 

* **[RF 008] Filtros de Busca**  
Este módulo possibilitará ao cliente utilizar filtros na busca de produtos, tais como, filtro de marca, categoria, maior preço, menor preço e mais vendidos.

* **[RF 009] Gerenciador de Relatórios**  
Este gerenciador será responsável por gerar relatórios que auxiliem na administração da empresa e controle de vendas, tais como, relatório de vendas, relatório de estoque, relatório de produtos mais vendidos, relatório de produtos com estoque mínimo...

* **[RF 010] Gerenciador de Gráficos**  
Este gerenciador ficará encarregado de coletar informações do banco e realizar projeções em formato de gráficos.  

### 5.2 Requisitos Não Funcionais

A seguir são apresentados os requisitos não funcionais:

* **[RNF 001] O sistema deve ser _web_**  
Por ser um sistema totalmente _web_ o usuário dependerá da conexão de internet para utilizar o mesmo
* **[RNF 002] O sistema deve ser responsivo**  
O sistema deverá se adaptar a diferentes dispositivos com resolução e tamanho de tela diferentes  
* **[RNF 003] O sistema deve rodar nas versões mais recentes dos principais navegadores**  
Para poder atingir um público maior o sistema deve rodar nos principais navegadores em suas versões mais recentes
* **[RNF 004] O sistema deve salvar os _logs_ de toda a área administrativa com data/hora e alteração feita**  
Para oferecer um nível de segurança mais elevado o sistema deve armazenar os _logs_ de todas as transações realizadas no sistema para facilitar a realização de possíveis auditorias   

***

## 6. Diagrama de Casos de Uso

Na Figura 1 abaixo, é visto o diagrama de casos de uso, onde pode-se identificar quatro atores:
  
* O **cliente** possui as funções de realizar e gerenciar seus pedidos, gerenciar as informações do seu perfil e visualizar os produtos.  
* O **funcionário** poderá gerenciar os pedidos realizados pelos clientes, gerenciar as entregas e gerenciar os produtos.  
* O **gerente** poderá gerenciar os clientes, gerenciar usuários com cargo inferior a ele, gerenciar fornecedores e gerar relatórios de vendas.  
* O **administrador**, por sua vez, realizará todas as funções do gerente e será o responsável por cadastrar novos usuários e novos cargos de usuários.  

<a href="https://image.ibb.co/fN98TJ/Diagrama_de_Caso_de_Uso.png" target="_blank"><img src="https://image.ibb.co/fN98TJ/Diagrama_de_Caso_de_Uso.png" alt="Diagrama de Caso de Uso">

**Figura 1 - Diagrama de casos de uso**

***

## 7. Diagrama ER

A seguir tem-se o diagrama Entidade Relacionamento (ER), do banco de dados. Ele é composto por vinte e três tabelas. Logo abaixo tem-se uma lista das principais tabelas com um resumo de seu funcionamento:

* **Produtos:**   armazena todos os dados necessários para venda dos produtos.
* **Pedidos:** armazenará todos os dados do cliente que realizou a compra, valor total do pedido, forma de pagamento, frete e o <i>status</i> da compra.   
* **Vendas:** receberá um resumo das vendas realizadas, através dela são gerados relatórios de vendas.   
* **Cargos:** receberá os cargos dos usuários que utilizam o sistema.  
* **Permissões:** contém as permissões de cada tipo de usuário.  
* **Log:** é nesta tabela que ficarão salvas todas as movimentações feitas pelo usuário, por exemplo a alteração no cadastro de um produto.

<a href="https://image.ibb.co/iDF45T/Diagrama_att.png" target="_blank"><img src="https://image.ibb.co/iDF45T/Diagrama_att.png" alt="Diagrama ER">

**Figura 2 - Diagrama ER**

***

## 8. Tecnologias Utilizadas

A seguir são apresentadas as tecnologias utilizadas:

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

## 9. Prototipação de Telas

<p align="justify">Para exemplificar algumas das funcionalidades do sistema será apresentada a prototipagem das telas referentes a elas iniciando na Figura 3. Conforme à Figura 3, tem-se o cadastro de produtos onde são colocadas as principais informações sobre cada produto.</p>

<a href="https://image.ibb.co/j8BoFT/Tela_de_cadastro_de_produtos.png" target="_blank"><img src="https://image.ibb.co/j8BoFT/Tela_de_cadastro_de_produtos.png" alt="Tela de cadastro de produto">  

**Figura 3 - Tela de cadastro de produto**

<hr></hr>

Na Figura 4 é visto a tela contendo o botão para cadastrar um novo produto, uma tabela com a listagem dos produtos cadastrados e os ícones que abrem as modais com as funções de editar, visualizar ou excluir um registro.

<a href="https://image.ibb.co/dEDrkT/Listagem_de_Produtos.png" target="_blank"><img src="https://image.ibb.co/dEDrkT/Listagem_de_Produtos.png" alt="Tela com a listagem de produtos"> 

**Figura 4 - Tela de listagem dos produtos**

<hr></hr>

Na Figura 5 tem-se a tela contendo o formulário para o usuário logar e autenticar seu usuário no sistema

<a href="https://image.ibb.co/b2Pm28/Tela_Login_e_Market.jpg" target="_blank"><img src="https://image.ibb.co/b2Pm28/Tela_Login_e_Market.jpg" alt="Tela de autenticação de usuário">

**Figura 5 - Tela de autenticação de usuários**

***

## 10. Cronograma  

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
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">&nbsp;</td>
            <td align="center" name="setembro">&nbsp;</td>
            <td align="center" name="outubro">&nbsp;</td>
            <td align="center" name="novembro">&nbsp;</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr>
        <tr>
            <td align="center">Estudar Framework Laravel</td>
            <td align="center" name="marco">✔️</td>
            <td align="center" name="abril">✔️</td>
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
            <td align="center">Estudar Framework Bootstrap</td>
            <td align="center" name="marco">✔️</td>
            <td align="center" name="abril">✔️</td>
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
            <td align="center" name="maio"><b>✔️</b></td>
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
            <td align="center" name="maio"><b>&nbsp;</b></td>
            <td align="center" name="junho">✔️</td>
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
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">✔️</td>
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
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">✔️</td>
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
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">✔️</td>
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
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">✔️</td>
            <td align="center" name="agosto">&nbsp;</td>
            <td align="center" name="setembro">&nbsp;</td>
            <td align="center" name="outubro">&nbsp;</td>
            <td align="center" name="novembro">&nbsp;</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr> 
        <tr>
            <td align="center">Desenvolver CRUD de Fornecedores</td>
            <td align="center" name="marco">&nbsp;</td>
            <td align="center" name="abril">&nbsp;</td>
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">✔️</td>
            <td align="center" name="agosto">&nbsp;</td>
            <td align="center" name="setembro">&nbsp;</td>
            <td align="center" name="outubro">&nbsp;</td>
            <td align="center" name="novembro">&nbsp;</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr>  
        <tr>
            <td align="center">Desenvolver CRUD de Veículos</td>
            <td align="center" name="marco">&nbsp;</td>
            <td align="center" name="abril">&nbsp;</td>
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho"><b>&nbsp;</b></td>
            <td align="center" name="julho">✔️</td>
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
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">✔️</td>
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
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">X</td>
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
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">X</td>
            <td align="center" name="setembro">&nbsp;</td>
            <td align="center" name="outubro">&nbsp;</td>
            <td align="center" name="novembro">&nbsp;</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr>
        <tr>
            <td align="center">Desenvolver Integração API Facebook</td>
            <td align="center" name="marco">&nbsp;</td>
            <td align="center" name="abril">&nbsp;</td>
            <td align="center" name="maio"><b>&nbsp;</b></td>
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">X</td>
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
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">X</td>
            <td align="center" name="setembro">&nbsp;</td>
            <td align="center" name="outubro">&nbsp;</td>
            <td align="center" name="novembro">&nbsp;</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr>   
        <tr>
            <td align="center">Desenvolver integração com API de Pagamento</td>
            <td align="center" name="marco">&nbsp;</td>
            <td align="center" name="abril">&nbsp;</td>
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">X</td>
            <td align="center" name="setembro">X</td>
            <td align="center" name="outubro">X</td>
            <td align="center" name="novembro">&nbsp;</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr>
        <tr>
            <td align="center">Desenvolver os filtros de busca</td>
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
        <tr>
            <td align="center">Desenvolver sistema de controle de permissões</td>
            <td align="center" name="marco">&nbsp;</td>
            <td align="center" name="abril">&nbsp;</td>
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">&nbsp;</td>
            <td align="center" name="setembro">X</td>
            <td align="center" name="outubro">X</td>
            <td align="center" name="novembro">X</td>
            <td align="center" name="dezembro">&nbsp;</td>
        </tr>                             
        <tr>
            <td align="center">Desenvolver integração com API do Correios</td>
            <td align="center" name="marco">&nbsp;</td>
            <td align="center" name="abril">&nbsp;</td>
            <td align="center" name="maio">&nbsp;</td>
            <td align="center" name="junho">&nbsp;</td>
            <td align="center" name="julho">&nbsp;</td>
            <td align="center" name="agosto">&nbsp;</td>
            <td align="center" name="setembro">X</td>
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
            <td align="center" name="agosto">&nbsp;</td>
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

## 11. Implementações Futuras

A seguir são apresentadas as implementações futuras:

* Desenvolver Módulo ERP
* Desenvolver Módulo Fiscal
* Permitir compra com mais de um meio de pagamento
* Permitir compra compartilhada

## 12. Sistemas Similares

### 12.1 Delivery Treichel
![Treichel](https://image.ibb.co/guYSey/Treichel.png)
<p align="justify">É um Macro Mercado que fica situado em Pelotas, foi fundado em 1990 e hoje é um dos maiores comércios que estão em funcionamento na cidade. Inicialmente realizava suas vendas apenas no próprio estabelecimento e via tele-vendas, entrou para o comercio eletrônico recentemente e possibilita aos seus clientes visualizar e realizar seus pedidos <i>online</i>.</p>

### 12.2 Mago Drive
![Mago Drive](https://image.ibb.co/ia5OKy/Magodrive.png)
A empresa foi fundada em 1998, tendo atualmente 4 lojas físicas em Porto Alegre. Porém, o Magodrive iniciou suas atividades no comercio eletrônico apenas em setembro de 2016, sendo pioneiro no mercado gaúcho, lançando o primeiro supermercado online com serviços de delivery e drive thru e possibilita aos seus clientes visualizar e realizar seus pedidos <i>online</i>..

<p align="justify">A diferença dos sistemas similares citados acima para o <b>eMarket</b> é que o intuito do projeto após a conclusão dos itens propostos e das implementações futuras é tornar-se uma solução completa para as empresas, possibilitando compartilhar os pedidos realizados com amigos e/ou parentes, possibilitar a venda de produtos com mais de uma forma de pagamento e integrar uma ERP completa totalmente <i>web</i> para que as empresas não precisem utilizar outra ferramenta para gerenciar seu negócio.</p> 

<table align="center" border="1" cellpadding="1" cellspacing="1" style="width:1000px">
    <tbody>
        <tr>
            <td align="center"><strong>Funcionalidade</strong></td>
            <td align="center"><strong>Mago Drive</strong></td>
            <td align="center"><strong>Treichel</strong></td>
            <td align="center"><strong>eMarket</strong></td>
        </tr>
        <tr>
            <td align="center">Vendas </td>
            <td align="center" name="magodrive">✔️</td>
            <td align="center" name="treichel">✔️</td>
            <td align="center" name="emarket">✔️</td>
        </tr>
        <tr>
            <td align="center">Login Social</td>
            <td align="center" name="magodrive">✔️</td>
            <td align="center" name="treichel">X</td>
            <td align="center" name="emarket">✔️</td>
        </tr>
        <tr>
            <td align="center">Design Responsivo</td>
            <td align="center" name="magodrive">X</td>
            <td align="center" name="treichel">✔️</td>
            <td align="center" name="emarket">✔️</td>
        </tr>
        <tr>
            <td align="center">Informações Nutricionais</td>
            <td align="center" name="magodrive">X</td>
            <td align="center" name="treichel">X</td>
            <td align="center" name="emarket">✔️</td>
        </tr>
        <tr>
            <td align="center">ERP Web</td>
            <td align="center" name="magodrive">X</td>
            <td align="center" name="treichel">X</td>
            <td align="center" name="emarket">✔️</td>
        </tr>
    </tbody>
</table>

## 13. Gerenciamento do Projeto

Para o gerenciamento do projeto está sendo utilizado a ferramenta Trello.  
[Link p/ Trello](https://trello.com/b/byBOlgMI/tcc-i)

## 14. Referências

Sebrae (2017). Disponível em: < http://blog.sebrae-sc.com.br/crescimento-do-e-commerce-no-brasil-por-que-obter-um-negocio-online/ > Acesso em: 10/04/2018.

Exame (2018). Disponível em: < http://www.exame.abril.com.br >. Acesso em: 19/04/2018.

Portal Terra (2018). Disponível em: < https://www.terra.com.br > Acesso em 15/05/2018.

Revista E-commerce Brasil (2018). Disponível em: < https://www.ecommercebrasil.com.br > Acesso em 20/06/2018.