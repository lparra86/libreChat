# README — IA Stack

Sistema integral de inteligencia artificial empresarial basado en:

- LibreChat
- Ollama
- n8n
- Laravel
- MongoDB

La plataforma permite:

- Chat IA privado/local
- Modelos LLM locales
- Automatizaciones
- Backend Laravel
- Integraciones empresariales
- APIs internas

---

# Arquitectura

```txt
LibreChat  ->  Ollama  ->  Mistral
n8n        ->  Automatizaciones
Laravel    ->  Backend/API
MongoDB    ->  Persistencia
```

---

# Requisitos

- Docker
- Docker Compose

Verificar:

```bash
docker --version
docker compose version
```

---

# Estructura del proyecto

```txt
.
├── docker-compose.yml
├── librechat.yaml
├── .env
├── env/
│   ├── librechat.env
│   ├── librechat.env.example
│   ├── n8n.env
│   ├── n8n.env.example
│   ├── laravel.env
│   └── laravel.env.example
├── laravel/
└── README.md
```

---

# Variables de entorno

## `.env`

```env
LIBRECHAT_PORT=3080
OLLAMA_PORT=11434
N8N_PORT=5678
LARAVEL_PORT=8088
```

---

# Configuración inicial

## 1. Clonar repositorio

```bash
git clone <repo>
cd <repo>
```

## 2. Crear archivos de entorno

```bash
cp env/librechat.env.example env/librechat.env
cp env/n8n.env.example env/n8n.env
cp env/laravel.env.example env/laravel.env
```

---

# Levantar el stack

```bash
docker compose up -d
```

---

# Servicios

| Servicio | URL | Puerto |
|---|---|---|
| LibreChat | http://localhost:3080 | 3080 |
| Ollama API | http://localhost:11434 | 11434 |
| n8n | http://localhost:5678 | 5678 |
| Laravel | http://localhost:8088 | 8088 |

---

# Modelos Ollama

Ver modelos instalados:

```bash
docker exec -it energIA-ollama ollama list
```

Descargar nuevos modelos:

```bash
docker exec -it energIA-ollama ollama pull llama3
```

---

# Logs

```bash
docker compose logs -f
```

Servicio específico:

```bash
docker compose logs -f librechat
```

---

# Reiniciar servicios

```bash
docker compose restart
```

---

# Seguridad

Agregar al `.gitignore`:

```gitignore
.env
env/*.env

!env/*.env.example
```

---

# Licencia

Proyecto privado — IA.


