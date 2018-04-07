# **Título**
<p align="center">
<img src="http://oi65.tinypic.com/2q99ua8.jpg" width="260" height="200;"></p>

## **<p align="center"> **eMarket - E-Commerce para Supermercados**</p>**  

* ###  **Kelvin Ferreira Souza - kelvin@ferreirasouza.com**

***

## Orientador
* ### **Prof. Dr. Paulo Roberto Gomes Luzzardi**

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
* Desenvolver integração com API do Correios
* Desenvolver CRUD de Frota de Veículos
* Desenvolver sistema de controle de permissões
* Desenvolver sistema de geração de relatórios e gráficos
* Escrever o Artigo

***

## 4. Levantamento de Requisitos

### 4.1 Requisitos Funcionais

A seguir serão apresentados os requisitos funcionais:

* **[RF 001] Gerenciamento de Empresas**   
Este modulo conterá os cadastros da matriz e suas filiais, tais como, opções para editar, cadastrar e excluir os registros.

* **[RF 002] Gerenciamento de Pessoas**    
A função deste modulo é gerenciar as pessoas do sistema, podendo realizar o cadastro de clientes, funcionários, tipos de pessoas e cargos, além de, realizar alterações cadastrais e exclusões quando necessário. Este modulo contribui também para o controle de acesso ao sistema com base no tipo de pessoa e no cargo cadastrado.

* **[RF 003] Gerenciamento de Produtos**  
O modulo de Produtos conterá todas as informações necessárias para que as mercadorias sejam comercializadas no <i>e-commerce</i>, tais como, código barras, descrição do produto, preço de custo, preço de venda, quantidade em estoque, marca, setor, etc... Dependendo das permissões que o usuário possui ele também poderá ter acesso as funções que possibilitem a realização do cadastro de novas mercadorias, realizar alterações diversas e exclusões.

* **[RF 004] Gerenciamento de Fornecedores**   
Este modulo conterá os registros dos fornecedores das mercadorias comercializadas, tais como, seus dados cadastrais e de contato.

* **[RF 005] Gerenciamento de Pedidos**  
Neste modulo será realizado o processamento dos pedidos emitidos e será responsável por solicitar do modulo de pagamento a confirmação para dar continuidade ou não ao envio do pedido.]

* **[RF 006] Gerenciamento de Pagamentos**  
Este modulo será o responsável por realizar a conexão com a API de pagamento e enviar os dados do pedido para a empresa. 

* **[RF 006] Cadastrar Formas de Pagamento**  
* **[RF 007] Cadastrar Formas de de Entrega** 
* **[RF 009] Cadastrar Frota de Veículos**   
* **[RF 010] Listar Produtos**  
* **[RF 011] Listar Usuários**  
* **[RF 012] Listar Vendas**  
* **[RF 013] Listar Entregas**      
* **[RF 014] Listar Frota de Veículos**  
* **[RF 015] Permitir pesquisa por filtro de preço**  
* **[RF 016] Permitir pesquisa por filtro de categoria**  
* **[RF 017] Permitir pesquisa por filtro de marca**  
* **[RF 018] Permitir pesquisa por filtro de produtos mais vendidos**  
* **[RF 019] Permitir pesquisa por filtro de maior e menor preço**  
* **[RF 020] Gerar Relatório de Vendas**  
* **[RF 021] Gerar Relatório de Estoque**
* **[RF 022] Gerar Relatório de Produtos com Estoque Mínimo**
* **[RF 023] Gerar Relatório dos Produtos Mais Vendidos**    
* **[RF 024] Gerar Relatório de Clientes que mais compram**  
* **[RF 025] Gerar Gráfico de Vendas**  

### 4.2 Requisitos Não Funcionais

A seguir serão apresentados os requisitos não funcionais:

* **[RNF 001] O sistema deve ser _web_**  
* **[RNF 002] O sistema deve ser responsivo**  
* **[RNF 003] O sistema deve rodar nas versões mais recentes dos principais navegadores**  
* **[RNF 004] O sistema deve ser distribuído**  
* **[RNF 005] O sistema deve salvar os _logs_ de toda a área administrativa com data/hora e alteração feita**  

***

## 5. Diagrama ER

<a href="http://oi65.tinypic.com/k04m80.jpg"><img src="http://oi65.tinypic.com/k04m80.jpg" alt="Diagrama ER">

***

## 6. Tecnologias Utilizadas

* PHP
* HTML
* CSS
* Bootstrap
* JavaScript
* jQuery
* Ajax
* MYSQL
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
                      <td align="center" name="marco">X</td>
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
                     <td align="center" name="marco">X</td>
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
                      <td align="center" name="marco">X</td>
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
                     <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">O</td>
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
                 <td align="center">Estudar Framework Laravel</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">O</td>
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
                 <td align="center">Estudar Framework Bootstrap</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">O</td>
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
                 <td align="center">Desenvolver Rotas e Migrations no Laravel</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">X</td>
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
                      <td align="center" name="abril">O</td>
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
                      <td align="center" name="abril">O</td>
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
                      <td align="center" name="maio">O</td>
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
                      <td align="center" name="maio">O</td>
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
                      <td align="center" name="maio">O</td>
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
                      <td align="center" name="maio">O</td>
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
                      <td align="center" name="maio">O</td>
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
                      <td align="center" name="maio">O</td>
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
                      <td align="center" name="maio">O</td>
                      <td align="center" name="junho">&nbsp;</td>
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
                      <td align="center" name="junho">O</td>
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
                      <td align="center" name="junho">O</td>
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
                      <td align="center" name="junho">O</td>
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
                      <td align="center" name="junho">O</td>
                      <td align="center" name="julho">O</td>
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
                      <td align="center" name="julho">O</td>
                      <td align="center" name="agosto">O</td>
                      <td align="center" name="setembro">O</td>
                      <td align="center" name="outubro">O</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>                             
                <tr>
                 <td align="center">Desenvolver integração com API de Pagamento</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">O</td>
                      <td align="center" name="agosto">O</td>
                      <td align="center" name="setembro">O</td>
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
                      <td align="center" name="agosto">O</td>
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
                      <td align="center" name="agosto">O</td>
                      <td align="center" name="setembro">O</td>
                      <td align="center" name="outubro">O</td>
                      <td align="center" name="novembro">O</td>
                      <td align="center" name="dezembro">O</td>
                </tr>                
                <tr>
                 <td align="center">Desenvolver o sistema de geração de relatórios</td>
                      <td align="center" name="marco">&nbsp;</td>
                      <td align="center" name="abril">&nbsp;</td>
                      <td align="center" name="maio">&nbsp;</td>
                      <td align="center" name="junho">&nbsp;</td>
                      <td align="center" name="julho">&nbsp;</td>
                      <td align="center" name="agosto">&nbsp;</td>
                      <td align="center" name="setembro">O</td>
                      <td align="center" name="outubro">O</td>
                      <td align="center" name="novembro">&nbsp;</td>
                      <td align="center" name="dezembro">&nbsp;</td>
                </tr>
  </tbody>
</table>

### Legenda

X - Tarefas realizadas  
O - Tarefas a fazer  


***

## 8. Gerenciamento do Projeto

Para o gerenciamento do projeto está sendo utilizado a ferramenta Trello.  
[Link p/ Trello](https://trello.com/b/byBOlgMI/tcc-i)