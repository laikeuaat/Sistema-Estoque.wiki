# 📄 Documento de Requisitos 
## Sumário

1.    ####  Prefácio 
2.   #### Introdução     
3.  #### Glossário 
4.  #### Definição de Requisitos de Usuário 
5.  #### Arquitetura do Sistema 
6.  #### Especificação de Requisitos do Sistema 
7. #### Modelos do Sistema    
8.  #### Evolução do Sistema 
9.  #### Apêndices 


## Prefácio 📌
Este documento tem como objetivo definir os requisitos do Sistema de Gestão de Estoque e Fornecedores (SGEF). Ele será utilizado por desenvolvedores, analistas de sistemas e <i>stakeholders¹</i> interessados no projeto.
#### Histórico de Versões:
<table border=1>
<tr>
<td><b>Versão</b></td>
<td><b>Data</b></td>
<td><b>Autor</b></td>
<td><b>Descrição </b></td>
</tr>
<tr>
<td><i>1.0</i></td>
<td>17/03/2025</td>
<td> Camila Fernanda de Carvalho</td>
<td> Criação inicial do documento </td>
</tr>
</table>

## Introdução 📌


#### Necessidade do Sistema

O sistema **SGEF²** foi projetado para atender à demanda por um gerenciamento mais eficiente de estoques e fornecedores. Sua proposta é automatizar os processos de controle, minimizando a ocorrência de erros manuais e proporcionando maior agilidade nas operações de administração de produtos e fornecedores.

#### Objetivo

O objetivo do **SGEF²** é oferecer uma solução local que permita o cadastro, consulta, atualização e acompanhamento de informações sobre produtos e fornecedores, facilitando o processo de tomada de decisões e garantindo maior organização e controle nas operações de estoque.

## Glossário 📌

<table border=1>
<tr>
<td><b>Termo</b></td>
<td><b>Definição</b></td>
</tr>
<tr>
<td><i><b>Stakeholder¹</b></i></td>
<td><i>Stakeholder</i> é um termo que se refere a qualquer pessoa, grupo ou entidade que tenha interesse ou seja afetado por uma empresa ou projeto</td>
</tr>
<tr>
<td><i><b>SGBEF²</b></i></td>
<td>Sigla de <i>Sistema de Gestão de Estoque e Fornecedores</i>, utilizada no documento para se referir ao sistema de forma mais sucinta . </td>
</tr>
<tr>
<td><i><b>CRUD³</b></i></td>
<td>  Acrônimo para <i><b>Create</b></i> (criar), <i><b>Read</b></i> (ler), <i><b>Update</b></i> (atualizar) e <i><b>Delete</b></i> (apagar)</td>
</tr>
<td><i><b>Clean Architecture⁴ </b></i></td>
<td>  Arquitetura de <i>software</i> proposta por Robert Cecil Martin que tem por objetivo padronizar e organizar o código desenvolvido, favorecer a sua reusabilidade, assim como independência de tecnologia.</td>
</tr>
<tr>
<td><b><i> Python ⁵</i></b></td>
<td>  Linguagem de programação de alto nível, orientada a objetos, que pode ser usada para criar uma variedade de aplicações. É uma linguagem de código aberto, gratuita e multiplataforma.</td>
</tr>
<tr>
<td><b><i> MySQL ⁶</i></b></td>
<td>  Sistema de gerenciamento de banco de dados relacional de código aberto. Ele é usado para armazenar e organizar dados em tabelas relacionadas.</td>
</tr>
<tr>
<td><b><i>Tkinter ⁷</i></b></td>
<td>  Biblioteca do Python que permite criar interfaces gráficas de usuário (<i>GUI</i>). É a interface padrão do <i><b>Python ⁵</b></i> e está incluída na maioria das instalações.</td>
</tr>
</table>

## Definição de Requisitos de Usuário 📌

O sistema deve oferecer serviços como:
  * <b><i> CRUD³ </i>de produtos e fornecedores;</b>
  *  <b>Consulta de Estoque;</b>
  * <b>Alerta de produto além do prazo de validade</b>
  * <b>Registro de entrada e saída dos produtos</b>
  * <b> Calculo de lucro geral</b>
 #### Requisitos Não Funcionais:
 * O sistema deve ser responsivo e intuitivo.
## Arquitetura do Sistema 📌
O sistema será desenvolvido como uma aplicação desktop, utilizando <i><b>Clean Architecture⁴ </b></i>, além disso será utilizado as seguintes tecnologias:
#### <i> Python ⁵</i> como principal linguagem de programação.
<img src = 'https://cdn-icons-png.flaticon.com/256/5968/5968350.png'>

#### <i>MySQL ⁶</i> como principal sistema de Banco de Dados
<img src='https://cdn.iconscout.com/icon/free/png-256/free-mysql-21-1174941.png'>

#### <i> Tkinter ⁷</i> como framework para interface gráfica

<img src='https://customtkinter.tomschimansky.com/img/icon.ico'>

## Especificação de Requisitos do Sistema

#### Requisitos Funcionais

O sistema **SGEF** oferecerá os seguintes serviços:

1.  **CRUD³ de Produtos e Fornecedores**: Permite a criação, leitura, atualização e exclusão de produtos e fornecedores no sistema, garantindo a gestão completa dessas informações.
    
2.  **Consulta de Estoque**: Disponibiliza a consulta ao estoque, permitindo ao usuário visualizar a quantidade e os detalhes dos produtos disponíveis.
    
3.  **Alerta de Produto Além do Prazo de Validade**: O sistema enviará alertas quando um produto estiver prestes a vencer ou já estiver fora do prazo de validade, ajudando a prevenir desperdícios.
    
4.  **Registro de Entrada e Saída dos Produtos**: Registra todas as movimentações de entrada e saída dos produtos no estoque, permitindo um controle detalhado sobre o fluxo de mercadorias.
    
5.  **Cálculo de Lucro Geral**: O sistema calculará automaticamente o lucro geral com base nas entradas e saídas dos produtos, oferecendo relatórios financeiros detalhados.
    

#### Requisitos Não Funcionais

1.  **Responsividade e Intuitividade**: O sistema deve ser responsivo, garantindo que a interface seja acessível em diferentes dispositivos e tamanhos de tela. Além disso, a interface deve ser intuitiva, permitindo que o usuário realize tarefas facilmente, sem a necessidade de treinamento.

## Modelos do Sistema

Nesta seção, serão apresentados diagramas e fluxogramas que descrevem os relacionamentos entre os componentes do sistema.

----------

## Evolução do Sistema

Espera-se que futuras versões incluam integração com outros sistemas e melhorias na interface.

----------

## Apêndices

Informações adicionais sobre padrões de desenvolvimento e requisitos técnicos mínimos para execução do sistema.


