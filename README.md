# ScreenMatch - Java com API e listas de dados

Projeto Java desenvolvido durante os estudos da formacao Java da Alura. O sistema simula uma aplicacao de catalogo de filmes e series, trabalhando com orientacao a objetos, consumo de API externa, conversao de JSON e manipulacao de listas de dados.

## Sobre o projeto

O ScreenMatch permite cadastrar e manipular titulos como filmes, series e episodios. Alem dos exemplos com objetos criados manualmente, o projeto possui uma versao que busca informacoes de filmes na API da OMDb, transforma os dados recebidos em objetos Java e armazena os resultados em uma lista.

Ao final da busca, os titulos encontrados sao exportados para um arquivo `filmes.json`.

## Funcionalidades

- Cadastro de filmes, series e episodios por meio de classes Java.
- Avaliacao de titulos e calculo de media.
- Calculo de tempo total dos titulos.
- Filtro de recomendacao com base na classificacao.
- Busca de filmes em uma API externa.
- Conversao de resposta JSON para objetos Java usando Gson.
- Armazenamento dos titulos pesquisados em uma lista.
- Ordenacao de listas por nome e por ano de lancamento.
- Tratamento de erros durante a conversao dos dados da API.
- Gravacao dos dados pesquisados em arquivo JSON.

## Tecnologias utilizadas

- Java
- API HTTP Client do Java
- OMDb API
- Gson
- ArrayList
- LinkedList
- Collections
- Comparator
- Programacao orientada a objetos

## Uso de API

A classe `PrincipalComBusca` faz a integracao com a OMDb API. O usuario digita o nome de um filme, e o sistema monta uma URL de busca:

```java
https://omdbapi.com/?t=NOME_DO_FILME&apikey=SUA_CHAVE
```

Em seguida, o sistema:

1. Envia a requisicao HTTP usando `HttpClient`.
2. Recebe a resposta da API em formato JSON.
3. Usa o Gson para converter o JSON em um objeto `TituloOmdb`.
4. Transforma os dados da API em um objeto da classe `Titulo`.
5. Adiciona o titulo convertido a uma lista.
6. Salva todos os titulos buscados no arquivo `filmes.json`.

## Uso de listas e colecoes

O projeto utiliza listas para armazenar e organizar dados em memoria.

Na classe `PrincipalComBusca`, os filmes pesquisados sao guardados em:

```java
List<Titulo> titulos = new ArrayList<>();
```

Na classe `PrincipalComListas`, o projeto demonstra:

- Criacao de uma `ArrayList` de titulos.
- Uso de polimorfismo ao armazenar filmes e series na mesma lista.
- Percurso da lista com `for`.
- Verificacao de tipo com `instanceof`.
- Criacao de uma `LinkedList` de artistas.
- Ordenacao alfabetica com `Collections.sort`.
- Ordenacao de titulos usando `Comparable`.
- Ordenacao por ano de lancamento com `Comparator`.

## Estrutura do projeto

```text
src/
  br/com/alura/screenmatch/
    calculos/
      CalculadoraDeTempo.java
      Classificavel.java
      FiltroRecomendacao.java
    excecao/
      ErroDeConversaoDeAnoException.java
    modelos/
      Episodio.java
      Filme.java
      Serie.java
      Titulo.java
      TituloOmdb.java
    principal/
      Principal.java
      PrincipalComBusca.java
      PrincipalComListas.java
```

## Principais classes

### `Titulo`

Classe base para representar um titulo do catalogo. Armazena nome, ano de lancamento, duracao, avaliacoes e implementa `Comparable` para permitir ordenacao por nome.

### `Filme`

Representa um filme e implementa a interface `Classificavel`, permitindo gerar uma classificacao para recomendacao.

### `Serie`

Representa uma serie com informacoes como temporadas, episodios por temporada e minutos por episodio.

### `Episodio`

Representa um episodio de serie e tambem pode ser classificado.

### `TituloOmdb`

Record usado para receber os dados vindos da OMDb API antes de serem convertidos para a classe `Titulo`.

### `PrincipalComBusca`

Classe principal responsavel por buscar filmes na API, converter o JSON recebido, adicionar os titulos a uma lista e gerar o arquivo `filmes.json`.

### `PrincipalComListas`

Classe usada para demonstrar o funcionamento de listas, ordenacao e colecoes no Java.

## Como executar

1. Abra o projeto em uma IDE Java, como IntelliJ IDEA ou Eclipse.
2. Adicione a biblioteca Gson ao projeto.
3. Execute uma das classes principais:

```text
br.com.alura.screenmatch.principal.Principal
br.com.alura.screenmatch.principal.PrincipalComListas
br.com.alura.screenmatch.principal.PrincipalComBusca
```

Para testar a busca com API, execute `PrincipalComBusca`, digite o nome de um filme e pressione Enter. Para encerrar, digite:

```text
sair
```

Depois da execucao, o arquivo `filmes.json` sera criado com os titulos pesquisados.

## Observacao sobre a chave da API

O projeto usa uma chave da OMDb API diretamente no codigo. Em um projeto real, o ideal e armazenar essa chave em uma variavel de ambiente ou arquivo de configuracao fora do versionamento, evitando expor credenciais no codigo-fonte.

## Conceitos praticados

- Classes, objetos, heranca e polimorfismo.
- Encapsulamento e sobrescrita de metodos.
- Interfaces.
- Records.
- Tratamento de excecoes.
- Consumo de API REST.
- Manipulacao de JSON.
- Listas e colecoes.
- Ordenacao de dados.
- Escrita de arquivos.

## Autor

Projeto desenvolvido como parte dos estudos de Java na Alura.
