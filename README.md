<div align="center">

<img src="https://img.shields.io/badge/Backend%20%C2%B7%20HTTP-F97316?style=for-the-badge" alt="Backend · HTTP">

# Mini HTTP Server

**Servidor HTTP embutido em Java com arquivos estáticos e endpoint de status.**

[![Java](https://img.shields.io/badge/Java-17-blue)](https://adoptium.net/)
[![Maven](https://img.shields.io/badge/Maven-3.9.6-red)](https://maven.apache.org/)

[Portfólio de OHenrique](https://github.com/ScxttZarek) · [Código-fonte](https://github.com/ScxttZarek/mini-http-server)

</div>

---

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

---

<div align="center">Projeto de <a href="https://github.com/ScxttZarek">OHenrique / ScxttZarek</a></div>
