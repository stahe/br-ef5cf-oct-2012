# Migração do NHibernate para o Entity Framework 5 (outubro de 2012)

Este documento ilustra uma **arquitetura de aplicativo ASP.NET flexível e escalável**
e mostra como o ORM **NHibernate** pode ser substituído pelo **Entity Framework 5**
sem alterar a camada de aplicativo.

📄 O site correspondente pode ser encontrado no URL: https://stahe.github.io/br-ef5cf-oct-2012/

---

## Contexto

O **Entity Framework** é um ORM (Mapeador Objeto-Relacional) desenvolvido originalmente pela Microsoft
e que é de código aberto desde julho de 2012.

Neste curso de ASP.NET, este documento se baseia em uma arquitetura em camadas,
o que permite que tecnologias (ORM, DBMS) sejam adaptadas sem afetar a aplicação.

---

## Arquitetura geral

O diagrama abaixo mostra as arquiteturas utilizadas na aplicação:

![Arquitetura ASP.NET com NHibernate e Spring.NET](https://stahe.github.io/ef5cf-oct-2012/images/10000000000007D200000183315F4E40.png)

![Arquitetura ASP.NET com Entity Framework 5 e Spring.NET](https://stahe.github.io/ef5cf-oct-2012/images/10000000000007D7000001825B1CF7DD.png)

### Descrição das camadas

- **Aplicativo ASP.NET**  
  Camada de apresentação e lógica de aplicação.

- **DAO (Data Access Objects)**  
  Interface de acesso a dados utilizada pelo aplicativo.

- **ORM (NHibernate / Entity Framework)**  
  Responsável pela geração de SQL e pela comunicação com o ADO.NET.

- **ADO.NET**  
  Ligação ao DBMS.

- **DBMS**  
  Sistema de gerenciamento de banco de dados.

- **Spring.NET**  
  Responsável pela integração das camadas e pela injeção de dependências.

---

## Por que usar um ORM?

Ao conectar a camada DAO diretamente ao ADO.NET, a aplicação fica dependente do SGBD:

- diferenças nos tipos de dados;
- estratégias para a geração de chaves primárias;
- SQL proprietário;
- bibliotecas específicas do SGBD.

Com um ORM, a troca de SGBD resume-se, na prática, a **alterar a configuração**
do ORM. A camada DAO permanece inalterada.

---

## Papel do Spring.NET

O Spring.NET permite:

- que a aplicação ASP.NET obtenha uma referência à camada DAO;
- criar essa camada com base em um arquivo de configuração;
- substituir uma implementação DAO por outra **sem alterar o código**,
  desde que a interface permaneça idêntica.

---

## Objetivo do documento

Demonstrar concretamente que a arquitetura:

- **é resistente a alterações no DBMS**;
- **é resistente a alterações no ORM**;
- permite **substituir o NHibernate pelo Entity Framework 5**
  sem alterar a camada de aplicação do ASP.NET.

---

## Abordagem adotada

A migração ocorre em várias etapas:

1. Exploração do **Entity Framework 5** com diversos DBMS;
2. Construção de uma nova camada de dados (**DAO2**);
3. Integração da aplicação ASP.NET existente a essa nova camada DAO.

---

## Público-alvo

- Desenvolvedores ASP.NET
- Estudantes e professores da área de arquitetura de software
- Qualquer pessoa interessada em arquiteturas desacopladas e escaláveis

---

## Licença e uso

Documento educacional destinado ao ensino e à demonstração
de arquiteturas de aplicativos escaláveis.
