# Laboratorio Multi-Nube Local con Docker Compose

Este proyecto te permite levantar un entorno completo de emulación de servicios de **AWS**, **Google Cloud Platform (GCP)** y **Microsoft Azure** en tu máquina local usando **Docker Compose**. Ideal para aprender, desarrollar y probar aplicaciones sin incurrir en costos de nube real.

## 🚀 Servicios incluidos

| Proveedor | Servicio emulado | Puerto local | Herramienta |
|-----------|----------------|--------------|--------------|
| **AWS**   | S3, Lambda, DynamoDB, API Gateway, CloudWatch, IAM, EC2 (básico), RDS, CloudFormation | `4566` | LocalStack |
| **GCP**   | Pub/Sub | `8085` | Emulador oficial de Google Cloud |
| **Azure** | Blob Storage, Queue Storage, Table Storage | `10000`, `10001`, `10002` | Azurite |

Todos los contenedores se comunican a través de una red Docker interna llamada `emuladores-net`.

## 📋 Requisitos previos

- [Docker](https://docs.docker.com/get-docker/) (versión 20.10+)
- [Docker Compose](https://docs.docker.com/compose/install/) (incluido en Docker Desktop)
- **Opcional pero recomendado**:
  - `awslocal` (CLI de AWS para LocalStack): `pip install awscli-local`
  - `gcloud` CLI (para GCP, si deseas usar comandos con el emulador)
  - `az` CLI (para Azure, con soporte para `az storage`)

## 🧩 Archivo `docker-compose.yml`

Coloca el siguiente contenido en un archivo `docker-compose.yml` en tu directorio de trabajo:

```yaml
version: "3.8"

services:
  localstack:
    container_name: localstack
    image: localstack/localstack:latest
    ports:
      - "4566:4566"
      - "4510-4559:4510-4559"
    environment:
      - SERVICES=s3,lambda,dynamodb,apigateway,cloudwatch,iam,ec2,rds,cloudformation
      - LAMBDA_EXECUTOR=docker
      - PERSISTENCE=1
      - DEFAULT_REGION=us-east-1
      - DEBUG=0
    volumes:
      - localstack-data:/var/lib/localstack
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - emuladores-net
    restart: unless-stopped

  gcp-pubsub:
    container_name: gcp-pubsub-emulator
    image: google/cloud-sdk:emulators
    command: gcloud beta emulators pubsub start --host-port=0.0.0.0:8085
    ports:
      - "8085:8085"
    environment:
      - PUBSUB_PROJECT_ID=local-project
    volumes:
      - gcp-pubsub-data:/root/.config/gcloud/emulators
    networks:
      - emuladores-net
    restart: unless-stopped

  azurite:
    container_name: azurite
    image: mcr.microsoft.com/azure-storage/azurite
    ports:
      - "10000:10000"
      - "10001:10001"
      - "10002:10002"
    networks:
      - emuladores-net
    restart: unless-stopped

volumes:
  localstack-data:
  gcp-pubsub-data:

networks:
  emuladores-net:
    driver: bridge



Cómo usar
1. Levantar todos los servicios
bash

docker compose up -d

Esto descargará las imágenes necesarias (solo la primera vez) y arrancará los tres contenedores en segundo plano.
2. Verificar que están funcionando
bash

docker compose ps

Deberías ver los tres servicios con estado Up.
3. Detener los servicios
bash

docker compose down

Para detenerlos y eliminar los contenedores (los volúmenes de datos persistirán si usaste PERSISTENCE=1 en LocalStack y los volúmenes declarados).

Si quieres eliminar también los volúmenes (borrar todos los datos guardados):
bash

docker compose down -v

🔌 Conexión a los servicios desde tus aplicaciones
AWS (LocalStack)

    Endpoint: http://localhost:4566

    Credenciales: Cualquier valor (ej. accessKey: test, secretKey: test)

    Región por defecto: us-east-1 (configurable)

Usando AWS CLI estándar
bash

aws --endpoint-url=http://localhost:4566 s3 mb s3://mi-bucket

Usando awslocal (recomendado)
bash

awslocal s3 ls

Ejemplo en Python (boto3)
python

import boto3

s3 = boto3.client(
    's3',
    endpoint_url='http://localhost:4566',
    aws_access_key_id='test',
    aws_secret_access_key='test',
    region_name='us-east-1'
)
s3.create_bucket(Bucket='mi-bucket')

Google Cloud Pub/Sub

    Host: localhost:8085

    Project ID: local-project (o el que hayas definido en PUBSUB_PROJECT_ID)

Configurar variable de entorno (recomendado)
bash

export PUBSUB_EMULATOR_HOST=localhost:8085

Usar gcloud CLI
bash

# Inicializa las variables de entorno para el emulador
$(gcloud beta emulators pubsub env-init)

# Crea un tópico
gcloud pubsub topics create mi-topico --project=local-project

Ejemplo en Python (google-cloud-pubsub)
python

from google.cloud import pubsub_v1

# El cliente detecta automáticamente PUBSUB_EMULATOR_HOST
publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path('local-project', 'mi-topico')
publisher.create_topic(request={"name": topic_path})

Azure (Azurite)

    Cadena de conexión por defecto (válida para desarrollo):

text

DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;QueueEndpoint=http://127.0.0.1:10001/devstoreaccount1;TableEndpoint=http://127.0.0.1:10002/devstoreaccount1;

Usar Azure CLI
bash

az storage container create --name mi-contenedor --connection-string "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=...;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"

Ejemplo en Python (azure-storage-blob)
python

from azure.storage.blob import BlobServiceClient

conn_str = "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"
blob_service = BlobServiceClient.from_connection_string(conn_str)
container_client = blob_service.create_container("mi-contenedor")

💾 Persistencia de datos

    LocalStack: el volumen localstack-data y la variable PERSISTENCE=1 guardan todos los recursos (buckets S3, tablas DynamoDB, etc.) incluso después de reiniciar el contenedor.

    GCP Pub/Sub: el volumen gcp-pubsub-data persiste la configuración del emulador (tópicos, suscripciones).

    Azurite: por defecto no se persisten los datos (se pierden al reiniciar). Si deseas persistencia, descomenta el volumen azurite-data en el archivo YAML.

🧪 Prueba rápida de funcionamiento
AWS (S3)
bash

awslocal s3 mb s3://test-bucket
awslocal s3 ls

GCP (Pub/Sub)
bash

export PUBSUB_EMULATOR_HOST=localhost:8085
gcloud pubsub topics create test-topic --project=local-project
gcloud pubsub subscriptions create test-sub --topic=test-topic --project=local-project

Azure (Blob)
bash

az storage container create --name test-container --connection-string "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"

🔧 Solución de problemas comunes
Problema	Posible solución
Puertos en conflicto	Cambia el puerto izquierdo en el mapeo "host:container" (ej. "4567:4566") y actualiza tus conexiones.
Lambda no se ejecuta	Asegúrate de que el socket de Docker está montado (/var/run/docker.sock). En Windows/Mac puede requerir permisos adicionales.
El emulador de Pub/Sub no responde	Verifica que la variable PUBSUB_EMULATOR_HOST=localhost:8085 está definida y que el contenedor está corriendo.
Azurite da error de autenticación	Usa siempre la cadena de conexión por defecto. No se requieren credenciales reales.
Consumo alto de RAM/CPU	Comenta los servicios que no necesites en el docker-compose.yml y haz docker compose up -d de nuevo.
📦 Ampliación del entorno

Puedes añadir más emuladores fácilmente:

    Otros servicios de GCP (Datastore, Spanner, Bigtable): añade un nuevo bloque gcp-datastore con el comando adecuado.

    Cosmos DB de Azure: imagen mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator.

    Kubernetes local: usa kind, k3d o minikube por separado (no dentro de este compose, pero pueden coexistir en la misma red).

Ejemplo para añadir Datastore:
yaml

  gcp-datastore:
    image: google/cloud-sdk:emulators
    command: gcloud beta emulators datastore start --host-port=0.0.0.0:8081
    ports:
      - "8081:8081"
    networks:
      - emuladores-net

