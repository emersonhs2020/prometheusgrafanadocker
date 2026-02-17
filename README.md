# prometheusgrafanadocker
Monitorização usando Prometheus e Grafana

Aqui tem um guia completo em Português de Portugal para fazer a monitorização de um projecto Docker com Prometheus e Grafana 🚀**

🎯 Objetivo

Monitorizar:

Contentores Docker

Consumo de CPU e memória

Estado dos serviços

Métricas de uma aplicação

Tudo usando Docker Compose.

📦 Arquitectura Final
Docker Containers
        ↓
   cAdvisor (métricas Docker)
        ↓
    Prometheus (recolha)
        ↓
      Grafana (visualização)

✅ Pré-requisitos

Instalado:

Docker

Docker Compose

Verificar:

docker --version
docker compose version

📁 1️⃣ Criar Estrutura do Projecto
mkdir monitorizacao-docker
cd monitorizacao-docker


Criar os ficheiros:

monitorizacao-docker/
 ├── docker-compose.yml
 └── prometheus.yml

⚙️ 2️⃣ Configurar o Prometheus

Criar o ficheiro prometheus.yml

global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]


Aqui estamos a dizer ao Prometheus para recolher métricas do:

Próprio Prometheus

cAdvisor (monitorização Docker)

🐳 3️⃣ Criar o docker-compose.yml
version: "3.8"

services:

  prometheus:
    image: prom/prometheus
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    depends_on:
      - cadvisor

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - prometheus

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

▶️ 4️⃣ Iniciar o Ambiente
docker compose up -d


Verificar:

docker ps

🌐 5️⃣ Aceder aos Serviços
🔎 Prometheus
http://localhost:9090

📊 Grafana
http://localhost:3000


Login:

Utilizador: admin

Palavra-passe: admin

🐳 cAdvisor
http://localhost:8080

🔗 6️⃣ Ligar o Grafana ao Prometheus

No Grafana:

⚙️ Settings

Data Sources

Add Data Source

Escolher Prometheus

URL:

http://prometheus:9090


Guardar e testar.

📊 7️⃣ Importar Dashboard de Docker

No Grafana:

Clique em +

Import

Introduzir ID de dashboard:

193


(Um dos dashboards mais utilizados para Docker)

Selecionar a fonte de dados Prometheus e importar.

📈 Métricas Importantes

Algumas queries úteis:

Uso de CPU:

rate(container_cpu_usage_seconds_total[1m])


Uso de memória:

container_memory_usage_bytes


Contentores activos:

up

🔐 Melhorias para Produção

Para ambiente real, recomenda-se:

Alterar password do Grafana

Criar volumes persistentes

Activar autenticação

Colocar reverse proxy (Nginx)

Activar HTTPS

🧠 O que está a acontecer por trás?

O cAdvisor recolhe métricas dos contentores Docker

O Prometheus consulta essas métricas periodicamente

O Grafana transforma os dados em gráficos interactivos

🎯 Resultado Final

Fica com um sistema completo de observabilidade para:

Monitorizar projectos Docker

Identificar picos de CPU/memória

Detectar falhas de serviços

Visualizar métricas em tempo real

Se quiser, posso criar uma versão:

📦 Com Node Exporter (monitorização do servidor)

☸️ Para Kubernetes

🧩 Integrada com CI/CD

🔐 Com HTTPS e Nginx

📄 Em formato PDF ilustrado

Qual pretende aprofundar?

tem algum video semelhante em portugues?

Sim! Aqui vai um vídeo em Português que mostra como fazer monitorização com Prometheus e Grafana via Docker 🎥👇

Este vídeo aborda:

Instalação do Grafana via Docker Compose

Configuração de Prometheus

Configuração de dashboards no Grafana

Ligação entre Prometheus e Grafana

🎥 Outro vídeo relevante (em Português)

Embora não seja exclusivamente focado em monitorização de apps Docker, este vídeo explica como começar a usar Docker com Prometheus e Grafana em português 🇵🇹/🇧🇷 — útil para reforçar os conceitos básicos antes de avançar para casos mais completos.

👉 Dica: Além destes vídeos, muitos tutoriais em português do Brasil estão disponíveis no YouTube procurando por “Prometheus Grafana Docker”, e podem ajudar a complementar o que mostrei no tutorial escrito 🇵🇹.

Queres que eu te recomende um playlist completo sobre monitorização com Prometheus + Grafana em português?
