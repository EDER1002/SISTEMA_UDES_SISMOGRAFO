# 🌍 Sismógrafo UDES

Sistema de monitoreo sísmico en tiempo real desarrollado para la **Universidad de Santander (UDES)**. Un ESP32 con sensor MPU6050 captura aceleraciones, las transmite por serial a un servidor Node.js y las visualiza en un frontend React con gráfica en vivo, mapa 3D, alertas SMS y panel de administración.

---

## Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| **Firmware** | ESP32 · MPU6050 · Arduino IDE |
| **Servidor** | Node.js ≥ 22 · Express · Socket.IO · SQLite (`node:sqlite`) · SerialPort · Twilio |
| **Cliente** | React · Vite · TypeScript · Tailwind CSS · Recharts · Three.js · Framer Motion |

---

## Arquitectura

```
ESP32 (MPU6050)
      │  Serial USB (115200 baud)
      ▼
┌─────────────────────────────────────┐
│  Servidor Node.js  :3001            │
│  ├─ Filtro de ruido (paso-alto)     │
│  ├─ SQLite  (lecturas + usuarios)   │
│  ├─ REST API                        │
│  ├─ Socket.IO  (tiempo real)        │
│  └─ Alertas SMS via Twilio          │
└──────────────────┬──────────────────┘
                   │  WebSocket + HTTP
                   ▼
┌─────────────────────────────────────┐
│  Frontend React  :5173              │
│  ├─ Gráfica sísmica en vivo         │
│  ├─ Globo 3D con ondas de alerta    │
│  ├─ Registro de usuarios (+57)      │
│  └─ Panel admin                     │
└─────────────────────────────────────┘
```

---

## Estructura del repositorio

```
PROYECTO_SISMOGRAFO/
├── server/
│   ├── index.js          # Entrada principal, Express + Socket.IO
│   ├── serial.js         # Lectura ESP32 / mock de datos
│   ├── db.js             # SQLite — lecturas y usuarios
│   ├── alerts.js         # Alertas SMS (Twilio o stub)
│   ├── filter.js         # Pipeline de filtro de ruido
│   ├── export.js         # Exportación a Excel (.xlsx)
│   ├── package.json
│   └── .env.example
├── client/
│   └── src/
│       ├── components/   # SeismicChart, Map3D, Gauges, AlertBanner…
│       ├── pages/        # Landing, Admin
│       ├── hooks/        # useSeismicSocket
│       └── lib/          # api, types, units
├── arduino/
│   └── sismografo/
│       └── sismografo.ino
└── README.md
```

---

## Puesta en marcha — modo desarrollo (sin hardware)

Requiere **Node.js ≥ 22**.

**Terminal 1 — Servidor:**
```bash
cd server
cp .env.example .env
npm install --omit=optional
npm run dev          # http://localhost:3001
```

**Terminal 2 — Cliente:**
```bash
cd client
npm install
npm run dev          # http://localhost:5173
```

Abre **http://localhost:5173**. En modo `mock` el servidor genera ~10 lecturas/segundo con picos sísmicos ocasionales. El panel admin está en **/admin** (contraseña por defecto: `udes2024`, configurable en `.env`).

> Vite hace proxy de `/api` y `/socket.io` hacia el servidor — no hay que configurar URLs manualmente.

---

## Conectar el ESP32 real

**1. Cargar el firmware:**
Abre `arduino/sismografo/sismografo.ino` en Arduino IDE. Instala las librerías **Adafruit MPU6050** y **Adafruit Unified Sensor**, selecciona tu placa ESP32 y sube el sketch. Cierra el monitor serial después.

**2. Instalar dependencias opcionales de hardware:**
```bash
npm --prefix server install serialport @serialport/parser-readline
```

**3. Conectar y arrancar:**
Conecta el ESP32 por USB y arranca el servidor con `DATA_SOURCE=auto`. Lo detecta automáticamente; si ya está corriendo, se engancha en caliente sin reiniciar.

**4. Verificar en el panel admin** (`/admin → "Dispositivo ESP32"`): estado en vivo, última lectura y badge ✓ VERIFICADO.

---

## Alertas SMS reales (+57)

Sin credenciales Twilio, los SMS se imprimen en consola (modo stub). Para activar SMS reales:

```bash
npm --prefix server install twilio
```

Agregar en `server/.env`:
```env
TWILIO_ACCOUNT_SID=ACxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxx
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
```

---

## Variables de entorno

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `PORT` | `3001` | Puerto del servidor |
| `DATA_SOURCE` | `auto` | `auto` / `serial` / `mock` |
| `SERIAL_PORT` | `/dev/ttyUSB0` | Puerto del ESP32 (Windows: `COM3`) |
| `BAUD_RATE` | `115200` | Velocidad serial |
| `ALERT_THRESHOLD` | `11.5` | Umbral de alerta en m/s² |
| `ALERT_COOLDOWN_MS` | `60000` | Tiempo mínimo entre alertas (ms) |
| `ADMIN_PASSWORD` | `udes2024` | Contraseña del panel admin |
| `TWILIO_ACCOUNT_SID` | — | Opcional — SMS reales |
| `TWILIO_AUTH_TOKEN` | — | Opcional — SMS reales |
| `TWILIO_PHONE_NUMBER` | — | Opcional — SMS reales |

---

## API REST

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| GET | `/api/status` | — | Estado de la fuente + última lectura |
| POST | `/api/register` | — | Registrar usuario `{name, phone, student_code}` |
| GET | `/api/readings?limit=N` | — | Últimas N lecturas |
| GET | `/api/readings/export?onlyAlerts=1` | — | Exportar Excel `.xlsx` |
| GET | `/api/ports` | — | Puertos seriales disponibles |
| POST | `/api/admin/auth` | — | `{password}` → `{token}` |
| GET | `/api/users` | Admin | Listar usuarios registrados |
| DELETE | `/api/users/:id` | Admin | Eliminar usuario |
| GET | `/api/analytics` | Admin | Métricas (máx, promedio 1h, alertas, lecturas/min) |
| POST | `/api/alert/test` | Admin | SMS de prueba a todos los usuarios |
| POST | `/api/ports/connect` | Admin | `{port, baudRate}` conectar ESP32 manualmente |
| GET | `/api/filter` | — | Configuración actual del filtro de ruido |
| PUT | `/api/filter` | Admin | Actualizar filtro (parcial) |
| POST | `/api/filter/calibrate` | Admin | `{durationMs}` calibrar piso de ruido automáticamente |

Auth admin: `Authorization: Bearer <token>` obtenido de `/api/admin/auth`.

---

## Eventos Socket.IO

| Evento | Dirección | Payload |
|--------|-----------|---------|
| `seismic_data` | server → client | `{ ax, ay, az, gx, gy, gz, magnitude, ts, alert }` |
| `seismic_alert` | server → client | `{ magnitude, ts }` |
| `source_status` | server → client | `{ connected, mode, port, baudRate, message }` |
| `readings_backlog` | server → client | Últimas 600 lecturas (al conectar) |

---

## Decisiones técnicas

- **`node:sqlite` en lugar de `better-sqlite3`**: no tiene binarios precompilados para Node ≥ 26. El módulo nativo ofrece la misma API síncrona sin compilación.
- **`serialport` y `twilio` son opcionales**: el sistema corre completo en modo simulado sin compilar módulos nativos.
- **Baja latencia**: cada lectura se emite por Socket.IO antes de persistir. Las escrituras a SQLite se agrupan en lotes cada 250 ms para no bloquear el event loop.
- **Globo 3D geométrico** (Three.js) en lugar de GeoJSON para evitar dependencias de assets externos.

---

## Créditos

Desarrollado por **Eder Rosadas De Oliveira Barrera** (ID 01240371014)  
Ingeniería de Software · 5° semestre · Universidad de Santander — UDES  
Bucaramanga, Colombia · 2026
