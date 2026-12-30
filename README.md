# Sistema de Funcionários Universitários

Este projeto Java foi desenvolvido para praticar Programação Orientada a Objetos em um modelo de universidade. Ele representa instituições, departamentos e diferentes categorias de funcionários, com cálculo de salários e consultas organizadas.

## Modelo do sistema

A hierarquia identificada no código é:

- `Funcionario`: classe abstrata com dados e comportamentos comuns;
- `Tecnico`: funcionário técnico com área de atuação;
- `Docente`: classe abstrata para docentes;
- `Efetivo`: docente efetivo;
- `Substituto`: docente substituto;
- `Departamento`: mantém até cinco funcionários e calcula o gasto total;
- `Universidade`: mantém até cinco departamentos e permite resumos e consultas por faixa de gasto;
- `Database`: contém dados utilizados pelo sistema;
- `Controlador`: concentra o fluxo de controle identificado pelo projeto.

## Tecnologias

- Java;
- Maven;
- Apache NetBeans, indicado pelos comentários gerados pelo IDE;
- compilador configurado para Java 24 no `pom.xml`.

## Estrutura

```text
TrabalhoPOO/
├── pom.xml
└── src/main/java/
    ├── Controlador/
    ├── DataBase/
    ├── Sistema/
    └── UI/
```

## Compilação e execução

Instale um JDK compatível com a versão configurada pelo projeto e o Maven:

```bash
java -version
mvn -version
```

Na pasta que contém `pom.xml`:

```bash
cd TrabalhoPOO
mvn compile
mvn exec:java
```

A classe principal indicada no manifesto Maven é `nathannicolaslucas.trabalhopoo.TrabalhoPOO`, mas não foi encontrada uma classe Java correspondente no diretório atual. Portanto, a execução pode exigir ajuste da configuração `exec.mainClass` ou criação do ponto de entrada do projeto.
