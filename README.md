# Mini HTTP Server

[![Java](https://img.shields.io/badge/Java-17-blue)](https://adoptium.net/)
[![Maven](https://img.shields.io/badge/Maven-3.9.6-red)](https://maven.apache.org/)

Servidor HTTP embutido em Java com suporte a arquivos estáticos e endpoint JSON.

## 🚀 Funcionalidades

- Servir arquivos estáticos do diretório atual
- Endpoint `/api/status` com uptime e informações do sistema
- ThreadPool para múltiplas requisições
- MIME types automáticos

## 📦 Como rodar

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.exemplo.scripts.MiniHttpServer"
```

Acesse `http://localhost:8080` para ver arquivos estáticos e `http://localhost:8080/api/status` para o JSON.

## 🧪 Exemplo de resposta do /api/status

```json
{
  "status": "ok",
  "uptimeSeconds": 42,
  "thread": "pool-1-thread-1",
  "javaVersion": "17.0.9"
}
```

## 📄 Licença

MIT
