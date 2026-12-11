# Sistema de Controle de Oficina Mecânica

Sistema desktop desenvolvido em Java para a disciplina de **Programação de Computadores III** (IFPR Campus Palmas · Prof. João Victor Motta). O projeto aplica orientação a objetos, arquitetura **MVC**, interface gráfica **Swing** (construída no GUI Builder do NetBeans) e persistência em **MySQL** utilizando **JDBC** e o padrão **DAO**.

---

## Tecnologias e Requisitos

- **Linguagem:** Java (**JDK 25** configurado no `pom.xml`)
- **Gerenciador de Dependências:** Apache Maven
- **IDE:** Apache NetBeans (GUI Builder / Swing e `AbsoluteLayout`)
- **Banco de Dados:** MySQL 8+ e MySQL Workbench
- **Driver JDBC:** `mysql-connector-j` (versão `8.0.33`, baixado automaticamente pelo Maven)
- **Integração Externa:** API Pública da Tabela FIPE (`parallelum.com.br/fipe/api/v1`)

> **Nota sobre a versão do Java:** O projeto foi compilado com `<maven.compiler.release>25</maven.compiler.release>` no arquivo `pom.xml`. Caso o ambiente de execução utilize outra versão (como JDK 17 ou JDK 21), basta alterar esse valor no `pom.xml` ou nas propriedades do projeto no NetBeans (*Properties → Build → Compile*).

---

## Arquitetura e Conceitos Aplicados

### Organização em MVC
- **`application`**: contém a classe `SistemaOficina`, ponto de entrada que inicializa o sistema pela tela de login.
- **`model`**: classes de domínio (`Pessoa`, `Cliente`, `Mecanico`, `Veiculo` e `OrdemServico`) com atributos privados, construtores e métodos getters/setters.
- **`view`**: interfaces gráficas Swing (`TelaLogin`, `TelaVeiculo`, `TelaPessoa` e `TelaOrdemServico`) sem acesso direto ao banco de dados.
- **`controller`**: camada intermediária (`LoginController`, `VeiculoController`, `PessoaController` e `OrdemServicoController`) responsável pelas validações, regras de negócio e tratamento de exceções.
- **`persistence`**: conexão JDBC (`Conexao`), classes DAO com `PreparedStatement` (`VeiculoDAO`, `PessoaDAO`, `OrdemServicoDAO`) e consulta HTTP à API FIPE (`FipeService`).

### Orientação a Objetos
- **Herança:** a superclasse abstrata `Pessoa` concentra os atributos comuns (`id`, `nome`, `cpf`, `telefone`) e é estendida pelas subclasses `Cliente` (`endereco`) e `Mecanico` (`especialidade`).
- **Polimorfismo:** sobrescrita dos métodos `getDetalheTipo()` e `getResumo()` com `@Override` nas subclasses, permitindo listar clientes e mecânicos juntos na mesma tabela exibindo o dado específico de cada tipo.

---

## Banco de Dados

O banco `oficina_db` possui 3 tabelas relacionadas por chaves estrangeiras (`pessoas`, `veiculos` e `ordens_servico`), armazenando a hierarquia de pessoas em uma tabela única diferenciada pela coluna `tipo` (`CLIENTE` ou `MECANICO`).

### Diagrama Relacional

![Diagrama do Banco](docs/diagrama.png)

### Configuração no MySQL Workbench

1. Abra o **MySQL Workbench** e conecte-se ao seu servidor local.
2. Abra e execute todo o script localizado em `banco/oficina_db.sql`.
3. O script cria automaticamente:
   - O banco de dados `oficina_db` e as 3 tabelas com chaves estrangeiras;
   - O usuário dedicado do projeto (`oficina_user` com senha `oficina123`) e suas permissões em `oficina_db`;
   - Registros iniciais de teste (1 cliente, 1 mecânico e 2 veículos disponíveis).

> **Credenciais de conexão:** A classe `src/main/java/persistence/Conexao.java` já está configurada para conectar com o usuário `oficina_user` e senha `oficina123` criados pelo script SQL, sem expor senhas pessoais. Caso deseje usar outro usuário local, ajuste as credenciais nesse arquivo.

---

## Como Clonar e Executar o Projeto

1. **Clone o repositório:**
   ```bash
git clone https://github.com/ErickTiepo/2026-prog3-trabalho-OficinaMecanica.git
Prepare o banco de dados: execute o arquivo banco/oficina_db.sql no MySQL Workbench conforme descrito acima.

Abra no NetBeans: vá em File → Open Project... e selecione a pasta clonada (2026-prog3-trabalho-OficinaMecanica).

Baixe as dependências: aguarde o Maven baixar automaticamente o mysql-connector-j e o AbsoluteLayout (ou clique com o botão direito no projeto → Build with Dependencies).

Execute o sistema: pressione F6 (ou execute a classe application.SistemaOficina).

Guia de Uso do Sistema
1. Tela de Login
Ao iniciar, o sistema exibe a janela de autenticação centralizada.

Credenciais padrão de acesso:

Usuário: admin

Senha: 123

Campos vazios ou credenciais inválidas são bloqueados com aviso na tela.

2. Cadastro de Veículos (TelaVeiculo)
Cadastrar: preencha Placa, Marca, Modelo e Ano e clique em Salvar. O veículo é cadastrado com status DISPONIVEL.

Consulta FIPE (opcional): selecione uma opção em Marca (FIPE) e Modelo (FIPE) para preencher marca e modelo automaticamente (caso esteja sem acesso à internet, o cadastro manual funciona normalmente).

Editar e Excluir: clique em uma linha da tabela para carregar os dados nos campos; altere o que desejar e clique em Editar, ou clique em Excluir para remover.

Pesquisar: informe parte da placa ou do modelo no campo Pesquisar e clique em Buscar.

Navegação: utilize o menu superior Navegar para alternar entre Clientes e Mecânicos e Ordens de Serviço.

3. Cadastro de Clientes e Mecânicos (TelaPessoa)
Selecione o Tipo (CLIENTE ou MECANICO): o formulário adapta o último campo entre Endereço e Especialidade.

Preencha Nome, CPF, Telefone e o campo específico, depois clique em Salvar.

A tabela exibe todos os cadastros unificados, mostrando na última coluna o endereço (clientes) ou a especialidade (mecânicos).

Permite editar, excluir e pesquisar por nome ou CPF.

4. Ordens de Serviço (TelaOrdemServico)
Abrir OS: selecione um Veículo disponível, um Cliente, um Mecânico, descreva o Problema e clique em Abrir OS. A ordem é registrada com a data atual e status ABERTA, e o veículo passa automaticamente para OCUPADO.

Encerrar OS: selecione uma ordem aberta na tabela e clique em Encerrar OS. O sistema registra a data de fechamento, altera o status da OS para ENCERRADA e libera o veículo novamente como DISPONIVEL.

Pesquisar: filtra as ordens de serviço pela placa do veículo ou pelo nome do cliente.

Regras de Negócio e Validações Implementadas
Bloqueio de veículo ocupado: impede abrir uma nova ordem de serviço para um veículo que já está em atendimento (OCUPADO).

Bloqueio de reencerramento: impede encerrar uma ordem de serviço que já esteja com status ENCERRADA.

Integridade do histórico: veículos, clientes ou mecânicos vinculados a alguma ordem de serviço (aberta ou encerrada) não podem ser excluídos, preservando o histórico de atendimentos.

Validação de entrada: bloqueia campos obrigatórios vazios, ano não numérico, placas acima de 8 caracteres e duplicidade de placa ou CPF, exibindo mensagens claras sem erros técnicos na tela.

Autor
Erick Fernando Tiepo do Amaral — Bacharelado em Sistemas de Informação · IFPR Campus Palmas
