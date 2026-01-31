🚀 Star Wars API Platform - Google Cloud Functions
Uma plataforma serverless para fãs de Star Wars construída com Python no Google Cloud Platform, utilizando Cloud Functions, Apigee/API Gateway, Firestore e a SWAPI (Star Wars API).

📋 Índice
Visão Geral

Arquitetura

Pré-requisitos

Configuração Inicial

Execução Local

Testes

Deploy no GCP

Uso da API

Endpoints

Exemplos de Uso

Monitoramento

Solução de Problemas

Estrutura do Projeto

🌟 Visão Geral
Esta plataforma oferece uma API completa para explorar o universo Star Wars, com recursos avançados como:

Consulta de filmes, personagens, planetas e naves espaciais

Sistema de busca unificada com scoring

Gerenciamento de favoritos por usuário

Cache inteligente com Firestore

Filtros, ordenação e paginação

Autenticação via API Key

🏗️ Arquitetura
text
                    [Cliente Web/Mobile]
                            |
                            | HTTPS (API Key)
                            v
                    [Google Cloud Apigee]
                 (Gateway API & Segurança)
                            |
             -------------------------------
             |              |              |
        [Cloud Function:  [Cloud Function:  [Cloud Function:
          Filmes]          Personagens]     Busca/Cache]
             |              |              |
    [SWAPI]<-+    [SWAPI]<-+    [Firestore]<-+->[SWAPI]
⚙️ Pré-requisitos
Python 3.11+

Google Cloud SDK (gcloud)

Conta no Google Cloud Platform

Git

🛠️ Configuração Inicial
1. Clone o repositório
bash
git clone https://github.com/seu-usuario/star-wars-platform.git
cd star-wars-platform
2. Configure o ambiente Python
bash
# Crie um ambiente virtual
python -m venv venv

# Ative o ambiente virtual
# Linux/Mac:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Instale as dependências
pip install -r requirements.txt
3. Configure as variáveis de ambiente
bash
# Crie o arquivo de configuração
cp .env.example.yaml .env.yaml

# Edite com suas configurações
nano .env.yaml
Conteúdo de .env.yaml:

yaml
ENVIRONMENT: development
SWAPI_BASE_URL: https://swapi.py4e.com/api/
CACHE_TTL_MINUTES: 30
MAX_PER_PAGE: 50
API_KEYS: '["sua-chave-api-teste"]'
ENABLE_CACHE: true
LOG_LEVEL: INFO
GOOGLE_CLOUD_PROJECT: seu-projeto-id
🖥️ Execução Local
Método 1: Usando o script de execução
bash
# Execute o servidor local na porta 8080
python run_local.py
Método 2: Usando Functions Framework
bash
# Instale o Functions Framework
pip install functions-framework

# Execute a função localmente
functions-framework --target=star_wars_api --port=8080 --debug
Método 3: Com Flask diretamente
bash
# Execute o servidor Flask
python -m flask --app main run --port=8080 --debug
Verifique se está funcionando
bash
# Teste o health check
curl http://localhost:8080/health

# Teste a API (use a chave do .env.yaml)
curl -H "X-API-Key: sua-chave-api-teste" http://localhost:8080/films
🧪 Testes
Executar todos os testes
bash
# Execute os testes unitários
python -m pytest tests/ -v

# Com cobertura de código
python -m pytest tests/ -v --cov=src --cov=functions --cov-report=html

# Testes específicos
python -m pytest tests/test_films.py -v
python -m pytest tests/test_characters.py -v
python -m pytest tests/test_search.py -v
Teste de integração local
bash
# Execute o script completo de testes
python test_api_local.py
Teste manual com curl
bash
# Health check
curl http://localhost:8080/health

# Listar filmes
curl -H "X-API-Key: sua-chave-api-teste" http://localhost:8080/films

# Buscar personagens
curl -H "X-API-Key: sua-chave-api-teste" "http://localhost:8080/characters?gender=male&per_page=3"

# Busca unificada
curl -H "X-API-Key: sua-chave-api-teste" "http://localhost:8080/search?q=skywalker"
☁️ Deploy no GCP
1. Configure o Google Cloud SDK
bash
# Autentique no GCP
gcloud auth login

# Configure o projeto
gcloud config set project SEU-PROJETO-ID

# Habilite as APIs necessárias
gcloud services enable cloudfunctions.googleapis.com
gcloud services enable firestore.googleapis.com
gcloud services enable apigee.googleapis.com
gcloud services enable cloudbuild.googleapis.com
2. Crie o banco Firestore
bash
# Crie o banco de dados Firestore (modo Nativo)
gcloud firestore databases create --region=us-central1
3. Deploy da Cloud Function
bash
# Execute o script de deploy
chmod +x deploy.sh
./deploy.sh

# Ou manualmente:
gcloud functions deploy star-wars-api \
    --region=us-central1 \
    --runtime=python311 \
    --entry-point=star_wars_api \
    --source=. \
    --trigger-http \
    --allow-unauthenticated \
    --memory=256MB \
    --timeout=60s \
    --max-instances=10 \
    --env-vars-file=.env.yaml
4. Configure o Apigee (API Gateway)
bash
# Crie uma organização Apigee (se ainda não tiver)
gcloud apigee organizations create --project=SEU-PROJETO-ID

# Crie um ambiente
gcloud apigee environments create test --organization=SEU-ORGANIZACAO

# Siga a documentação do Apigee para criar o proxy de API
# https://cloud.google.com/apigee/docs
5. Após o deploy, obtenha a URL da função
bash
gcloud functions describe star-wars-api --region=us-central1 --format="value(httpsTrigger.url)"
📡 Uso da API
Autenticação
Todas as requisições (exceto /health) requerem uma API Key:

http
X-API-Key: sua-chave-api
Para endpoints de favoritos, também é necessário:

http
X-User-ID: id-do-usuario
Headers comuns
http
Content-Type: application/json
X-API-Key: sua-chave-api
X-User-ID: usuario-123 (para favoritos)
Accept: application/json
🚀 Endpoints
📍 Endpoints Principais
Método	Endpoint	Descrição
GET	/health	Health check da API
GET	/films	Lista filmes com filtros
GET	/characters	Lista personagens com filtros
GET	/planets	Lista planetas com filtros
GET	/starships	Lista naves espaciais com filtros
GET	/search	Busca unificada em todos os recursos
GET	/favorites	Lista favoritos do usuário
POST	/favorites	Adiciona favorito
DELETE	/favorites	Remove favorito
🎯 Parâmetros de Query Comuns
page: Número da página (padrão: 1)

per_page: Itens por página (máximo: 50)

sort: Campo para ordenar

order: asc ou desc

expand: Expandir relações (ex: characters,planets)

📖 Exemplos de Uso
1. Listar filmes com paginação
bash
curl -H "X-API-Key: sua-chave" \
  "https://SUA-REGIAO-SEU-PROJETO.cloudfunctions.net/star-wars-api/films?page=2&per_page=5&sort=release_date&order=desc"
2. Filtrar personagens
bash
curl -H "X-API-Key: sua-chave" \
  "https://SEU-ENDPOINT/characters?gender=male&min_height=180&sort=name&order=asc"
3. Busca unificada
bash
curl -H "X-API-Key: sua-chave" \
  "https://SEU-ENDPOINT/search?q=skywalker&resources=people,films&limit=10"
4. Adicionar favorito
bash
curl -X POST -H "X-API-Key: sua-chave" -H "X-User-ID: usuario-123" \
  -H "Content-Type: application/json" \
  -d '{"type":"film","swapi_id":"1","name":"A New Hope","notes":"Melhor filme!"}' \
  https://SEU-ENDPOINT/favorites
5. Busca avançada (JSON)
bash
curl -X POST -H "X-API-Key: sua-chave" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "people": {"gender": "female", "height": {"gt": 160}},
      "films": {"director": "George Lucas"}
    },
    "sort": {"field": "name", "order": "asc"},
    "pagination": {"page": 1, "per_page": 10}
  }' \
  https://SEU-ENDPOINT/search
📊 Monitoramento
Cloud Monitoring
bash
# Ver logs da função
gcloud functions logs read star-wars-api --region=us-central1 --limit=50

# Métricas da função
gcloud functions describe star-wars-api --region=us-central1 --format="yaml(config.availableMemory,config.timeout,status)"

# Acesse o Cloud Console para:
# - Logs detalhados
# - Métricas de performance
# - Alertas e dashboards
Health Check Automático
bash
# Script de monitoramento
python scripts/monitor_health.py --endpoint https://SEU-ENDPOINT/health
🔧 Solução de Problemas
Problemas Comuns
"Permission denied" ao fazer deploy

bash
gcloud auth login
gcloud config set project SEU-PROJETO-ID
gcloud auth application-default login
Função não sobe

bash
# Verifique os logs
gcloud functions logs read star-wars-api --region=us-central1 --limit=100

# Teste localmente primeiro
python run_local.py
Erro "ModuleNotFoundError"

bash
# Instale todas as dependências
pip install -r requirements.txt

# Verifique a estrutura de diretórios
# Os arquivos __init__.py devem existir
API Key não funciona

bash
# Verifique o .env.yaml
# Reinicie a função após mudanças
gcloud functions deploy star-wars-api --region=us-central1 --env-vars-file=.env.yaml
Debug Local
bash
# Modo debug detalhado
python run_local.py --debug

# Ou com mais verbosidade
FLASK_DEBUG=1 python run_local.py

# Teste individual de módulos
python -m src.swapi_client
python -m src.cache_manager
📁 Estrutura do Projeto
text
star-wars-platform/
├── main.py                    # Ponto de entrada principal
├── requirements.txt           # Dependências Python
├── runtime.txt               # Versão do Python (3.11)
├── .env.yaml                 # Variáveis de ambiente
├── .gcloudignore            # Arquivos ignorados no deploy
├── deploy.sh                # Script de deploy
├── run_local.py             # Servidor local
├── test_api_local.py        # Testes de integração
│
├── src/                     # Código fonte principal
│   ├── __init__.py
│   ├── swapi_client.py     # Cliente da API SWAPI
│   ├── cache_manager.py    # Gerenciador de cache Firestore
│   ├── data_processor.py   # Processamento de dados
│   ├── auth_validator.py   # Validação de autenticação
│   ├── error_handler.py    # Tratamento de erros
│   ├── response_formatter.py # Formatação de respostas
│   ├── validators.py       # Validação de dados
│   └── models.py           # Modelos Pydantic
│
├── functions/              # Cloud Functions individuais
│   ├── __init__.py
│   ├── films_function.py
│   ├── characters_function.py
│   ├── planets_function.py
│   ├── starships_function.py
│   ├── search_function.py
│   └── favorites_function.py
│
├── tests/                  # Testes unitários
│   ├── __init__.py
│   ├── test_films.py
│   ├── test_characters.py
│   ├── test_search.py
│   └── conftest.py
│
├── utils/                  # Utilitários
│   ├── __init__.py
│   └── helpers.py
│
├── scripts/               # Scripts auxiliares
│   ├── monitor_health.py
│   └── load_test.py
│
└── docs/                  # Documentação
    ├── API_REFERENCE.md
    └── ARCHITECTURE.md
🚀 Comandos Rápidos
Desenvolvimento
bash
# Iniciar servidor local
make run-local  # ou python run_local.py

# Executar testes
make test       # ou python -m pytest tests/ -v

# Formatar código
make format     # ou black . && isort .

# Verificar lint
make lint       # ou flake8 . && mypy .
Deploy
bash
# Deploy completo
make deploy     # ou ./deploy.sh

# Deploy apenas função
make deploy-function

# Rollback para versão anterior
make rollback
Monitoramento
bash
# Ver logs
make logs

# Health check
make health

# Estatísticas
make stats
