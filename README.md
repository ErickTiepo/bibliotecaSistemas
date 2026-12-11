# Sistema de Controle de Oficina Mecânica

Sistema desktop desenvolvido em Java para a disciplina de **Programação de Computadores III** (IFPR Campus Palmas · Prof. João Victor Motta), utilizando arquitetura **MVC**, interface gráfica **Swing** (GUI Builder do NetBeans) e banco de dados **MySQL** com **JDBC** e padrão **DAO**.

---

## Tecnologias

- **Java** (JDK 25 no `pom.xml`) e **Apache Maven**
- **Java Swing** (NetBeans GUI Builder)
- **MySQL 8+** e driver **MySQL Connector/J** (`8.0.33`)
- **API Pública da Tabela FIPE** (consulta opcional de marcas e modelos)

> Caso utilize outra versão do Java (como JDK 17 ou 21), basta ajustar `<maven.compiler.release>` no `pom.xml` ou nas propriedades do projeto no NetBeans.

---

## Estrutura do Projeto (MVC e OO)

- **`application`**: classe `SistemaOficina`, ponto de entrada que abre a tela de login.
- **`model`**: classes `Pessoa` (abstrata), `Cliente`, `Mecanico`, `Veiculo` e `OrdemServico`, aplicando encapsulamento, herança e polimorfismo (`@Override` em `getDetalheTipo()` e `getResumo()`).
- **`view`**: telas Swing (`TelaLogin`, `TelaVeiculo`, `TelaPessoa` e `TelaOrdemServico`) sem acesso direto ao banco.
- **`controller`**: validações e regras de negócio (`LoginController`, `VeiculoController`, `PessoaController` e `OrdemServicoController`).
- **`persistence`**: conexão JDBC (`Conexao`), DAOs com `PreparedStatement` (`VeiculoDAO`, `PessoaDAO`, `OrdemServicoDAO`) e serviço FIPE (`FipeService`).

---

## Banco de Dados

O banco `oficina_db` possui 3 tabelas relacionadas por chaves estrangeiras (`pessoas`, `veiculos` e `ordens_servico`), armazenando clientes e mecânicos na mesma tabela diferenciados pela coluna `tipo`.

![Diagrama do Banco](docs/diagrama.png)

---

## Como Executar

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/ErickTiepo/2026-prog3-trabalho-OficinaMecanica](https://github.com/ErickTiepo/2026-prog3-trabalho-OficinaMecanica)".git"
   ```
2. **Crie o banco de dados:** abra o **MySQL Workbench** e execute o script `banco/oficina_db.sql`. Ele cria o banco `oficina_db`, as tabelas, o usuário exclusivo `oficina_user` (senha `oficina123`, já configurado em `Conexao.java`) e registros iniciais de teste.
3. **Abra e rode no NetBeans:** abra o projeto, aguarde o Maven baixar as dependências e pressione **`F6`**.
4. **Acesso ao sistema:** entre com usuário **`admin`** e senha **`123`**.

---

## Funcionalidades e Regras de Negócio

- **Veículos:** cadastro (manual ou via API FIPE), listagem, edição, busca por placa/modelo e exclusão.
- **Clientes e Mecânicos:** cadastro e listagem unificada exibindo endereço ou especialidade conforme o tipo.
- **Ordens de Serviço:** abertura e encerramento com atualização automática do status do veículo (`DISPONIVEL` / `OCUPADO`).
- **Validações:** bloqueio de OS em veículo ocupado, bloqueio de reencerramento, proteção contra exclusão de registros com OS vinculada e avisos claros para campos inválidos ou duplicados.

---

## Autor

- **Erick Fernando Tiepo do Amaral** — Bacharelado em Sistemas de Informação · IFPR Campus Palmas
