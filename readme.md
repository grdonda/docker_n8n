# Docker N8N Degustação

Projeto usando N8N para testar uma integração com Gmail

## Configuração

### Docker Compose

Este primeiro `docker-compose.yml` é para rodar o N8N de forma volátil, ou seja, sem persistência de dados. Ele é útil para testes rápidos e não mantém os dados após o container ser parado.

```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n_test_volatile
    # 'no' garante que ele não tente subir sozinho se o Docker reiniciar
    restart: "no"
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - NODE_ENV=development
      - WEBHOOK_URL=http://localhost:5678/
      - GENERIC_TIMEZONE=America/Sao_Paulo
```

### Importante

use `NODE_ENV=production` para garantir que o N8N rode estável, mas use `NODE_ENV=development` se quiser ver logs mais detalhados para depuração.

## NODE_ENV hot reload

O N8N suporta hot reload quando `NODE_ENV` está definido como `development`. Isso significa que qualquer alteração no código ou nas configurações será refletida imediatamente sem a necessidade de reiniciar o container.

```yaml

# Comandos Docker para o compose

São comandos ajustados para o compose, garantindo que o container seja criado e rodado corretamente.

```bash
docker compose -f docker-compose.yml up -d --remove-orphans
docker compose -f docker-compose.yml down --remove-orphans
```