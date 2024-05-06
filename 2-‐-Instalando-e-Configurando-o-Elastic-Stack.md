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
Após instalar o Elasticsearch a seguinte tela será exibida: 

``` 
--------------------------- Security autoconfiguration information ------------------------------

Authentication and authorization are enabled.
TLS for the transport and HTTP layers is enabled and configured.

The generated password for the elastic built-in superuser is : gCfDCXNo=gAQF12Nto2I

If this node should join an existing cluster, you can reconfigure this with
'/usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token <token-here>'
after creating an enrollment token on your existing cluster.

You can complete the following actions at any time:

Reset the password of the elastic built-in superuser with
'/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic'.

Generate an enrollment token for Kibana instances with
 '/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana'.

Generate an enrollment token for Elasticsearch nodes with
'/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s node'.
```
Anote a senha do usuário Elastic que é exibida. Caso deseje troca-la basta seguir os passo acima.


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


### Instalando e Configurando o Kibana

Kibana é uma plataforma de visualização de dados para Elasticsearch, oferecendo uma interface gráfica para analisar e visualizar seus dados indexados no Elasticsearch. Este guia detalha a instalação do Kibana em sistemas que utilizam pacotes `.deb` (como Debian ou Ubuntu) e sua integração com o Elasticsearch.

#### Pré-requisitos
- Um nó de Elasticsearch já instalado e funcionando.
- Sistema operacional baseado em Debian ou Ubuntu.

#### Passo 1: Baixar o Pacote DEB do Kibana
Primeiro, baixe o pacote `.deb` do Kibana do site oficial. Substitua `8.x.x` pela versão mais recente:
```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-8.x.x-amd64.deb
```

#### Passo 2: Instalar o Pacote DEB
Depois de baixar o pacote, instale o Kibana usando o `dpkg`:
```bash
sudo dpkg -i kibana-8.x.x-amd64.deb
```

#### Passo 3: Configurar Kibana
Configure o Kibana para se conectar ao seu nó Elasticsearch. Edite o arquivo de configuração `kibana.yml` encontrado em `/etc/kibana/`:
```bash
sudo nano /etc/kibana/kibana.yml
```
Adicione ou modifique as seguintes linhas para especificar o endereço do seu servidor Elasticsearch:
```yaml
server.port: 5601
server.host: "0.0.0.0"
elasticsearch.hosts: ["https://localhost:9200"]
```
Aqui, `server.port` e `server.host` definem em que porta e endereço o Kibana vai rodar (ajuste conforme necessário), e `elasticsearch.hosts` deve apontar para a URL do seu servidor Elasticsearch.

#### Passo 4: Habilitar e Iniciar o Serviço do Kibana
Para que o Kibana inicie automaticamente na inicialização do sistema, habilite e inicie o serviço:
```bash
sudo systemctl enable kibana.service
sudo systemctl start kibana.service
```

#### Passo 5: Verificar a Instalação
Para verificar se o Kibana está operacional, abra um navegador e acesse `http://localhost:5601`. Substitua "localhost" pelo endereço IP da máquina se você estiver acessando de um computador diferente.

#### Passo 6: Segurança (Opcional)
Considere configurar recursos de segurança adicionais, como autenticação e criptografia SSL/TLS, para proteger o acesso ao Kibana. Essas configurações podem ser adicionadas ao `kibana.yml`:
```yaml
server.ssl.enabled: true
server.ssl.certificate: /path/to/your/cert.pem
server.ssl.key: /path/to/your/cert.key
```
Esse passo é opcional, mas altamente recomendado para ambientes de produção.

Este guia passo a passo cobre a instalação e configuração básica do Kibana para funcionar juntamente com o Elasticsearch. Para configurações mais avançadas e informações detalhadas, consulte a [documentação oficial do Kibana](https://www.elastic.co/guide/en/kibana/current/deb.html).
