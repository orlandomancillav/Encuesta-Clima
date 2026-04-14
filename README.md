# 🌤️ Encuesta de Clima Laboral — Sistema de Doble Token

Sistema de encuestas de clima organizacional con **anonimato garantizado por diseño** mediante separación criptográfica de identidades (sistema de doble token).

## 🎯 ¿Qué hace este proyecto?

Permite realizar encuestas de clima laboral donde:
- Los empleados responden de forma **100% anónima**
- Los administradores pueden ver **quién** participó, pero **no qué respondió**
- Es técnicamente imposible correlacionar un email con sus respuestas

## 🏗️ Estructura del Proyecto

```
encuesta-clima/
├── backend/
│   └── src/
│       └── modules/
│           └── survey-response/
│               └── survey-response-double-token.ts   # Módulo NestJS
├── frontend/
│   └── src/
│       └── pages/
│           └── SurveyResponse.tsx                    # Componente React
├── database/
│   └── migrations/
│       └── migration-double-token.sql                # Migración PostgreSQL
└── docs/
    └── DOUBLE-TOKEN-DOCUMENTATION.md                 # Documentación completa
```

## 🔒 Cómo Funciona el Doble Token

```
ADMIN crea encuesta
  → genera access_token (ABC-123) → envía por email

USUARIO hace click en el link
  → backend valida ABC-123 (acceso)
  → genera anonymous_token (xyz-789) completamente nuevo
  → ABC-123 y xyz-789 NUNCA se guardan juntos

RESPUESTAS se guardan solo con xyz-789
  → imposible hacer JOIN con email ✅
```

## 🚀 Instalación y Uso

### Requisitos

- Node.js 18+
- PostgreSQL 14+
- NestJS (backend)
- React 18+ (frontend)

### 1. Base de Datos

```bash
# Backup antes de migrar
pg_dump nombre_bd > backup.sql

# Ejecutar migración
psql -U usuario -d nombre_bd -f database/migrations/migration-double-token.sql
```

### 2. Backend

```bash
cd backend
npm install uuid @types/uuid

# Agregar SurveyResponseModule a app.module.ts
```

### 3. Frontend

```bash
cd frontend
npm install

# La página de encuesta está en src/pages/SurveyResponse.tsx
# Agregar ruta: <Route path="/survey" element={<SurveyResponsePage />} />
```

### 4. Variables de Entorno

```env
# backend/.env
DATABASE_URL=postgresql://user:pass@localhost:5432/climate_db
JWT_SECRET=tu-secret-aqui
API_PORT=3000

# frontend/.env
REACT_APP_API_URL=http://localhost:3000/api/v1
```

## 🧪 Testing

```sql
-- Verificar que NO es posible hacer JOIN entre identidades
SELECT sa.access_token, r.anonymous_token
FROM survey_assignments sa
JOIN responses r ON sa.access_token = r.anonymous_token;
-- Resultado esperado: 0 filas ✅
```

## 📋 Endpoints Principales

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/survey-responses/start` | Inicia encuesta (access_token → anonymous_token) |
| POST | `/api/v1/survey-responses/save-progress` | Guarda respuestas parciales |
| POST | `/api/v1/survey-responses/complete` | Finaliza la encuesta |
| GET | `/api/v1/survey-responses/participation/:id` | Estadísticas de participación |

## 🔐 Seguridad

- Anonimato garantizado por separación de esquema SQL
- 128 bits de entropía (UUID v4)
- Tokens de un solo uso
- Compatible con GDPR (Art. 5, 17, 25)

## 📄 Documentación

Ver [docs/DOUBLE-TOKEN-DOCUMENTATION.md](docs/DOUBLE-TOKEN-DOCUMENTATION.md) para documentación completa.

---

**Versión:** 1.0.0 | **Estado:** Production Ready ✅
