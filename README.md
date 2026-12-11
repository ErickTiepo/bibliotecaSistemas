# Sistema de Controle de Oficina Mecânica

Projeto desenvolvido para a disciplina de Programação de Computadores III, do curso de Bacharelado em Sistemas de Informação do IFPR - Campus Palmas, sob orientação do professor João Victor Motta.

O sistema foi desenvolvido em Java para auxiliar no gerenciamento de uma oficina mecânica, permitindo o cadastro de clientes, mecânicos, veículos e ordens de serviço.

## Tecnologias utilizadas

- Java JDK 25
- Maven
- Java Swing
- MySQL 8+
- JDBC
- MySQL Connector/J 8.0.33
- API FIPE (consulta de veículos)

## Arquitetura

O projeto utiliza o padrão MVC (Model-View-Controller), com separação entre as telas, regras de negócio e acesso ao banco de dados.

- **Model:** classes `Pessoa`, `Cliente`, `Mecanico`, `Veiculo` e `OrdemServico`.
- **View:** telas desenvolvidas com Java Swing e NetBeans GUI Builder.
- **Controller:** responsável pelas validações e regras do sistema.
- **Persistence:** conexão JDBC e classes DAO responsáveis pelas operações no banco de dados.

## Banco de dados

O banco utilizado é o `oficina_db`, composto pelas tabelas:

- **pessoas:** armazena clientes e mecânicos, diferenciados pela coluna `tipo`.
- **veiculos:** armazena os veículos cadastrados.
- **ordens_servico:** armazena as ordens de serviço.

O script de criação do banco está disponível na pasta `banco`.

![Diagrama do Banco](docs/diagrama.png)

## Funcionalidades

- Cadastro, consulta, edição e exclusão de clientes.
- Cadastro, consulta, edição e exclusão de mecânicos.
- Cadastro e gerenciamento de veículos.
- Consulta de veículos pela API FIPE.
- Abertura e gerenciamento de ordens de serviço.
- Atualização do status dos veículos.
- Validações nos cadastros e operações do sistema.

## Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/ErickTiepo/2026-prog3-trabalho-OficinaMecanica.git
   ```

2. Abra o MySQL Workbench e execute o script `banco/oficina_db.sql`.

3. Abra o projeto no NetBeans.

4. Execute a aplicação pressionando `F6`.

## Acesso ao sistema

- **Usuário:** `admin`
- **Senha:** `123`

As credenciais são utilizadas apenas para demonstração e desenvolvimento do projeto.

## Autor

Erick Fernando Tiepo do Amaral

Bacharelado em Sistemas de Informação  
Instituto Federal do Paraná - Campus Palmas
