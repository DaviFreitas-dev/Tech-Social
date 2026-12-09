# Tech Social — Oxente, deu erro?

Plataforma de serviços comunitários de informática, desenvolvida para a disciplina de Programação Orientada a Objetos (POO) do 3º ano do Ensino Médio Técnico em Informática — IFPB, Campus Guarabira.

O sistema conecta moradores que precisam de ajuda com informática a técnicos de manutenção e instrutores de inclusão digital. O protótipo funciona pelo terminal, usa apenas dados fictícios e armazena as informações em memória.

## Equipe

- Ana Clara Ferreira da Silva
- Davi de Freitas Soares
- Flávio Júnior Bernardo Sales
- Jardenilson Luis Lira
- Yasmim Lima Aguiar

## Requisitos

- JDK 11 ou superior

## Como compilar e executar

Na pasta onde estão os arquivos `.java`:

```bash
javac -encoding UTF-8 *.java
java SistemaTechSocial
```

No Windows, se os acentos aparecerem trocados:

```bash
java -Dfile.encoding=UTF-8 SistemaTechSocial
```

## Menu do sistema

| Opção | Função |
|-------|--------|
| 1 | Cadastrar solicitante |
| 2 | Cadastrar prestador (técnico de manutenção ou instrutor de inclusão digital) |
| 3 | Solicitar ajuda |
| 4 | Consultar solicitações |
| 5 | Realizar atendimento |
| 6 | Cancelar solicitação |
| 7 | Alterar dados |
| 8 | Histórico de atendimentos |
| 9 | Sair |

## Fluxo de um atendimento

1. O solicitante abre uma solicitação (opção 3). Ela nasce com status **ABERTA**.
2. Na opção 5, o prestador disponível da mesma categoria aceita a solicitação. Ela passa para **ACEITA**, e o prestador fica ocupado.
3. Na segunda vez que a opção 5 é usada para a mesma solicitação, o atendimento é executado e a solicitação passa para **CONCLUIDA**. O prestador volta a ficar disponível.

Solicitações concluídas ou canceladas não mudam mais de status.

## Estrutura do código

| Arquivo | Responsabilidade |
|---------|------------------|
| `Pessoa.java` | Classe abstrata com nome, CPF e telefone, validados |
| `Solicitante.java` | Quem pede ajuda; cria solicitações |
| `Prestador.java` | Classe abstrata de quem atende; define `realizarAtendimento()` |
| `TecnicoManutencao.java` | Tipo de prestador: manutenção de computadores |
| `InstrutorInclusaoDigital.java` | Tipo de prestador: aulas de inclusão digital, por nível |
| `Solicitacao.java` | Pedido de ajuda, com ciclo de vida controlado |
| `StatusSolicitacao.java` | Enum com os estados e as regras de transição |
| `Atendimento.java` | Registro de um atendimento realizado |
| `Repositorio.java` | Armazenamento em memória e buscas |
| `SistemaTechSocial.java` | Método `main`, menu principal e integração das classes |

## Conceitos de POO aplicados

- **Abstração:** `Pessoa` e `Prestador` são classes abstratas.
- **Encapsulamento:** atributos privados, com alteração por métodos que validam os dados. O status só muda por `aceitar()`, `concluir()` e `cancelar()`.
- **Herança:** `Solicitante` e `Prestador` herdam de `Pessoa`; `TecnicoManutencao` e `InstrutorInclusaoDigital` herdam de `Prestador`.
- **Polimorfismo:** `realizarAtendimento()` é executado de formas diferentes por cada tipo de prestador.
- **Associação:** solicitações pertencem a solicitantes, e atendimentos ligam solicitações a prestadores.

## Limitações

- Os dados ficam apenas na memória e são perdidos ao encerrar o programa.
- A interface é de texto.
- Não há cadastro de equipamentos nesta versão.

## Dados de teste

Use sempre dados fictícios. Não cadastre senhas, dados bancários ou informações pessoais desnecessárias.
