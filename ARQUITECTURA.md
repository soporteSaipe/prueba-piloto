# Documentación de Arquitectura - Hub de Automatización

## Índice
1. [Pila Tecnológica Seleccionada](#pila-tecnológica-seleccionada)
2. [Modelo de Arquitectura Asíncrona con Colas de Tareas](#modelo-de-arquitectura-asíncrona-con-colas-de-tareas)
3. [Estrategia de Reutilización y Organización del Código](#estrategia-de-reutilización-y-organización-del-código)

---

## Pila Tecnológica Seleccionada

### 1.1 Justificación de la Selección

La elección del stack tecnológico se fundamenta en los siguientes criterios:

- **Reutilización del código existente**: El proyecto actual utiliza Python con Playwright y Pandas, tecnologías que se mantendrán en la nueva arquitectura
- **Ecosistema maduro**: Python cuenta con bibliotecas robustas para web scraping, procesamiento de Excel y tareas asíncronas
- **Facilidad de mantenimiento**: Un stack homogéneo reduce la complejidad operativa
- **Escalabilidad**: La arquitectura propuesta permite escalar horizontalmente sin cambios mayores
- **Costo de migración**: Minimizar la reescritura de código existente reduce tiempo y riesgo

### 1.2 Stack Tecnológico Detallado

#### Frontend - Hub Web

| Tecnología | Versión | Propósito | Justificación |
|------------|---------|-----------|---------------|
| **Next.js** | 14+ | Framework React con SSR | Permite crear un hub modular donde cada aplicación es un módulo independiente. App Router facilita la organización por rutas |
| **TypeScript** | 5+ | Lenguaje tipado | Reduce errores en tiempo de desarrollo y mejora la mantenibilidad del código frontend |
| **TailwindCSS** | 3+ | Framework CSS | Desarrollo rápido de UI consistente y responsive |
| **shadcn/ui** | Latest | Componentes UI | Componentes accesibles y personalizables basados en Radix UI |
| **Zustand** | Latest | Gestión de estado | Solución ligera para estado global del hub (usuarios, apps disponibles) |
| **React Query** | 5+ | Cache y sincronización | Manejo automático de cache, refetch y sincronización con el backend |
| **Socket.io Client** | Latest | Comunicación en tiempo real | Actualización en tiempo real del estado de trabajos sin polling |

**Ventajas:**
- Separación clara entre frontend y backend mediante API REST
- Módulos independientes por aplicación facilitan el mantenimiento
- SSR mejora el SEO y tiempo de carga inicial
- TypeScript previene errores comunes en desarrollo

**Consideraciones:**
- Requiere conocimiento de React/Next.js (curva de aprendizaje media)
- Build time puede ser más lento que alternativas más simples

#### Backend - API Principal

| Tecnología | Versión | Propósito | Justificación |
|------------|---------|-----------|---------------|
| **FastAPI** | 0.104+ | Framework web asíncrono | Alto rendimiento, documentación automática (OpenAPI), validación con Pydantic |
| **Python** | 3.11+ | Lenguaje de programación | Reutilización del código existente, ecosistema maduro para scraping y Excel |
| **SQLAlchemy** | 2.0+ | ORM | Abstracción de base de datos, migraciones con Alembic |
| **Alembic** | Latest | Migraciones DB | Control de versiones del esquema de base de datos |
| **Pydantic** | 2.5+ | Validación de datos | Validación automática de requests/responses, serialización |
| **python-jose** | Latest | JWT | Autenticación basada en tokens JWT |
| **passlib** | Latest | Hashing de contraseñas | Hashing seguro de contraseñas (bcrypt) |
| **python-multipart** | Latest | Upload de archivos | Manejo de archivos multipart en FastAPI |

**Ventajas:**
- Performance comparable a Node.js gracias a async/await
- Documentación automática de API (Swagger UI)
- Type hints y validación automática reducen errores
- Compatibilidad total con código Python existente

**Consideraciones:**
- FastAPI es relativamente nuevo comparado con Django/Flask (pero maduro y estable)
- Requiere Python 3.11+ (no compatible con versiones antiguas)

#### Base de Datos y Cache

| Tecnología | Versión | Propósito | Justificación |
|------------|---------|-----------|---------------|
| **PostgreSQL** | 15+ | Base de datos relacional | ACID, soporte JSONB para configuraciones flexibles, excelente para datos estructurados |
| **Redis** | 7+ | Cache y sesiones | Cache de consultas frecuentes, almacenamiento de sesiones, broker para Celery |
| **pgvector** | Latest | Extension PostgreSQL | (Opcional) Para búsquedas semánticas futuras si se requiere |

**Ventajas:**
- PostgreSQL es robusto y escalable
- Redis mejora significativamente el rendimiento de consultas frecuentes
- JSONB permite flexibilidad en esquemas de configuración

**Consideraciones:**
- Requiere administración de base de datos (mitigado con Docker)
- Redis necesita memoria suficiente para cache

#### Cola de Tareas y Workers

| Tecnología | Versión | Propósito | Justificación |
|------------|---------|-----------|---------------|
| **Celery** | 5.3+ | Sistema de colas de tareas | Estándar de la industria para tareas asíncronas en Python, maduro y confiable |
| **Redis** | 7+ | Message broker | Broker ligero para Celery, ya utilizado para cache |
| **Playwright** | 1.48+ | Web scraping | Mantiene la tecnología actual, excelente para automatización de navegadores |
| **Pandas** | 2.2+ | Procesamiento de datos | Mantiene la tecnología actual, estándar para manipulación de Excel/CSV |
| **openpyxl** | 3.1+ | Lectura/escritura Excel | Biblioteca robusta para archivos Excel complejos |

**Ventajas:**
- Celery permite escalar workers horizontalmente
- Redis como broker es simple y eficiente
- Playwright y Pandas ya están probados en el proyecto actual

**Consideraciones:**
- Celery requiere monitoreo (Flower o similar)
- Playwright consume recursos (memoria/CPU) - requiere workers dedicados

#### Infraestructura y Despliegue

| Tecnología | Versión | Propósito | Justificación |
|------------|---------|-----------|---------------|
| **Docker** | 24+ | Contenedores | Aislamiento de servicios, facilita despliegue y desarrollo local |
| **Docker Compose** | 2.23+ | Orquestación local | Desarrollo local con todos los servicios (DB, Redis, API, Workers) |
| **Nginx** | 1.25+ | Reverse proxy | Enrutamiento, SSL termination, balanceo de carga |
| **MinIO** | Latest | Almacenamiento de objetos | S3-compatible para almacenamiento de archivos (alternativa a S3) |
| **Prometheus** | Latest | Métricas | Monitoreo de performance y salud del sistema |
| **Grafana** | Latest | Visualización | Dashboards para métricas y logs |

**Ventajas:**
- Docker facilita el despliegue en cualquier entorno
- Nginx maneja SSL y balanceo de carga eficientemente
- MinIO permite almacenamiento de archivos sin depender de servicios externos

**Consideraciones:**
- Docker requiere conocimiento de contenedores
- MinIO necesita espacio de almacenamiento (alternativa: usar S3 directamente)

### 1.3 Comparación con Alternativas Consideradas

#### Python (FastAPI) vs Node.js (NestJS)

| Criterio | Python (FastAPI) | Node.js (NestJS) | Decisión |
|----------|------------------|------------------|----------|
| Reutilización código existente | ✅ 100% | ❌ 0% | **Python** |
| Ecosistema Excel/Scraping | ✅ Excelente | ⚠️ Limitado | **Python** |
| Performance I/O | ⚠️ Buena | ✅ Excelente | Node.js (pero diferencia no crítica) |
| Curva aprendizaje | ✅ Baja | ⚠️ Media | **Python** |
| Madurez Playwright | ✅ Muy maduro | ⚠️ Menos maduro | **Python** |

**Conclusión:** Python es la elección clara debido a la reutilización del código y el ecosistema superior para las necesidades específicas del proyecto.

#### Celery vs Bull (Node.js)

| Criterio | Celery | Bull | Decisión |
|----------|--------|------|----------|
| Integración con Python | ✅ Nativo | ❌ No aplica | **Celery** |
| Madurez | ✅ Muy maduro | ⚠️ Menos maduro | **Celery** |
| Monitoreo | ✅ Flower | ⚠️ Limitado | **Celery** |
| Documentación | ✅ Excelente | ⚠️ Buena | **Celery** |

**Conclusión:** Celery es la opción natural para Python y ofrece todas las funcionalidades necesarias.

### 1.4 Diagrama de Stack Tecnológico

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│  Next.js 14 + TypeScript + TailwindCSS + React Query        │
│  └─ Hub Web Modular con Módulos por Aplicación              │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP/REST + WebSocket
┌──────────────────────┴──────────────────────────────────────┐
│                      BACKEND API                             │
│  FastAPI + SQLAlchemy + Pydantic + JWT Auth                 │
│  └─ API REST con Documentación Automática (OpenAPI)         │
└──────────┬───────────────────────┬───────────────────────────┘
           │                       │
    ┌──────┴──────┐         ┌───────┴────────┐
    │ PostgreSQL  │         │     Redis      │
    │  (Datos)    │         │ (Cache/Broker) │
    └─────────────┘         └────────────────┘
                                   │
                          ┌────────┴────────┐
                          │   CELERY        │
                          │  (Cola Tareas)  │
                          └────────┬────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
            ┌───────┴────────┐           ┌────────┴────────┐
            │  Worker AFIP   │           │  Worker App 2  │
            │ Playwright +   │           │  (Futuro)      │
            │    Pandas      │           │                │
            └────────────────┘           └────────────────┘
```

---

## Modelo de Arquitectura Asíncrona con Colas de Tareas

### 2.1 Principios de la Arquitectura Asíncrona

La arquitectura asíncrona con colas de tareas se fundamenta en los siguientes principios:

1. **Desacoplamiento**: El frontend y la API no esperan la finalización de tareas largas
2. **Escalabilidad**: Los workers pueden escalarse independientemente según la carga
3. **Resiliencia**: Las tareas pueden reintentarse automáticamente en caso de fallo
4. **Observabilidad**: Estado de las tareas rastreable en tiempo real
5. **Priorización**: Diferentes colas permiten priorizar tareas críticas

### 2.2 Componentes del Sistema Asíncrono

#### 2.2.1 Message Broker (Redis)

**Función:**
- Almacena tareas pendientes en colas
- Distribuye tareas a workers disponibles
- Gestiona reintentos y dead letter queues

**Configuración:**
```python
# Configuración Celery con Redis
CELERY_BROKER_URL = "redis://redis:6379/0"
CELERY_RESULT_BACKEND = "redis://redis:6379/0"
CELERY_TASK_SERIALIZER = "json"
CELERY_ACCEPT_CONTENT = ["json"]
CELERY_RESULT_SERIALIZER = "json"
CELERY_TIMEZONE = "America/Argentina/Buenos_Aires"
```

**Ventajas de Redis como Broker:**
- Bajo overhead de memoria
- Persistencia opcional (RDB/AOF)
- Soporte para múltiples colas y prioridades
- Ya utilizado para cache (reutilización de infraestructura)

#### 2.2.2 Cola de Tareas (Celery)

**Arquitectura de Colas:**

```
┌─────────────────────────────────────────────────────────┐
│                    API FastAPI                           │
│  POST /api/v1/apps/{app_id}/jobs                        │
│  └─ Crea Job en DB → Encola tarea en Celery            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ publish task
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Redis (Message Broker)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ Queue: AFIP  │  │ Queue: App2  │  │ Queue: High │ │
│  └──────────────┘  └──────────────┘  └─────────────┘ │
└──────────────────────┬───────────────────────────────────┘
                       │
                       │ consume tasks
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Celery Workers                             │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ Worker 1     │  │ Worker 2     │  │ Worker N     │ │
│  │ (AFIP)      │  │ (AFIP)       │  │ (Escalable) │ │
│  └──────────────┘  └──────────────┘  └─────────────┘ │
└──────────────────────┬───────────────────────────────────┘
                       │
                       │ update status
                       ▼
┌─────────────────────────────────────────────────────────┐
│              PostgreSQL                                 │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Table: jobs                                     │  │
│  │  - status: pending → running → completed/failed  │  │
│  │  - progress: 0-100                              │  │
│  │  - result: JSON                                 │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

**Tipos de Colas:**

1. **Cola por Aplicación**: Cada aplicación tiene su propia cola
   - `queue_afip`: Tareas específicas de AFIP
   - `queue_app2`: Tareas de segunda aplicación
   - Ventaja: Aislamiento y priorización independiente

2. **Cola de Prioridad**: Para tareas urgentes
   - `queue_high_priority`: Tareas críticas
   - `queue_normal`: Tareas estándar
   - Ventaja: Garantiza procesamiento rápido de tareas importantes

3. **Cola de Reintentos**: Para tareas fallidas
   - `queue_retry`: Tareas que fallaron y requieren reintento
   - Ventaja: Reintentos automáticos sin saturar cola principal

#### 2.2.3 Workers (Procesadores de Tareas)

**Estructura de un Worker:**

```python
# workers/apps/afip/tasks.py
from celery import shared_task
from workers.base.scraper_base import BaseScraper
from workers.apps.afip.afip_scraper import AFIPScraper
from backend.app.services.job_service import JobService

@shared_task(
    bind=True,
    name='afip.scrape_data',
    queue='queue_afip',
    max_retries=3,
    default_retry_delay=60,  # 1 minuto
    time_limit=7200,  # 2 horas máximo
    soft_time_limit=7000  # 1h 55min soft limit
)
def run_afip_scraping(
    self,
    job_id: str,
    input_file_url: str,
    user_id: str,
    config: dict
):
    """
    Tarea Celery para ejecutar scraping de AFIP
    
    Args:
        job_id: ID del job en la base de datos
        input_file_url: URL del archivo Excel de entrada
        user_id: ID del usuario que inició el job
        config: Configuración específica del scraping
    """
    job_service = JobService()
    
    try:
        # Actualizar estado a "running"
        job_service.update_status(job_id, "running", progress=0)
        
        # Inicializar scraper
        scraper = AFIPScraper()
        await scraper.initialize(headless=True)
        
        # Callback de progreso
        def progress_callback(progress: float):
            job_service.update_status(job_id, "running", progress=progress)
        
        # Ejecutar scraping
        result = await scraper.scrape(
            input_file_url=input_file_url,
            on_progress=progress_callback,
            config=config
        )
        
        # Guardar resultado
        output_file_url = await save_result_file(result, job_id)
        
        # Actualizar estado a "completed"
        job_service.update_status(
            job_id,
            "completed",
            progress=100,
            result=result,
            output_file_url=output_file_url
        )
        
        return {
            "status": "success",
            "job_id": job_id,
            "output_file_url": output_file_url
        }
        
    except Exception as exc:
        # Log del error
        logger.error(f"Error en job {job_id}: {str(exc)}", exc_info=True)
        
        # Actualizar estado a "failed"
        job_service.update_status(
            job_id,
            "failed",
            error_message=str(exc)
        )
        
        # Reintentar si no se excedió el límite
        if self.request.retries < self.max_retries:
            raise self.retry(exc=exc)
        else:
            # Enviar a dead letter queue
            send_to_dlq(job_id, str(exc))
            raise
```

**Características de los Workers:**

- **Aislamiento**: Cada worker es un proceso independiente
- **Escalabilidad**: Se pueden agregar más workers según la carga
- **Reintentos**: Configuración automática de reintentos con backoff exponencial
- **Timeouts**: Límites de tiempo para evitar tareas colgadas
- **Monitoreo**: Integración con Flower para monitoreo en tiempo real

### 2.3 Flujo de Ejecución de una Tarea

#### 2.3.1 Flujo Completo

```
1. USUARIO INICIA TRABAJO
   └─ Frontend: POST /api/v1/apps/afip/jobs
      └─ Payload: { input_file, config }

2. API CREA JOB
   └─ Backend: JobService.create_job()
      ├─ Valida input_file
      ├─ Crea registro en DB (status: "pending")
      ├─ Sube archivo a MinIO/S3
      └─ Encola tarea en Celery: run_afip_scraping.delay()

3. CELERY DISTRIBUYE TAREA
   └─ Redis: Tarea en cola "queue_afip"
      └─ Worker disponible consume tarea

4. WORKER PROCESA
   └─ Worker: run_afip_scraping()
      ├─ Actualiza DB: status = "running", progress = 0
      ├─ Inicializa Playwright
      ├─ Ejecuta scraping (actualiza progress periódicamente)
      ├─ Procesa resultados
      └─ Guarda archivo de salida

5. ACTUALIZACIÓN EN TIEMPO REAL
   └─ Worker: job_service.update_status()
      ├─ Actualiza DB
      └─ Emite evento WebSocket (opcional)

6. FRONTEND MONITOREA
   └─ Frontend: GET /api/v1/jobs/{job_id}/status
      └─ React Query: Polling o WebSocket
         └─ UI actualiza progreso automáticamente

7. COMPLETADO
   └─ Worker: status = "completed"
      ├─ Frontend muestra notificación
      └─ Usuario descarga resultado
```

#### 2.3.2 Manejo de Errores y Reintentos

**Estrategia de Reintentos:**

```python
# Configuración de reintentos con backoff exponencial
CELERY_TASK_ACKS_LATE = True  # No acusar recibo hasta completar
CELERY_TASK_REJECT_ON_WORKER_LOST = True  # Reenviar si worker muere

@shared_task(
    bind=True,
    autoretry_for=(ConnectionError, TimeoutError),
    retry_kwargs={'max_retries': 3, 'countdown': 60},
    retry_backoff=True,  # Backoff exponencial
    retry_backoff_max=600,  # Máximo 10 minutos
    retry_jitter=True  # Jitter para evitar thundering herd
)
```

**Estados de un Job:**

```
pending → running → completed
    │         │
    │         └──→ failed → retrying → running → ...
    │
    └──→ cancelled (por usuario)
```

**Dead Letter Queue (DLQ):**

Tareas que fallan después de todos los reintentos se envían a una cola especial para análisis manual:

```python
# Configuración DLQ
CELERY_TASK_REJECT_ON_WORKER_LOST = True
CELERY_TASK_DEFAULT_QUEUE = 'default'
CELERY_TASK_DEFAULT_EXCHANGE = 'tasks'
CELERY_TASK_DEFAULT_ROUTING_KEY = 'default'
CELERY_TASK_DEFAULT_DEAD_LETTER_QUEUE = 'dlq'
```

### 2.4 Monitoreo y Observabilidad

#### 2.4.1 Flower (Monitoreo de Celery)

**Funcionalidades:**
- Vista en tiempo real de workers activos
- Estado de tareas (pending, running, completed, failed)
- Métricas de performance (tiempo promedio, throughput)
- Capacidad de cancelar tareas

**Configuración:**
```python
# flower --broker=redis://localhost:6379/0 --port=5555
```

#### 2.4.2 Logging Estructurado

**Formato de Logs:**
```python
import structlog

logger = structlog.get_logger()

logger.info(
    "job_started",
    job_id=job_id,
    app_id="afip",
    user_id=user_id,
    input_file_size=file_size
)
```

**Integración con Prometheus:**
- Métricas de jobs por estado
- Tiempo promedio de ejecución
- Tasa de errores
- Throughput de workers

### 2.5 Ventajas del Modelo Asíncrono

1. **No Bloqueo**: La API responde inmediatamente, no espera tareas largas
2. **Escalabilidad**: Agregar más workers es trivial (solo iniciar más procesos)
3. **Resiliencia**: Reintentos automáticos y manejo de fallos
4. **Priorización**: Colas diferentes permiten priorizar tareas
5. **Observabilidad**: Estado de todas las tareas rastreable
6. **Recursos**: Workers pueden ejecutarse en servidores dedicados

### 2.6 Consideraciones de Performance

**Optimizaciones:**

1. **Pool de Conexiones**: Reutilizar conexiones a DB y Redis
2. **Batch Processing**: Procesar múltiples filas del Excel en lotes
3. **Cache**: Cachear resultados de consultas frecuentes en Redis
4. **Compresión**: Comprimir archivos grandes antes de almacenar
5. **Lazy Loading**: Cargar datos solo cuando se necesiten

**Límites Recomendados:**

- **Workers por servidor**: 2-4 workers (depende de CPU/RAM)
- **Tareas concurrentes por worker**: 1 (Playwright requiere recursos)
- **Tiempo máximo de tarea**: 2 horas (configurable)
- **Tamaño máximo de archivo**: 100MB (validar en API)

---

## Estrategia de Reutilización y Organización del Código

### 3.1 Principios de Organización

La estrategia de organización del código se basa en los siguientes principios:

1. **DRY (Don't Repeat Yourself)**: Código común extraído a módulos compartidos
2. **Separación de Responsabilidades**: Cada componente tiene una responsabilidad clara
3. **Modularidad**: Aplicaciones independientes que comparten infraestructura común
4. **Testabilidad**: Código organizado facilita la escritura de tests
5. **Escalabilidad**: Estructura que permite agregar nuevas aplicaciones fácilmente

### 3.2 Estructura de Directorios

```
automation-hub/
├── frontend/                          # Hub web (Next.js)
│   ├── src/
│   │   ├── app/                      # Next.js App Router
│   │   │   ├── (auth)/               # Rutas de autenticación
│   │   │   │   ├── login/
│   │   │   │   └── register/
│   │   │   ├── dashboard/            # Dashboard principal
│   │   │   │   └── page.tsx          # Grid de aplicaciones
│   │   │   ├── apps/                 # Módulos de aplicaciones
│   │   │   │   ├── afip/             # Módulo AFIP
│   │   │   │   │   ├── page.tsx      # UI específica de AFIP
│   │   │   │   │   ├── components/   # Componentes específicos
│   │   │   │   │   └── hooks/        # Hooks específicos
│   │   │   │   ├── [app-2]/          # Módulo App 2
│   │   │   │   └── [app-n]/          # Módulo App N
│   │   │   └── api/                  # API routes (Next.js)
│   │   ├── components/               # Componentes compartidos
│   │   │   ├── layout/               # Layout del hub
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   └── Footer.tsx
│   │   │   ├── apps-grid/            # Grid de aplicaciones
│   │   │   │   └── AppCard.tsx
│   │   │   ├── job-monitor/          # Monitor de trabajos
│   │   │   │   ├── JobList.tsx
│   │   │   │   ├── JobCard.tsx
│   │   │   │   └── JobProgress.tsx
│   │   │   └── common/               # Componentes comunes
│   │   │       ├── Button.tsx
│   │   │       ├── Input.tsx
│   │   │       └── Modal.tsx
│   │   ├── lib/                      # Utilidades y configuraciones
│   │   │   ├── api/                  # Cliente API
│   │   │   │   ├── client.ts        # Cliente HTTP base
│   │   │   │   ├── jobs.ts          # Endpoints de jobs
│   │   │   │   ├── apps.ts          # Endpoints de apps
│   │   │   │   └── auth.ts          # Endpoints de auth
│   │   │   ├── auth/                # Autenticación
│   │   │   │   └── session.ts
│   │   │   └── utils/               # Utilidades generales
│   │   └── hooks/                    # React hooks compartidos
│   │       ├── useJobs.ts
│   │       ├── useApps.ts
│   │       └── useAuth.ts
│   └── package.json
│
├── backend/                          # API principal (FastAPI)
│   ├── app/
│   │   ├── api/                      # Endpoints de la API
│   │   │   └── v1/
│   │   │       ├── __init__.py
│   │   │       ├── auth.py           # Autenticación (login, register)
│   │   │       ├── apps.py           # Gestión de aplicaciones
│   │   │       ├── jobs.py           # Gestión de trabajos
│   │   │       ├── files.py          # Gestión de archivos
│   │   │       └── users.py          # Gestión de usuarios
│   │   ├── core/                     # Configuración core
│   │   │   ├── __init__.py
│   │   │   ├── config.py            # Configuración de la app
│   │   │   ├── security.py          # JWT, hashing, permisos
│   │   │   ├── database.py          # Conexión a DB
│   │   │   └── dependencies.py      # Dependencias FastAPI
│   │   ├── models/                   # Modelos SQLAlchemy
│   │   │   ├── __init__.py
│   │   │   ├── user.py              # Modelo User
│   │   │   ├── app.py               # Modelo App (aplicaciones)
│   │   │   ├── job.py               # Modelo Job (trabajos)
│   │   │   └── file.py              # Modelo File (archivos)
│   │   ├── schemas/                  # Schemas Pydantic
│   │   │   ├── __init__.py
│   │   │   ├── user.py              # Schemas de User
│   │   │   ├── app.py               # Schemas de App
│   │   │   ├── job.py               # Schemas de Job
│   │   │   └── file.py              # Schemas de File
│   │   └── services/                 # Lógica de negocio
│   │       ├── __init__.py
│   │       ├── auth_service.py      # Lógica de autenticación
│   │       ├── app_service.py       # Lógica de aplicaciones
│   │       ├── job_service.py       # Lógica de trabajos
│   │       └── file_service.py       # Lógica de archivos
│   ├── alembic/                      # Migraciones de DB
│   │   ├── versions/
│   │   └── env.py
│   ├── alembic.ini
│   └── requirements.txt
│
├── workers/                          # Workers de scraping (Celery)
│   ├── base/                         # Código base compartido
│   │   ├── __init__.py
│   │   ├── scraper_base.py          # Clase base abstracta para scrapers
│   │   ├── excel_processor.py       # Procesamiento de Excel (compartido)
│   │   ├── file_handler.py           # Manejo de archivos (compartido)
│   │   └── logger.py                 # Configuración de logging
│   ├── apps/                         # Implementaciones específicas
│   │   ├── afip/                     # Worker AFIP
│   │   │   ├── __init__.py
│   │   │   ├── afip_scraper.py      # Lógica específica de AFIP
│   │   │   │                         # (Migrado del código actual)
│   │   │   ├── tasks.py             # Tareas Celery de AFIP
│   │   │   └── config.py            # Configuración específica
│   │   ├── app2/                     # Worker App 2 (futuro)
│   │   │   ├── __init__.py
│   │   │   ├── app2_scraper.py
│   │   │   └── tasks.py
│   │   └── app3/                     # Worker App 3 (futuro)
│   │       └── ...
│   ├── celery_app.py                 # Configuración de Celery
│   └── requirements.txt
│
├── shared/                           # Código compartido entre servicios
│   ├── __init__.py
│   ├── models/                       # Modelos compartidos (Pydantic)
│   │   ├── __init__.py
│   │   ├── job_status.py            # Enums de estado de jobs
│   │   └── app_config.py            # Configuraciones de apps
│   └── utils/                        # Utilidades compartidas
│       ├── __init__.py
│       ├── validators.py            # Validadores reutilizables
│       └── constants.py              # Constantes compartidas
│
├── docker-compose.yml                # Orquestación de servicios
├── nginx.conf                        # Configuración Nginx
├── .env.example                      # Variables de entorno ejemplo
└── README.md                         # Documentación principal
```

### 3.3 Estrategias de Reutilización

#### 3.3.1 Clase Base para Scrapers

**Objetivo:** Eliminar duplicación de código común entre diferentes scrapers.

```python
# workers/base/scraper_base.py
from abc import ABC, abstractmethod
from typing import Optional, Callable, Dict, Any
from pathlib import Path
from loguru import logger

class BaseScraper(ABC):
    """
    Clase base abstracta para todos los scrapers.
    Proporciona funcionalidad común y define la interfaz estándar.
    """
    
    def __init__(self, app_name: str):
        self.app_name = app_name
        self.browser_manager = None
        self.page_handler = None
        self.is_initialized = False
    
    @abstractmethod
    async def initialize(self, headless: bool = True) -> None:
        """
        Inicializa el scraper (navegador, contexto, etc.)
        Debe ser implementado por cada scraper específico.
        """
        pass
    
    @abstractmethod
    async def login(self, credentials: Dict[str, Any]) -> bool:
        """
        Realiza el login en el sitio objetivo.
        Debe ser implementado por cada scraper específico.
        """
        pass
    
    @abstractmethod
    async def scrape(
        self,
        input_data: Any,
        on_progress: Optional[Callable[[float], None]] = None,
        config: Optional[Dict[str, Any]] = None
    ) -> Dict[str, Any]:
        """
        Ejecuta el scraping principal.
        Debe ser implementado por cada scraper específico.
        
        Args:
            input_data: Datos de entrada (puede ser URL de archivo, dict, etc.)
            on_progress: Callback para reportar progreso (0.0 a 1.0)
            config: Configuración específica del scraping
            
        Returns:
            Dict con los resultados del scraping
        """
        pass
    
    async def close(self) -> None:
        """Cierra recursos (navegador, conexiones, etc.)"""
        if self.browser_manager:
            await self.browser_manager.close()
        self.is_initialized = False
        logger.info(f"{self.app_name} scraper cerrado")
    
    def _validate_input(self, input_data: Any) -> bool:
        """Valida los datos de entrada (implementación base)"""
        if input_data is None:
            raise ValueError("input_data no puede ser None")
        return True
    
    def _handle_error(self, error: Exception, context: str = "") -> None:
        """Manejo centralizado de errores"""
        logger.error(
            f"Error en {self.app_name} scraper {context}: {str(error)}",
            exc_info=True
        )
        # Aquí se puede agregar lógica común de manejo de errores
        # (notificaciones, métricas, etc.)
    
    async def __aenter__(self):
        """Context manager: async with BaseScraper() as scraper"""
        await self.initialize()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        """Context manager: cleanup automático"""
        await self.close()
```

**Uso en Scraper Específico:**

```python
# workers/apps/afip/afip_scraper.py
from workers.base.scraper_base import BaseScraper
from workers.base.excel_processor import ExcelProcessor
from backend.src.core.browser import BrowserManager, PageHandler
from backend.src.services.afip.login_service import LoginService
from backend.src.services.afip.navigation_service import NavigationService

class AFIPScraper(BaseScraper):
    """
    Scraper específico para AFIP.
    Hereda de BaseScraper y reutiliza funcionalidad común.
    """
    
    def __init__(self):
        super().__init__(app_name="AFIP")
        self.login_service = None
        self.navigation_service = None
        self.excel_processor = ExcelProcessor()  # Reutilizado
    
    async def initialize(self, headless: bool = True) -> None:
        """Inicialización específica de AFIP"""
        self.browser_manager = BrowserManager()
        await self.browser_manager.initialize(headless=headless)
        
        context = await self.browser_manager.get_context()
        page = await context.new_page()
        self.page_handler = PageHandler(page)
        
        self.login_service = LoginService(self.page_handler)
        self.navigation_service = NavigationService(self.page_handler)
        
        self.is_initialized = True
        logger.info("AFIP scraper inicializado")
    
    async def login(self, credentials: Dict[str, Any]) -> bool:
        """Login específico de AFIP"""
        cuit = credentials.get("cuit")
        clave_fiscal = credentials.get("clave_fiscal")
        
        if not cuit or not clave_fiscal:
            raise ValueError("CUIT y clave fiscal son requeridos")
        
        return await self.login_service.login(cuit, clave_fiscal)
    
    async def scrape(
        self,
        input_data: str,  # URL del archivo Excel
        on_progress: Optional[Callable[[float], None]] = None,
        config: Optional[Dict[str, Any]] = None
    ) -> Dict[str, Any]:
        """Scraping específico de AFIP"""
        self._validate_input(input_data)
        
        # Reutilizar procesador de Excel
        df = await self.excel_processor.read_from_url(input_data)
        
        total_rows = len(df)
        results = []
        
        for idx, row in df.iterrows():
            # Lógica específica de AFIP
            result = await self._process_row(row)
            results.append(result)
            
            # Reportar progreso
            if on_progress:
                progress = (idx + 1) / total_rows
                on_progress(progress)
        
        return {
            "total_processed": len(results),
            "results": results,
            "status": "completed"
        }
    
    async def _process_row(self, row: pd.Series) -> Dict[str, Any]:
        """Procesa una fila específica (lógica de AFIP)"""
        # Implementación específica
        pass
```

#### 3.3.2 Procesador de Excel Compartido

**Objetivo:** Centralizar toda la lógica de procesamiento de Excel para reutilización.

```python
# workers/base/excel_processor.py
import pandas as pd
from pathlib import Path
from typing import Union, Dict, Any, Optional
import aiofiles
from loguru import logger
import openpyxl

class ExcelProcessor:
    """
    Procesador de archivos Excel/CSV compartido.
    Utilizado por todos los workers que necesiten procesar Excel.
    """
    
    @staticmethod
    async def read_from_url(file_url: str) -> pd.DataFrame:
        """
        Lee un archivo Excel desde una URL (MinIO/S3).
        
        Args:
            file_url: URL del archivo
            
        Returns:
            DataFrame con los datos
        """
        # Descargar archivo temporalmente
        local_path = await download_file(file_url)
        
        try:
            return ExcelProcessor.read_from_path(local_path)
        finally:
            # Limpiar archivo temporal
            Path(local_path).unlink(missing_ok=True)
    
    @staticmethod
    def read_from_path(file_path: Union[str, Path]) -> pd.DataFrame:
        """
        Lee un archivo Excel/CSV desde una ruta local.
        
        Args:
            file_path: Ruta al archivo
            
        Returns:
            DataFrame con los datos
        """
        path = Path(file_path)
        extension = path.suffix.lower()
        
        if extension in ['.xlsx', '.xls']:
            df = pd.read_excel(file_path, engine='openpyxl')
        elif extension == '.csv':
            df = pd.read_csv(file_path)
        else:
            raise ValueError(f"Formato no soportado: {extension}")
        
        logger.info(f"Archivo leído: {len(df)} filas, {len(df.columns)} columnas")
        return df
    
    @staticmethod
    def normalize_columns(df: pd.DataFrame, column_mapping: Dict[str, str]) -> pd.DataFrame:
        """
        Normaliza nombres de columnas según un mapeo.
        
        Args:
            df: DataFrame original
            column_mapping: Dict {nombre_normalizado: nombre_final}
            
        Returns:
            DataFrame con columnas normalizadas
        """
        # Normalizar nombres existentes
        df_columns_normalized = {
            col.lower().strip().replace('_', ' ').replace('-', ' '): col
            for col in df.columns
        }
        
        rename_dict = {}
        missing_columns = []
        
        for normalized_key, final_name in column_mapping.items():
            if normalized_key in df_columns_normalized:
                original_col = df_columns_normalized[normalized_key]
                rename_dict[original_col] = final_name
            else:
                missing_columns.append(final_name)
        
        if missing_columns:
            raise ValueError(
                f"Faltan columnas requeridas: {', '.join(missing_columns)}. "
                f"Columnas encontradas: {', '.join(df.columns.tolist())}"
            )
        
        df = df.rename(columns=rename_dict)
        logger.info(f"Columnas normalizadas: {', '.join(df.columns.tolist())}")
        return df
    
    @staticmethod
    async def save_to_url(
        df: pd.DataFrame,
        file_url: str,
        format: str = 'xlsx'
    ) -> str:
        """
        Guarda un DataFrame en una URL (MinIO/S3).
        
        Args:
            df: DataFrame a guardar
            file_url: URL de destino
            format: Formato ('xlsx' o 'csv')
            
        Returns:
            URL del archivo guardado
        """
        # Guardar localmente primero
        local_path = Path(f"/tmp/{Path(file_url).name}")
        
        if format == 'xlsx':
            df.to_excel(local_path, index=False, engine='openpyxl')
        elif format == 'csv':
            df.to_csv(local_path, index=False)
        else:
            raise ValueError(f"Formato no soportado: {format}")
        
        # Subir a MinIO/S3
        uploaded_url = await upload_file(local_path, file_url)
        
        # Limpiar archivo temporal
        local_path.unlink(missing_ok=True)
        
        return uploaded_url
```

**Uso en Diferentes Workers:**

```python
# workers/apps/afip/afip_scraper.py
from workers.base.excel_processor import ExcelProcessor

class AFIPScraper(BaseScraper):
    def __init__(self):
        super().__init__(app_name="AFIP")
        self.excel_processor = ExcelProcessor()  # Reutilizado
    
    async def scrape(self, input_data: str, ...):
        # Reutilizar procesador
        df = await self.excel_processor.read_from_url(input_data)
        df = self.excel_processor.normalize_columns(df, {
            'cuit ingreso': 'Cuit ingreso',
            'clave ingreso': 'Clave ingreso',
            # ...
        })
        # ... resto de la lógica
```

```python
# workers/apps/app2/app2_scraper.py
from workers.base.excel_processor import ExcelProcessor

class App2Scraper(BaseScraper):
    def __init__(self):
        super().__init__(app_name="App2")
        self.excel_processor = ExcelProcessor()  # Mismo código reutilizado
    
    async def scrape(self, input_data: str, ...):
        # Mismo procesador, diferente lógica de negocio
        df = await self.excel_processor.read_from_url(input_data)
        # ... lógica específica de App2
```

#### 3.3.3 Utilidades Compartidas

**Módulo de Utilidades Comunes:**

```python
# shared/utils/validators.py
from typing import Any, List
from pathlib import Path

def validate_file_path(file_path: str, allowed_extensions: List[str]) -> bool:
    """Valida que un archivo exista y tenga extensión permitida"""
    path = Path(file_path)
    
    if not path.exists():
        raise FileNotFoundError(f"Archivo no encontrado: {file_path}")
    
    if not path.is_file():
        raise ValueError(f"La ruta no es un archivo: {file_path}")
    
    if path.suffix.lower() not in allowed_extensions:
        raise ValueError(
            f"Extensión no permitida: {path.suffix}. "
            f"Permitidas: {', '.join(allowed_extensions)}"
        )
    
    return True

def validate_excel_structure(df: pd.DataFrame, required_columns: List[str]) -> bool:
    """Valida que un DataFrame tenga las columnas requeridas"""
    missing = set(required_columns) - set(df.columns)
    
    if missing:
        raise ValueError(
            f"Faltan columnas requeridas: {', '.join(missing)}. "
            f"Columnas encontradas: {', '.join(df.columns.tolist())}"
        )
    
    return True
```

```python
# shared/utils/constants.py
from enum import Enum

class JobStatus(str, Enum):
    """Estados de un job"""
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"
    RETRYING = "retrying"

class AppType(str, Enum):
    """Tipos de aplicaciones"""
    SCRAPING = "scraping"
    EXCEL_PROCESSING = "excel_processing"
    MIXED = "mixed"
```

### 3.4 Patrones de Diseño Aplicados

#### 3.4.1 Factory Pattern para Scrapers

```python
# workers/base/scraper_factory.py
from typing import Dict, Type
from workers.base.scraper_base import BaseScraper
from workers.apps.afip.afip_scraper import AFIPScraper
from workers.apps.app2.app2_scraper import App2Scraper

class ScraperFactory:
    """
    Factory para crear instancias de scrapers según el tipo de app.
    Facilita la creación dinámica de scrapers.
    """
    
    _scrapers: Dict[str, Type[BaseScraper]] = {
        "afip": AFIPScraper,
        "app2": App2Scraper,
        # Agregar nuevos scrapers aquí
    }
    
    @classmethod
    def create_scraper(cls, app_id: str) -> BaseScraper:
        """
        Crea una instancia del scraper correspondiente a app_id.
        
        Args:
            app_id: ID de la aplicación
            
        Returns:
            Instancia del scraper
            
        Raises:
            ValueError: Si app_id no está registrado
        """
        scraper_class = cls._scrapers.get(app_id)
        
        if not scraper_class:
            raise ValueError(f"Scraper no encontrado para app_id: {app_id}")
        
        return scraper_class()
    
    @classmethod
    def register_scraper(cls, app_id: str, scraper_class: Type[BaseScraper]) -> None:
        """Registra un nuevo scraper (útil para plugins futuros)"""
        cls._scrapers[app_id] = scraper_class
```

**Uso:**

```python
# workers/apps/afip/tasks.py
from workers.base.scraper_factory import ScraperFactory

@shared_task
def run_scraping(job_id: str, app_id: str, input_file_url: str):
    # Crear scraper dinámicamente
    scraper = ScraperFactory.create_scraper(app_id)
    
    # Usar scraper (mismo código para todas las apps)
    await scraper.initialize()
    result = await scraper.scrape(input_file_url)
    await scraper.close()
    
    return result
```

#### 3.4.2 Strategy Pattern para Procesamiento

```python
# workers/base/processing_strategy.py
from abc import ABC, abstractmethod

class ProcessingStrategy(ABC):
    """Estrategia base para procesamiento de datos"""
    
    @abstractmethod
    async def process(self, data: Any) -> Any:
        pass

class ExcelProcessingStrategy(ProcessingStrategy):
    """Estrategia para procesar Excel"""
    
    async def process(self, data: str) -> pd.DataFrame:
        processor = ExcelProcessor()
        return await processor.read_from_url(data)

class JSONProcessingStrategy(ProcessingStrategy):
    """Estrategia para procesar JSON"""
    
    async def process(self, data: str) -> dict:
        # Implementación para JSON
        pass

# Uso en scraper
class AFIPScraper(BaseScraper):
    def __init__(self, processing_strategy: ProcessingStrategy):
        super().__init__(app_name="AFIP")
        self.processing_strategy = processing_strategy
    
    async def scrape(self, input_data: str, ...):
        # Usar estrategia para procesar
        processed_data = await self.processing_strategy.process(input_data)
        # ... resto de la lógica
```

### 3.5 Migración del Código Existente

#### 3.5.1 Estrategia de Migración

**Paso 1: Extraer Código Común**

1. Identificar código duplicado entre aplicaciones actuales
2. Extraer a módulos compartidos (`workers/base/`)
3. Refactorizar aplicaciones existentes para usar código compartido

**Paso 2: Adaptar Código AFIP Actual**

```python
# Código actual (backend/src/services/afip/afip_service.py)
# Se migra a:

# workers/apps/afip/afip_scraper.py
class AFIPScraper(BaseScraper):
    # Migrar lógica de AFIPService aquí
    # Reutilizar LoginService, NavigationService existentes
    pass

# workers/apps/afip/tasks.py
@shared_task
def run_afip_scraping(job_id: str, input_file_url: str):
    scraper = AFIPScraper()
    # Lógica migrada de afip_service.scrape_data()
    pass
```

**Paso 3: Mantener Compatibilidad**

- Mantener estructura de servicios existente si otros componentes la usan
- Crear wrappers que adapten la nueva arquitectura a la antigua si es necesario
- Migración gradual: una app a la vez

### 3.6 Ventajas de la Organización Propuesta

1. **Reutilización Máxima**: Código común en `workers/base/` y `shared/`
2. **Escalabilidad**: Agregar nueva app es crear carpeta nueva con mínimo código
3. **Mantenibilidad**: Cambios en lógica común se propagan automáticamente
4. **Testabilidad**: Módulos pequeños y aislados son fáciles de testear
5. **Claridad**: Estructura de directorios refleja la arquitectura del sistema

### 3.7 Ejemplo: Agregar Nueva Aplicación

**Pasos para agregar "App Nueva":**

1. **Crear estructura de directorio:**
```bash
workers/apps/app_nueva/
├── __init__.py
├── app_nueva_scraper.py
├── tasks.py
└── config.py
```

2. **Implementar scraper:**
```python
# workers/apps/app_nueva/app_nueva_scraper.py
from workers.base.scraper_base import BaseScraper
from workers.base.excel_processor import ExcelProcessor

class AppNuevaScraper(BaseScraper):
    def __init__(self):
        super().__init__(app_name="App Nueva")
        self.excel_processor = ExcelProcessor()  # Reutilizado
    
    async def initialize(self, headless: bool = True):
        # Implementación específica
        pass
    
    async def login(self, credentials: dict):
        # Implementación específica
        pass
    
    async def scrape(self, input_data: str, ...):
        # Reutilizar excel_processor
        df = await self.excel_processor.read_from_url(input_data)
        # Lógica específica de App Nueva
        pass
```

3. **Registrar en Factory:**
```python
# workers/base/scraper_factory.py
from workers.apps.app_nueva.app_nueva_scraper import AppNuevaScraper

_scrapers = {
    "afip": AFIPScraper,
    "app_nueva": AppNuevaScraper,  # Agregar aquí
}
```

4. **Crear tareas Celery:**
```python
# workers/apps/app_nueva/tasks.py
from celery import shared_task
from workers.base.scraper_factory import ScraperFactory

@shared_task(name='app_nueva.scrape_data', queue='queue_app_nueva')
def run_app_nueva_scraping(job_id: str, input_file_url: str, ...):
    scraper = ScraperFactory.create_scraper("app_nueva")
    # ... lógica
```

5. **Registrar en Base de Datos:**
```sql
INSERT INTO apps (id, name, slug, description, enabled)
VALUES (
    gen_random_uuid(),
    'App Nueva',
    'app_nueva',
    'Descripción de App Nueva',
    true
);
```

**Resultado:** Nueva aplicación funcional con mínimo código nuevo, reutilizando toda la infraestructura común.

---

## Conclusión

La arquitectura propuesta proporciona:

1. **Stack Tecnológico Robusto**: Python/FastAPI permite reutilizar código existente mientras se adopta tecnología moderna
2. **Escalabilidad**: Arquitectura asíncrona con Celery permite escalar horizontalmente sin cambios mayores
3. **Mantenibilidad**: Organización modular y código compartido facilitan el mantenimiento y la adición de nuevas aplicaciones

Esta arquitectura sienta las bases para un hub escalable que puede crecer con las necesidades del negocio.

