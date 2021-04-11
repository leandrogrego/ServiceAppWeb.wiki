# Bem Vindo ao ServiceAppWeb wiki!

## 1. O que é:
Um dos grandes problemas encontrados na prestação de serviços autônomos é a dificuldade de se encontrar prestadores de serviços que atendam os mais diversos tipos de trabalho e mais difícil ainda, são profissionais de referência que tenhamos o mínimo de garantia na hora de contratá-los.
Esta é a premissa que levou a desenvolver o ServiceApp Web, uma rede social que fornece uma lista de profissionais de diversas áreas, com um sistema de fácil contato, através de uma interface web para computadores e smartphones, trazendo comodidade e segurança tanto para o prestador de serviço quanto para o contratante, além de proporcionar a qualquer pessoa que tenha algum tipo de conhecimento técnico a possibilidade de oferecer melhor seus serviços sem nenhum custo inicialmente.

## 2. Objetivo

O objetivo do ServiceApp Web é centralizar os prestadores de serviço em uma única plataforma para facilitar tanto para quem busca profissionais de áreas especificas, como para quem tem algum conhecimento técnico e quer iniciar suas atividades como profissional autônomo.

## 3. Descrição do Produto

O sistema ServiceApp Web disponibiliza uma aplicação para os profissionais onde eles se cadastram com suas especialidades, podendo ser contratados por clientes que necessitam dessas qualidades, clientes que também terão um cadastro e poderão trocar mensagens com os profissionais, proporcionado um respaldo para os prestadores que prestam um bom serviço.

### 3.1. Abrangência
O sistema abrange profissionais das mais diversas áreas, desde diplomados a pessoas com trabalhos informais, está aberto a qualquer um que queira praticar uma atividade remunerada de forma autônoma e que atenda aos requisitos de alguma especialidade.

###3.2. Papel dos Atores
Atores são pessoas, equipamentos ou outros sistemas que interagem como sistema em questão, enviando ou recebendo mensagens.
Abaixo estão descritos de forma resumida o papel dos atores do ServiceApp Web.

####3.2.1.	Descrição dos Papeis
**Atores**
**- Descrição**

USUÁRIO	
- Cadastra-se
- Efetuará Login
- Pesquisar Serviço
- Pesquisar Prestador
- Enviar Mensagem
- Ler Mensagens

PRESTADOR DE SERVIÇOS
- Selecionar serviços prestados
- Responder Mensagens

ADMINISTRADOR	
- CRUD de Serviços
- Bloqueio/Desbloqueio de Usuário
- Bloqueio/Desbloqueio de Prestador

## 4. Solução Tecnológica Escolhida

O sistema foi desenvolvido para a plataforma web utilizando a linguagem JAVA com o auxílio do Spring Framework, com integração a um banco de dados MySQL para armazenar todo o fluxo de dados, utilizando também o padrão API Rest para a integração das tecnologias.

## Diagramas
### 4.1. Diagrama de Caso de Uso
![Caso de Uso](https://github.com/leandrogrego/ServiceAppWeb/blob/main/Diagrams/Caso_de_Uso.ucd.jpg?raw=true)
 
### 4.2. Diagrama de Classe
![Classes](https://github.com/leandrogrego/ServiceAppWeb/blob/main/Diagrams/Models.cld.jpg?raw=true)

### 4.3. Diagrama de Atividade
![Atividades](https://github.com/leandrogrego/ServiceAppWeb/blob/main/Diagrams/Atividade.acd.jpg?raw=true)


