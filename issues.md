# HISTORIAS DE USUARIO
## Proyecto: ElevenLabs Clone - Sistema de Generación de Audio con IA

**Fecha:** Octubre 10, 2025  
**Versión:** 1.0

---

# [HU-001] Panel de Historial de Audio con Filtros Avanzados

## 📖 Historia de Usuario

**Como** usuario de la plataforma de generación de audio  
**Quiero** ver y filtrar todos los audios que he generado con opciones avanzadas  
**Para** encontrar fácilmente audios anteriores, reproducirlos, descargarlos y gestionar mi historial de manera eficiente

---

## 🔁 Flujo Esperado

1. El usuario accede a la sección de historial desde cualquier servicio (Text-to-Speech, Voice Conversion, Sound Effects)
2. El sistema muestra todos los audios generados ordenados por fecha (más recientes primero)
3. El usuario puede aplicar filtros para:
   - Seleccionar un servicio específico (StyleTTS2, Seed-VC, Make-An-Audio)
   - Filtrar por rango de fechas (desde-hasta)
   - Buscar por nombre de voz utilizada
   - Buscar por texto generado
   - Ver solo audios exitosos o fallidos
4. El sistema consume el endpoint `/api/v1/audio/history` con parámetros de filtro
5. El backend consulta la tabla `GeneratedAudioClip` aplicando los filtros
6. Se retorna una lista paginada con máximo 20 resultados por página
7. El usuario puede:
   - Reproducir el audio directamente desde el historial
   - Descargar el archivo de audio
   - Ver detalles (fecha, hora, voz usada, servicio, estado)
8. El usuario puede navegar entre páginas de resultados

---

## ✅ Criterios de Aceptación

### 1. 🔍 Estructura y lógica del servicio

- [ ] Se expone un endpoint GET `/api/v1/audio/history` con parámetros opcionales
- [ ] Se valida que el usuario esté autenticado
- [ ] Solo se muestran audios del usuario autenticado
- [ ] Se implementa paginación (límite de 20 resultados por página)

### 2. 📆 Parámetros de Filtro Soportados

El endpoint debe aceptar los siguientes query parameters opcionales:

- `page` (número): Página actual (default: 1)
- `limit` (número): Resultados por página (default: 20, max: 50)
- `service` (string): Filtrar por servicio ("styletts2" | "seedvc" | "make-an-audio")
- `voice` (string): Filtrar por ID de voz utilizada
- `dateFrom` (string): Fecha inicial en formato YYYY-MM-DD
- `dateTo` (string): Fecha final en formato YYYY-MM-DD
- `search` (string): Búsqueda de texto en el campo `text`
- `status` (string): Filtrar por estado ("success" | "failed" | "all", default: "all")
- `sortBy` (string): Campo para ordenar ("createdAt" | "service", default: "createdAt")
- `sortOrder` (string): Orden ("asc" | "desc", default: "desc")

### 3. 📊 Estructura de la Respuesta

- [ ] Se responde con estructura JSON que incluye:
  - Lista de items (audios)
  - Información de paginación (página actual, total de páginas, etc.)
  - Filtros aplicados
  - Mensaje descriptivo del resultado

- [ ] Si no hay resultados, se retorna respuesta con array vacío y mensaje apropiado

### 4. 🎨 Interfaz de Usuario

- [ ] Se muestra un panel con todos los filtros accesibles
- [ ] Los filtros se aplican en tiempo real
- [ ] Se muestra un indicador de carga mientras se obtienen resultados
- [ ] Cada item del historial muestra:
  - Texto generado (truncado si es muy largo)
  - Nombre de la voz y su color identificador
  - Fecha y hora relativa (ej: "Today", "2:30 PM")
  - Servicio utilizado
  - Estado (exitoso/fallido)
- [ ] Botones de acción al hacer hover: reproducir y descargar
- [ ] Controles de paginación en la parte inferior
- [ ] Contador de resultados totales

---

## 🧪 Casos de Prueba Funcional

### ✅ Caso 1: Consulta básica sin filtros

- **Precondición:** El usuario está autenticado y tiene audios generados
- **Acción:** Ejecutar `GET /api/v1/audio/history`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Se retornan máximo 20 audios
  - Ordenados por fecha descendente (más recientes primero)
  - Incluye información de paginación

### ✅ Caso 2: Filtro por servicio

- **Precondición:** El usuario tiene audios de diferentes servicios
- **Acción:** Ejecutar `GET /api/v1/audio/history?service=styletts2`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Solo se retornan audios del servicio "styletts2"

### ✅ Caso 3: Filtro por rango de fechas

- **Precondición:** El usuario tiene audios de diferentes fechas
- **Acción:** Ejecutar `GET /api/v1/audio/history?dateFrom=2025-10-01&dateTo=2025-10-10`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Solo audios entre las fechas especificadas

### ✅ Caso 4: Búsqueda por texto

- **Precondición:** El usuario tiene audios con diferentes textos
- **Acción:** Ejecutar `GET /api/v1/audio/history?search=hello`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Solo audios cuyo campo `text` contiene "hello"

### ✅ Caso 5: Paginación

- **Precondición:** El usuario tiene más de 20 audios
- **Acción:** Ejecutar `GET /api/v1/audio/history?page=2&limit=10`
- **Resultado esperado:**
  - Retorna items 11-20
  - Información de paginación correcta

### ❌ Caso 6: Usuario no autenticado

- **Precondición:** No hay sesión activa
- **Acción:** Ejecutar `GET /api/v1/audio/history`
- **Resultado esperado:**
  - Código HTTP 401 Unauthorized
  - Mensaje: "Usuario no autenticado"

### ❌ Caso 7: Parámetros inválidos

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `GET /api/v1/audio/history?page=-1`
- **Resultado esperado:**
  - Código HTTP 400 Bad Request
  - Mensaje descriptivo del error

---

## ✅ Definición de Hecho

### 📦 Alcance Funcional

- [ ] El endpoint retorna audios filtrados correctamente según parámetros
- [ ] La paginación funciona correctamente
- [ ] Solo se muestran audios del usuario autenticado
- [ ] Todos los filtros son combinables entre sí
- [ ] URLs de audio son válidas y accesibles

### 🧪 Pruebas Completadas

- [ ] Pruebas unitarias del endpoint con todos los filtros
- [ ] Pruebas de paginación con diferentes límites
- [ ] Pruebas de búsqueda case-insensitive
- [ ] Pruebas de autorización (solo ver propios audios)
- [ ] Pruebas de validación de parámetros

### 📄 Documentación Técnica

- [ ] Endpoint documentado
- [ ] Ejemplos de uso para cada filtro
- [ ] Descripción de campos de entrada y salida
- [ ] Códigos de error posibles

### 🔐 Seguridad y Validación

- [ ] Validación de sesión en cada request
- [ ] Sanitización de parámetros de búsqueda
- [ ] Límite máximo de resultados por página (50)
- [ ] Solo audios del usuario autenticado son accesibles

---

# [HU-002] Sistema Completo de Gestión de Créditos

## 📖 Historia de Usuario

**Como** usuario de la plataforma de generación de audio  
**Quiero** gestionar mis créditos, ver mi balance, historial de consumo y poder recargar  
**Para** controlar mi uso de la plataforma y asegurarme de tener créditos suficientes para mis generaciones

---

## 🔁 Flujo Esperado

1. El usuario accede a su perfil o panel de créditos
2. El sistema muestra:
   - Balance actual de créditos
   - Historial de transacciones (consumos y recargas)
   - Opción para recargar créditos
3. Al generar audio:
   - Se verifica que tenga créditos suficientes
   - Se descuentan 50 créditos automáticamente
   - Se registra la transacción en el historial
4. Al recargar créditos:
   - Usuario selecciona paquete o monto
   - Se procesan los créditos
   - Se actualiza el balance
   - Se registra la transacción en el historial

---

## ✅ Criterios de Aceptación

### 1. 🔍 Endpoints Implementados

- [ ] `GET /api/v1/user/credits` - Ver balance actual
- [ ] `GET /api/v1/user/credits/history` - Ver historial de transacciones
- [ ] `POST /api/v1/user/credits/add` - Recargar créditos

### 2. 📊 Base de Datos

- [ ] Tabla `CreditTransaction` creada con campos:
  - ID de transacción
  - ID de usuario
  - Monto (positivo para recargas, negativo para consumos)
  - Tipo de transacción (purchase, usage, refund, bonus)
  - Descripción
  - Metadata adicional
  - Fecha de creación
- [ ] Relación con tabla `User` establecida

### 3. 🎯 Funcionalidades

- [ ] Validación de usuario autenticado en todos los endpoints
- [ ] Registro automático al consumir créditos
- [ ] Registro al recargar créditos
- [ ] Historial paginado con filtros por tipo
- [ ] Resumen estadístico (total comprado, total usado, balance actual)

### 4. 💳 Gestión de Transacciones

- [ ] Balance de créditos consultable en tiempo real
- [ ] Historial ordenado por fecha (más reciente primero)
- [ ] Cada transacción incluye:
  - Monto
  - Tipo
  - Descripción
  - Fecha y hora
- [ ] Transacciones atómicas (se completan o se revierten todas)

---

## 🧪 Casos de Prueba Funcional

### ✅ Caso 1: Consultar balance de créditos

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `GET /api/v1/user/credits`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Retorna balance actual de créditos
  - Incluye ID de usuario y timestamp

### ✅ Caso 2: Ver historial vacío

- **Precondición:** Usuario nuevo sin transacciones
- **Acción:** Ejecutar `GET /api/v1/user/credits/history`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Array de transacciones vacío
  - Mensaje: "No hay transacciones en el historial"

### ✅ Caso 3: Ver historial con transacciones

- **Precondición:** Usuario con historial de transacciones
- **Acción:** Ejecutar `GET /api/v1/user/credits/history`
- **Resultado esperado:**
  - Lista de transacciones ordenadas por fecha
  - Incluye información de paginación
  - Resumen estadístico (total comprado, usado, balance)

### ✅ Caso 4: Filtrar historial por tipo

- **Precondición:** Usuario con diferentes tipos de transacciones
- **Acción:** Ejecutar `GET /api/v1/user/credits/history?type=usage`
- **Resultado esperado:**
  - Solo transacciones de tipo "usage"
  - Otras transacciones no aparecen

### ✅ Caso 5: Recargar créditos exitosamente

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `POST /api/v1/user/credits/add` con monto válido
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Balance actualizado con el monto recargado
  - Transacción registrada en historial
  - Retorna nuevo balance y ID de transacción

### ✅ Caso 6: Generación de audio descuenta créditos

- **Precondición:** Usuario con créditos suficientes
- **Acción:** Generar un audio
- **Resultado esperado:**
  - Créditos descontados (50 por defecto)
  - Transacción de tipo "usage" registrada
  - Balance actualizado

### ❌ Caso 7: Usuario no autenticado

- **Precondición:** Sin sesión activa
- **Acción:** Ejecutar cualquier endpoint de créditos
- **Resultado esperado:**
  - Código HTTP 401 Unauthorized
  - Mensaje: "Usuario no autenticado"

### ❌ Caso 8: Recarga con monto inválido

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `POST /api/v1/user/credits/add` con monto < 100 o > 100000
- **Resultado esperado:**
  - Código HTTP 400 Bad Request
  - Mensaje de validación descriptivo

### ❌ Caso 9: Créditos insuficientes para generar

- **Precondición:** Usuario con menos de 50 créditos
- **Acción:** Intentar generar audio
- **Resultado esperado:**
  - Error indicando créditos insuficientes
  - No se crea el trabajo de generación

---

## ✅ Definición de Hecho

### 📦 Alcance Funcional

- [ ] Balance de créditos consultable en tiempo real
- [ ] Historial completo de transacciones disponible
- [ ] Recarga de créditos funcional
- [ ] Descuento automático al generar audio
- [ ] Todas las transacciones registradas correctamente

### 🧪 Pruebas Completadas

- [ ] Pruebas de consulta de balance
- [ ] Pruebas de historial con paginación
- [ ] Pruebas de recarga de créditos
- [ ] Pruebas de descuento automático
- [ ] Pruebas de transacciones atómicas
- [ ] Pruebas de validación de montos

### 📄 Documentación Técnica

- [ ] Endpoints documentados
- [ ] Esquema de base de datos documentado
- [ ] Tipos de transacciones definidos
- [ ] Ejemplos de uso incluidos

### 🔐 Seguridad y Validación

- [ ] Autenticación requerida en todos los endpoints
- [ ] Validación de montos (mínimo 100, máximo 100000)
- [ ] Transacciones atómicas (rollback en caso de error)
- [ ] Solo el usuario puede ver/modificar sus propios créditos

---

# [HU-003] Panel de Perfil y Configuración de Usuario

## 📖 Historia de Usuario

**Como** usuario registrado en la plataforma  
**Quiero** ver y actualizar mi información de perfil, cambiar mi contraseña y ver mis estadísticas de uso  
**Para** mantener mi cuenta actualizada, segura y conocer mi actividad en la plataforma

---

## 🔁 Flujo Esperado

1. El usuario accede a su panel de perfil
2. El sistema muestra:
   - Información personal (nombre, email)
   - Estadísticas de uso (audios generados, créditos usados, etc.)
   - Fecha de registro
   - Opciones para editar perfil
3. El usuario puede:
   - Actualizar su nombre
   - Actualizar su email (con validación de disponibilidad)
   - Cambiar su contraseña (validando la actual)
   - Ver estadísticas detalladas de uso
4. Al guardar cambios:
   - Se validan los datos
   - Se actualiza la información
   - Se muestra mensaje de confirmación

---

## ✅ Criterios de Aceptación

### 1. 🔍 Endpoints Implementados

- [ ] `GET /api/v1/user/profile` - Obtener datos del perfil
- [ ] `PATCH /api/v1/user/profile` - Actualizar perfil (nombre, email)
- [ ] `POST /api/v1/user/change-password` - Cambiar contraseña
- [ ] `GET /api/v1/user/stats` - Obtener estadísticas de uso

### 2. 🎯 Funcionalidades del Perfil

- [ ] Ver información actual del usuario:
  - Nombre
  - Email
  - Fecha de registro
  - Balance de créditos
  - Estado de verificación de email
- [ ] Actualizar nombre (mínimo 2 caracteres, máximo 100)
- [ ] Actualizar email con validaciones:
  - Formato de email válido
  - Email no esté en uso por otro usuario
- [ ] Mostrar fecha de última actualización

### 3. 🔐 Cambio de Contraseña

- [ ] Validar contraseña actual antes de cambiar
- [ ] Nueva contraseña debe cumplir requisitos:
  - Mínimo 8 caracteres
  - Al menos una letra mayúscula
  - Al menos una letra minúscula
  - Al menos un número
- [ ] Confirmar nueva contraseña (deben coincidir)
- [ ] Hash seguro de contraseñas (bcrypt)
- [ ] Mensaje de confirmación tras cambio exitoso

### 4. 📊 Estadísticas de Uso

- [ ] Total de audios generados
- [ ] Audios por servicio (StyleTTS2, Seed-VC, Make-An-Audio)
- [ ] Total de créditos usados
- [ ] Créditos promedio por generación
- [ ] Voces más utilizadas (top 5)
- [ ] Actividad reciente (últimos 7 días)
- [ ] Gráficos o visualizaciones de datos

---

## 🧪 Casos de Prueba Funcional

### ✅ Caso 1: Obtener perfil del usuario

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `GET /api/v1/user/profile`
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Retorna toda la información del perfil
  - Incluye nombre, email, créditos, fechas

### ✅ Caso 2: Actualizar nombre

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `PATCH /api/v1/user/profile` con nuevo nombre
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Nombre actualizado en la base de datos
  - Mensaje de confirmación

### ✅ Caso 3: Actualizar email válido

- **Precondición:** Usuario autenticado, email no en uso
- **Acción:** Ejecutar `PATCH /api/v1/user/profile` con nuevo email
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Email actualizado
  - Se marca como no verificado (requiere verificación)

### ✅ Caso 4: Cambiar contraseña exitosamente

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar `POST /api/v1/user/change-password` con:
  - Contraseña actual correcta
  - Nueva contraseña válida
  - Confirmación de nueva contraseña
- **Resultado esperado:**
  - Código HTTP 200 OK
  - Contraseña actualizada
  - Hash generado correctamente

### ✅ Caso 5: Ver estadísticas de uso

- **Precondición:** Usuario con historial de generaciones
- **Acción:** Ejecutar `GET /api/v1/user/stats`
- **Resultado esperado:**
  - Total de audios generados
  - Desglose por servicio
  - Créditos consumidos
  - Voces más usadas

### ❌ Caso 6: Actualizar con email ya existente

- **Precondición:** Otro usuario ya tiene ese email
- **Acción:** Intentar actualizar perfil con email duplicado
- **Resultado esperado:**
  - Código HTTP 409 Conflict
  - Mensaje: "El email ya está en uso"

### ❌ Caso 7: Cambiar contraseña con actual incorrecta

- **Precondición:** Usuario autenticado
- **Acción:** Ejecutar cambio de contraseña con contraseña actual incorrecta
- **Resultado esperado:**
  - Código HTTP 401 Unauthorized
  - Mensaje: "Contraseña actual incorrecta"

### ❌ Caso 8: Nueva contraseña no cumple requisitos

- **Precondición:** Usuario autenticado
- **Acción:** Intentar cambiar a contraseña débil (ej: "123")
- **Resultado esperado:**
  - Código HTTP 400 Bad Request
  - Mensaje descriptivo de requisitos

### ❌ Caso 9: Usuario no autenticado

- **Precondición:** Sin sesión activa
- **Acción:** Ejecutar cualquier endpoint de perfil
- **Resultado esperado:**
  - Código HTTP 401 Unauthorized

### ❌ Caso 10: Nombre demasiado corto

- **Precondición:** Usuario autenticado
- **Acción:** Actualizar nombre con 1 carácter
- **Resultado esperado:**
  - Código HTTP 400 Bad Request
  - Mensaje de validación

---

## ✅ Definición de Hecho

### 📦 Alcance Funcional

- [ ] Visualización completa del perfil
- [ ] Actualización de nombre y email
- [ ] Cambio de contraseña seguro
- [ ] Estadísticas de uso detalladas
- [ ] Validaciones de seguridad implementadas

### 🧪 Pruebas Completadas

- [ ] Pruebas de obtención de perfil
- [ ] Pruebas de actualización de datos
- [ ] Pruebas de validación de email duplicado
- [ ] Pruebas de cambio de contraseña
- [ ] Pruebas de validación de contraseñas débiles
- [ ] Pruebas de estadísticas

### 📄 Documentación Técnica

- [ ] Endpoints documentados
- [ ] Requisitos de contraseña especificados
- [ ] Validaciones de campos documentadas
- [ ] Ejemplos de uso incluidos

### 🔐 Seguridad y Validación

- [ ] Validación de contraseña actual al cambiar
- [ ] Hash seguro con bcrypt
- [ ] Validación de formato de email
- [ ] Verificación de email único
- [ ] Sanitización de inputs
- [ ] Solo el usuario puede ver/editar su propio perfil
