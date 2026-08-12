
README - MinIO com Docker Compose

============================================
MinIO - Servidor S3 Local
============================================

Este projeto permite rodar o MinIO localmente usando Docker Compose.
O MinIO é um servidor de armazenamento de objetos compatível com AWS S3.

--------------------------------------------
Instruções para rodar o MinIO
--------------------------------------------

1. Pré-requisitos:
- Docker instalado
- Docker Compose instalado

2. Subindo o serviço MinIO:

No terminal, dentro da pasta onde está este arquivo, execute:

    docker-compose up -d

3. Acessando o MinIO:

- Console Web: http://localhost:9001
- API S3: http://localhost:9000

Login:
- Usuário: admin
- Senha: senha12345

--------------------------------------------
Comandos úteis com AWS CLI
--------------------------------------------

Configure a AWS CLI para usar o MinIO:

    aws configure

Preencha assim:
- AWS Access Key ID: admin
- AWS Secret Access Key: senha12345
- Default region name: us-east-1
- Default output format: json

--------------------------------------------
Criar um bucket:

    aws --endpoint-url http://localhost:9000 s3 mb s3://meu-bucket

Enviar arquivo:

    aws --endpoint-url http://localhost:9000 s3 cp arquivo.txt s3://meu-bucket

Listar arquivos:

    aws --endpoint-url http://localhost:9000 s3 ls s3://meu-bucket

Baixar arquivo:

    aws --endpoint-url http://localhost:9000 s3 cp s3://meu-bucket/arquivo.txt .

Listar buckets:

    aws --endpoint-url http://localhost:9000 s3 ls

--------------------------------------------
Parar o serviço:

    docker-compose down

Parar e remover volumes (dados):

    docker-compose down -v

Parar temporariamente:

    docker-compose stop

Reiniciar:

    docker-compose start

--------------------------------------------
Observações:

- As portas padrão são:
  - 9000 → API S3
  - 9001 → Console Web

- As credenciais estão definidas no arquivo docker-compose.yml.
- Para produção, altere as credenciais para mais seguras.

============================================
Projeto criado para fins de desenvolvimento e testes.
============================================