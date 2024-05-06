### Entendendo o Query DSL: Consultas e Agregações no Elasticsearch

O Query DSL (Domain Specific Language) do Elasticsearch é uma linguagem de consulta poderosa e flexível, projetada para detalhar precisamente como os dados devem ser buscados ou agregados do índice do Elasticsearch. Ele suporta uma variedade de consultas, desde simples buscas de texto até complexas consultas e agregações estatísticas.

#### O que é Query DSL?

Query DSL é uma linguagem baseada em JSON que permite aos usuários definir consultas complexas para o Elasticsearch que podem incluir filtros condicionais, buscas textuais, agregações e cálculos estatísticos. Essa linguagem é especialmente útil para explorar grandes conjuntos de dados e extrair insights significativos através de métodos estatísticos e análise de padrões.

#### Como Utilizar Query DSL?

Query DSL é utilizada dentro do corpo de uma requisição HTTP enviada ao Elasticsearch. Aqui estão os passos básicos para usar o Query DSL:

1. **Definir o Endpoint e o Método HTTP**: Geralmente, as consultas são feitas via `GET` ou `POST` para o endpoint `/_search` de um índice específico.
2. **Escrever a Consulta em JSON**: A consulta em si é escrita em JSON no corpo da requisição, especificando tipos de consulta, filtros e agregações.

#### Recursos para Consultas com Foco em Estatísticas

O Query DSL oferece vários recursos para realizar análises estatísticas, incluindo:

- **Agregações de Termos**: Para calcular a frequência de valores distintos.
- **Agregações Métricas**: Como `min`, `max`, `sum`, e `avg` para calcular estatísticas descritivas.
- **Agregações de Histograma**: Para criar uma distribuição de dados em bins especificados.
- **Agregações de Intervalo**: Para agregar dados em intervalos específicos.

#### Exemplos de Consultas e Agregações

##### 1. Consulta Simples: Buscar por Termo
```json
GET /meu_indice/_search
{
  "query": {
    "term": {
      "campo": "valor"
    }
  }
}
```
Este exemplo realiza uma busca por documentos que contêm um termo exato em um campo específico.

##### 2. Agregação de Termos
```json
POST /meu_indice/_search
{
  "size": 0,
  "aggs": {
    "tags_populares": {
      "terms": {
        "field": "tags"
      }
    }
  }
}
```
Este exemplo conta a frequência de cada tag única nos documentos do índice.

##### 3. Agregação de Média
```json
POST /meu_indice/_search
{
  "size": 0,
  "aggs": {
    "preco_medio": {
      "avg": {
        "field": "preco"
      }
    }
  }
}
```
Este exemplo calcula o preço médio dos itens em um índice.

##### 4. Agregação de Histograma
```json
POST /meu_indice/_search
{
  "size": 0,
  "aggs": {
    "distribuicao_idade": {
      "histogram": {
        "field": "idade",
        "interval": 10
      }
    }
  }
}
```
Este exemplo cria uma distribuição de idade dos documentos, agrupando as idades em intervalos de 10 anos.

Esses exemplos demonstram como o Query DSL pode ser usado para realizar consultas básicas e análises estatísticas. A flexibilidade do Query DSL permite aos usuários ajustar precisamente as consultas para atender às necessidades específicas de análise e relatório.

Para explorar mais sobre o Query DSL e suas capacidades, consulte a [documentação oficial do Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html).


### Importando Dados de Exemplo no Kibana

Kibana oferece uma ferramenta intuitiva para importar dados diretamente através de arquivos, facilitando a visualização e análise de dados sem complexas configurações de ingestão. Vamos detalhar como importar um conjunto de dados de exemplo, especificamente dados sobre preços de carros no Brasil, disponíveis em um arquivo ZIP hospedado no GitHub.

#### Pré-requisitos
- Uma instalação funcional do Kibana e do Elasticsearch.
- Acesso à internet para baixar o arquivo de dados.

#### Passo 1: Baixar o Conjunto de Dados
Primeiramente, baixe o arquivo ZIP contendo os dados de exemplo do seguinte link: 
[brazil_car_price.zip](https://github.com/tornis/elastic-machine-learning/raw/main/brazil_car_price.zip). 
Este arquivo contém dados que serão usados para importação no Kibana.

#### Passo 2: Acessar o Kibana
Abra o Kibana acessando a URL correspondente, geralmente `http://localhost:5601`, e navegue até a página inicial.

#### Passo 3: Navegar até a Seção de Importação de Arquivos
No Kibana, encontre a opção "File", que pode ser localizada na página inicial ou no menu lateral, sob "Analytics" > "Machine Learning" > ". Dentro desta seção "Data Visualizer" > "File" > "Visualize data from a file" , escolha a opção "Upload file" (Carregar arquivo).

![image](https://github.com/tornis/elastic-machine-learning/assets/1698811/1e774096-c0d6-4211-9aae-49a09ab0d26a)

![image](https://github.com/tornis/elastic-machine-learning/assets/1698811/1739a650-845a-420f-a28e-068885495324)

![image](https://github.com/tornis/elastic-machine-learning/assets/1698811/44dc46d4-4701-4ff0-880a-a8cf9c823bdd)


#### Passo 4: Carregar o Arquivo de Dados
1. Descompacte o arquivo `brazil_car_price.zip` para extrair o arquivo CSV contido dentro dele.
2. No Kibana, na tela de "Upload file", clique em "Select a file" (Selecionar um arquivo) e navegue até o local onde o arquivo CSV foi descompactado.
3. Selecione o arquivo CSV para ser carregado.

#### Passo 5: Configurar o Índice
Após carregar o arquivo, o Kibana exibirá uma pré-visualização dos dados apresentando algumas visões estáticas de de distribuição dos dados. Neste ponto, você pode:
- Mudar o layout dos campos e renomea-los   
- Ajustar delimitadores/separadores de campos
- Visualizar estatística dos campos e sua distribuição 

![image](https://github.com/tornis/elastic-machine-learning/assets/1698811/207ac743-cb61-4949-bf64-2e6e57d25ba8)

#### Passo 6: Importar os Dados
Com as configurações revisadas e ajustadas conforme necessário, clique em "Import" (Importar) para iniciar o processo de ingestão dos dados no Elasticsearch. O Kibana processará o arquivo e carregará os dados no índice especificado. Neste ponto, você pode:
- Definir o nome do índice onde os dados serão armazenados.
- Configurar as propriedades do campo, como tipo de dado e se o campo deve ser indexado como uma faceta de busca. 

Vamos colocar o nome do índice como: "brazil-car-price" e clicar em importar 

![image](https://github.com/tornis/elastic-machine-learning/assets/1698811/4fd03c9c-fc12-46d6-9b62-fd627acca9fd)

#### Passo 7: Explorar os Dados
Após a importação ser concluída, você pode começar a explorar os dados usando as ferramentas de visualização do Kibana. Navegue até "Discover" para visualizar e fazer buscas nos dados importados, ou use "Dashboard" para criar visualizações interativas e dashboards.

Este passo a passo oferece uma maneira simples e eficiente de começar a analisar conjuntos de dados sem a necessidade de complexas configurações de ingestão de dados, permitindo aos usuários focar mais na análise e menos na preparação dos dados.

![image](https://github.com/tornis/elastic-machine-learning/assets/1698811/6b775d5f-4033-405b-b88d-0b3f06b59209)

