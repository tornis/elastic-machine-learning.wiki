### Instalando e Configurando o Elastic Stack

Este guia detalhado passa por todas as etapas necessárias para instalar o Elasticsearch em um sistema Debian ou Ubuntu como um nó único, configurando a heap para 8GB para melhor desempenho.

#### Pré-requisitos
- Sistema operacional baseado em Debian ou Ubuntu.
- Pelo menos 16GB de RAM recomendados para alocar 8GB à heap do Elasticsearch e o restante para o sistema e outros processos.

#### Passo 1: Baixar o Pacote DEB
Use o comando `wget` para baixar o pacote `.deb` do Elasticsearch. Certifique-se de substituir `8.x.x` pela versão mais recente disponível:
```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.x.x-amd64.deb
```

#### Passo 2: Instalar o Pacote DEB
Instale o Elasticsearch utilizando o `dpkg`:
```bash
sudo dpkg -i elasticsearch-8.x.x-amd64.deb
```

#### Passo 3: Configurar o Elasticsearch para Modo Single Node
Edite o arquivo de configuração `elasticsearch.yml` localizado em `/etc/elasticsearch/`:
```bash
sudo nano /etc/elasticsearch/elasticsearch.yml
```
Inclua ou atualize as seguintes configurações para operar em modo single node:
```yaml
cluster.name: cluster-ml
node.name: "node-ml"
network.host: 0.0.0.0
discovery.type: single-node
```

#### Passo 4: Configurar a Heap do Elasticsearch
Para configurar a heap do Elasticsearch para 8GB, edite o arquivo de configuração da JVM em `/etc/elasticsearch/jvm.options` ou crie um arquivo customizado `jvm.options.d/heap.options` para manter suas configurações separadas:
```bash
sudo nano /etc/elasticsearch/jvm.options.d/heap.options
```
Adicione as seguintes linhas ao arquivo:
```bash
-Xms8g
-Xmx8g
```
Isso define tanto o tamanho inicial (`Xms`) quanto o tamanho máximo (`Xmx`) da heap para 8GB.

#### Passo 5: Iniciar o Serviço Elasticsearch
Após configurar o arquivo, inicie o serviço Elasticsearch:
```bash
sudo systemctl daemon-reload
sudo systemctl start elasticsearch.service
sudo systemctl enable elasticsearch.service
```

#### Passo 6: Verificar a Instalação
Para verificar se o Elasticsearch está operando corretamente:
```bash
curl -X GET "localhost:9200/"
```
Você deve ver uma resposta do servidor indicando que o Elasticsearch está ativo e operando corretamente.
