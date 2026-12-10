<div align="center">

<img src="https://img.shields.io/badge/Backend%20%C2%B7%20HTTP-F97316?style=for-the-badge" alt="Backend · HTTP">

# Mini HTTP Server

**Servidor HTTP embutido em Java com arquivos estáticos e endpoint de status.**

[![Java](https://img.shields.io/badge/Java-17-blue)](https://adoptium.net/)
[![Maven](https://img.shields.io/badge/Maven-3.9.6-red)](https://maven.apache.org/)

[Portfólio de ScxttZarek](https://github.com/ScxttZarek) · [Código-fonte](https://github.com/ScxttZarek/mini-http-server)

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

## ⚠️ Segurança e execução local

Este servidor é uma demonstração, não um servidor pronto para produção. A raiz de arquivos estáticos é o diretório atual e o socket aceita conexões nas interfaces de rede disponíveis. Não o exponha à internet, não libere a porta 8080 para outras máquinas e evite executá-lo em diretórios que contenham arquivos particulares, credenciais ou links simbólicos.

Para testar, utilize uma pasta isolada contendo apenas arquivos públicos de exemplo; sem um `index.html` nessa pasta, a rota `/` retorna 404. O endpoint `/api/status` continua disponível enquanto o servidor estiver rodando.

## 📄 Licença

MIT

---

<div align="center">Projeto de <a href="https://github.com/ScxttZarek">ScxttZarek</a></div>
