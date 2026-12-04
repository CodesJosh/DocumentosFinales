# VíaSegura: evidencias de la aplicación

**VíaSegura** es una plataforma municipal para la gestión de la ocupación de la vía pública, con evaluación de riesgo delictivo y de congestión. Las empresas de servicios reservan un tramo de calle para trabajar, el sistema evalúa el riesgo y la congestión de la zona, la municipalidad decide y los inspectores fiscalizan en terreno.

- **Proyecto:** Capstone APT122, Duoc UC.
- **Equipo:** Agustin Cavieres (frontend), Joshua Cruz (backend) y Nicolas Saavedra (microservicio de riesgo).
- **Código fuente:** https://github.com/ZkudDuoc/ViaSegura-Ecosistema-Municipal-Capstone

Esta carpeta contiene las capturas de las aplicaciones funcionando y las instrucciones para ejecutarlas.

## Contenido

1. [Componentes del sistema](#componentes-del-sistema)
2. [Cómo ejecutarlo en local](#cómo-ejecutarlo-en-local)
3. [Pruebas automatizadas](#pruebas-automatizadas)
4. [Capturas](#capturas)

## Componentes del sistema

| Componente | Lo usa | Tecnología | Carpeta del repositorio | Puerto local |
|---|---|---|---|---|
| Web de empresa y chofer (PWA) | Empresa (logística) y chofer | React + Vite | `chofer-empresa/` | 5174 |
| Dashboard municipal | Operador municipal | React + Vite + MapLibre GL | `dashboard/` | 5173 |
| App del supervisor (PWA) | Inspector municipal | React + Vite | `supervisor/` | 5175 |
| Backend: API REST y WebSocket | Las tres aplicaciones | Node.js + Express + Socket.io | `backend/` | 3000 |
| Microservicio de riesgo | El backend | Python + FastAPI + GeoPandas + scikit-learn | `servicio-riesgo/` | 8000 |
| Base de datos | El backend | PostgreSQL + PostGIS en Supabase | `backend/migrations/` | — |

La carpeta `app-movil/` contiene la primera versión en React Native, que reemplazamos en la semana 4 por las aplicaciones web instalables (PWA).

**Estado:** el sistema no está publicado; se ejecuta en un entorno local. La configuración de despliegue en Render (`render.yaml`) con la base de datos en Supabase quedó preparada.

## Cómo ejecutarlo en local

### Requisitos

- Node.js (probado con la versión 24).
- Python 3.12.
- Un proyecto de Supabase (PostgreSQL con las extensiones PostGIS y pg_cron).

### 1. Base de datos

1. En el editor SQL de Supabase, ejecutar en orden las migraciones de `backend/migrations/`, desde `001_schema.sql` hasta `014_limite_santiago_centro.sql`. La migración 014 carga el contorno de Santiago Centro (tomado de OpenStreetMap) y deja la comuna habilitada; para habilitar otra comuna se usa `node scripts/cargar-limite-comuna.js --comuna "Nombre" --archivo ruta/limite.geojson --habilitar`.
2. Crear las cuentas municipales desde la carpeta `backend/` (no se crean por el registro público):

   ```bash
   node scripts/crear-usuario-municipal.js --rol OPERADOR_MUNICIPAL --nombre "Nombre Apellido" --rut 12345678-5 --email operador@municipalidad.cl --password "clave-de-prueba" --comuna "Santiago Centro"
   ```

   Para el inspector se usa `--rol INSPECTOR_MUNICIPAL`. Las cuentas de empresa se crean desde la propia web de empresa.

### 2. Variables de entorno

En cada carpeta, copiar `.env.example` como `.env` y completar:

| Carpeta | Variables principales |
|---|---|
| `backend/` | `DATABASE_URL`, `JWT_SECRET`, `RISK_SERVICE_URL` (http://localhost:8000), `CORS_ORIGINS`, `VALIDAR_UBICACION`, y `TWILIO_*` (opcional, para el SMS de pánico) |
| `dashboard/`, `supervisor/` | `VITE_API_BASE_URL` (http://localhost:3000/api) |
| `chofer-empresa/` | `VITE_API_BASE_URL` (http://localhost:3000/api) y `VITE_VALIDAR_UBICACION` |

`VALIDAR_UBICACION` y `VITE_VALIDAR_UBICACION` activan la validación de que el chofer esté a menos de 50 metros del área al iniciar el trabajo. Para una demostración fuera de Santiago Centro se dejan en `false`.

### 3. Levantar los servicios

Cada servicio en su propia terminal:

```bash
cd backend && npm install && npm run dev
cd servicio-riesgo && python -m venv venv && venv\Scripts\activate && pip install -r requirements.txt && uvicorn app.main:app --reload
cd dashboard && npm install && npm run dev
cd chofer-empresa && npm install && npm run dev
cd supervisor && npm install && npm run dev
```

Luego abrir:

- Web de empresa y chofer: http://127.0.0.1:5174
- Dashboard municipal: http://localhost:5173
- App del supervisor: http://127.0.0.1:5175

## Pruebas automatizadas

| Módulo | Comando | Pruebas aprobadas |
|---|---|---|
| Backend | `npm test` (Jest y Supertest) | 432 |
| Web de empresa | `npm test` (Vitest) | 3 |
| Microservicio de riesgo | `pytest` | 90 |
| **Total** | | **525** |

## Capturas

Las capturas se tomaron el 30 de noviembre de 2026 con la aplicación corriendo en local. La web de empresa y el dashboard se muestran en un computador (1440 × 900) y la vista del chofer y la app del supervisor en un celular (390 × 844).

Usamos datos de prueba: la empresa "Transportes Agustin", los camiones AGUS54 y DKKV96 y el RUT de ejecutor 11.111.111-1. Para no publicar datos personales, aparecen difuminados el RUT registrado de la empresa de prueba y las fotos de evidencia de las multas.

### Web de empresa

**1. Inicio de sesión.** La empresa entra con email y contraseña; el chofer entra con su código, sin cuenta.

![Inicio de sesión de la web de empresa](01-empresa-inicio-de-sesion.png)

**2. Registro de empresa.** Tres pasos: datos de la empresa, representante legal y cuenta de administrador.

![Registro de empresa](02-empresa-registro.png)

**3. Inicio.** Accesos rápidos y avisos de contratos y equipos de protección por vencer.

![Inicio de la empresa](03-empresa-inicio.png)

**4. Crear solicitud.** Comuna, camión principal, ubicación, horario y personal. El área de trabajo se calcula con las medidas del camión y solo se puede reservar en comunas habilitadas (hoy, Santiago Centro).

![Crear solicitud](04-empresa-crear-solicitud.png)

**5. Solicitudes.** Historial de la empresa con gráficos por mes, estado y nivel de riesgo, y filtros de búsqueda.

![Historial de solicitudes](05-empresa-solicitudes.png)

**6. Detalle de una solicitud aprobada.** Resolución en PDF, código para el chofer, riesgo explicado y área de trabajo en el mapa.

![Detalle de una solicitud aprobada](06-empresa-detalle-solicitud.png)

**7. Camiones.** Registro de camiones con sus medidas, que se usan para calcular el área de trabajo.

![Camiones](07-empresa-camiones.png)

**8. Trabajadores.** Nómina de personal con vigencia de contrato y de equipo de protección, e importación desde CSV.

![Trabajadores](08-empresa-trabajadores.png)

**9. Cumplimiento.** Multas, porcentaje de solicitudes aprobadas, tiempo de aprobación y documentos por regularizar.

![Panel de cumplimiento](09-empresa-cumplimiento.png)

### Vista del chofer

**10. Ingreso con código.** El chofer escribe el código de 6 caracteres que le entrega la empresa.

<img src="10-chofer-ingreso-con-codigo.png" alt="Ingreso del chofer con código" width="300">

**11. Servicio actual.** Estado del permiso, riesgo del sector, inicio del trabajo con foto de evidencia y botón de pánico (SOS).

<img src="11-chofer-servicio-y-riesgo.png" alt="Servicio actual del chofer" width="300">

**12. QR dinámico del permiso.** Cambia cada 30 segundos y se genera en el teléfono, sin necesidad de conexión.

<img src="12-chofer-qr-dinamico.png" alt="QR dinámico del permiso" width="300">

### Dashboard municipal

**13. Inicio de sesión del operador municipal.**

![Inicio de sesión del dashboard](13-dashboard-inicio-de-sesion.png)

**14. Resumen del día.** Solicitudes por decidir, servicios en terreno, alertas de pánico y multas.

![Resumen del día](14-dashboard-inicio.png)

**15. Bandeja de decisiones.** Solicitudes en tiempo real, ordenadas por prioridad, con su riesgo y su estado.

![Bandeja de decisiones](15-dashboard-bandeja.png)

**16. Mapa de riesgo por calle.** Los 2.278 tramos de calle de Santiago Centro pintados según su riesgo para la hora elegida.

![Mapa de riesgo por calle](16-dashboard-mapa-riesgo-por-calle.png)

**17. Detalle de una solicitud pendiente.** Decisión municipal, cambio de horario, riesgo explicado, calles con más carga y área en el mapa.

![Detalle de una solicitud pendiente](17-dashboard-detalle-solicitud.png)

**18. Multas.** Infracciones cursadas en terreno, con permiso y sin permiso.

![Multas](18-dashboard-multas.png)

**19. Reportería.** Indicadores del período e historial de solicitudes, con descarga en Excel y PDF.

![Reportería](19-dashboard-reporteria.png)

### App del supervisor

**20. Escanear permiso.** El inspector escanea el QR del chofer o ingresa el código del permiso.

<img src="20-supervisor-escanear.png" alt="Escanear permiso" width="300">

**21. Detalle del permiso.** Vigencia, validación de patente, datos del permiso y vehículos, con acceso a la inspección y a registrar una multa. En la captura el permiso está aprobado para el día siguiente, por eso aparece como no vigente.

<img src="21-supervisor-permiso.png" alt="Detalle del permiso en terreno" width="300">

**22. Inspección en terreno.** Checklist de señalética, equipo de protección, operarios y patentes, con su resultado.

<img src="22-supervisor-inspeccion.png" alt="Inspección en terreno" width="300">

**23. Multas de la comuna.**

<img src="23-supervisor-multas.png" alt="Multas de la comuna" width="300">

**24. Registrar una multa sin permiso.** RUT del infractor, tipo de infracción, observación, foto y ubicación GPS.

<img src="24-supervisor-nueva-multa.png" alt="Registrar multa" width="300">
