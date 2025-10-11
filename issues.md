# HISTORIAS DE USUARIO BASADAS EN FUNCIONALIDADES EXISTENTES
## Proyecto: ElevenLabs Clone - Documentación de Features Implementadas

---

# [HU-001] Generación de Audio con Text-to-Speech

## 📖 Historia de Usuario

**Como** usuario de la plataforma  
**Quiero** convertir texto escrito en audio hablado seleccionando una voz  
**Para** crear audios personalizados sin necesidad de grabar mi propia voz

---

## 🔁 Flujo Esperado

1. Usuario accede a la sección "Text-to-Speech"
2. Ingresa el texto que desea convertir a audio
3. Selecciona una voz de las disponibles (voice selector)
4. Presiona botón "Generar"
5. Sistema valida que el usuario tenga créditos suficientes
6. Se crea un trabajo en la cola de Inngest
7. El backend llama a la API de StyleTTS2
8. Se descuentan 50 créditos del usuario
9. Audio generado se sube a S3
10. Usuario recibe URL del audio y puede reproducirlo/descargarlo

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend (Server Actions)

**Archivo:** `src/actions/generate-speech.ts`

- [ ] Función `generateTextToSpeech(text: string, voice: string)` implementada
- [ ] Validación de autenticación de usuario
- [ ] Creación de registro en BD (`generatedAudioClip`)
- [ ] Envío de evento a cola Inngest
- [ ] Integración con StyleTTS2 API
- [ ] Descuento de 50 créditos por generación
- [ ] Sistema de throttling (máximo 3 generaciones por minuto)

### 2. 🎯 Procesamiento Asíncrono

**Archivo:** `src/inngest/functions.ts`

- [ ] Worker de Inngest configurado
- [ ] Reintentos automáticos (2 reintentos)
- [ ] Throttle por usuario (3/minuto)
- [ ] Llamada a API externa (StyleTTS2)
- [ ] Manejo de errores y marcado de fallos
- [ ] Subida de audio a S3 con key único
- [ ] Actualización de registro con URL del audio

### 3. 📊 Base de Datos

**Archivo:** `prisma/schema.prisma`

Modelo `GeneratedAudioClip`:
- [ ] Campo `id` (identificador único)
- [ ] Campo `userId` (relación con User)
- [ ] Campo `text` (texto ingresado)
- [ ] Campo `voice` (voz seleccionada)
- [ ] Campo `s3Key` (ubicación en S3)
- [ ] Campo `failed` (estado de generación)
- [ ] Campo `service` (tipo: "styletts2")
- [ ] Campo `createdAt` (timestamp)

### 4. 🎨 Interfaz de Usuario

**Archivos identificados:**
- `src/app/speech-synthesis/text-to-speech/page.tsx` (página principal)
- `src/components/client/speech-synthesis/text-to-speech-editor.tsx` (editor)
- `src/components/client/voice-selector.tsx` (selector de voces)

- [ ] Input de texto para escribir contenido
- [ ] Selector de voces con preview visual
- [ ] Botón de generar audio
- [ ] Indicador de proceso de generación
- [ ] Reproducción del audio generado
- [ ] Descarga del archivo de audio

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Generación exitosa de audio
- **Precondición:** Usuario autenticado con >50 créditos
- **Acción:** Ingresar texto, seleccionar voz, generar
- **Resultado esperado:** Audio generado, -50 créditos, archivo en S3

### ✅ Caso 2: Usuario sin créditos suficientes
- **Precondición:** Usuario con <50 créditos
- **Acción:** Intentar generar audio
- **Resultado esperado:** Error, no se crea trabajo

### ✅ Caso 3: Throttling activado
- **Precondición:** Usuario ya generó 3 audios en 1 minuto
- **Acción:** Intentar generar 4to audio
- **Resultado esperado:** Alerta de throttle mostrada

### ✅ Caso 4: Error en API externa
- **Precondición:** API StyleTTS2 no responde
- **Acción:** Generar audio
- **Resultado esperado:** Registro marcado como `failed: true`, reintentos

---

## ✅ Definición de Hecho

- [ ] Server action implementada y funcional
- [ ] Worker de Inngest procesando trabajos
- [ ] Integración con StyleTTS2 API activa
- [ ] Sistema de créditos descontando correctamente
- [ ] Archivos subidos a S3
- [ ] UI permitiendo generación y reproducción
- [ ] Manejo de errores implementado

---

# [HU-002] Conversión de Voz (Voice-to-Voice)

## 📖 Historia de Usuario

**Como** usuario  
**Quiero** subir un audio con mi voz y convertirlo a otra voz  
**Para** transformar grabaciones existentes con diferentes voces

---

## 🔁 Flujo Esperado

1. Usuario accede a "Speech-to-Speech"
2. Sube archivo de audio (MP3 o WAV)
3. Sistema genera URL de subida pre-firmada a S3
4. Audio se sube directamente a S3 desde cliente
5. Usuario selecciona voz de destino
6. Presiona "Convertir"
7. Sistema envía trabajo a Seed-VC
8. Se descuentan 50 créditos
9. Audio convertido se guarda en S3
10. Usuario puede reproducir resultado

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend (Server Actions)

**Archivo:** `src/actions/generate-speech.ts`

- [ ] Función `generateSpeechToSpeech(originalVoiceS3Key, voice)` implementada
- [ ] Función `generateUploadUrl(fileType)` para subida segura
- [ ] Validación de tipos de archivo (solo MP3 y WAV)
- [ ] Generación de presigned URL de S3
- [ ] Integración con Seed-VC API

### 2. 🎯 Subida de Archivos

**Archivo:** `src/lib/s3.ts`

- [ ] Cliente S3 configurado con credenciales AWS
- [ ] Función `getUploadUrl()` genera URL pre-firmada
- [ ] Clave única generada con UUID
- [ ] Validación de Content-Type
- [ ] Expiración de URL (1 hora)

### 3. 📊 Base de Datos

Modelo `GeneratedAudioClip`:
- [ ] Campo `originalVoiceS3Key` (audio original subido)
- [ ] Campo `s3Key` (audio convertido)
- [ ] Campo `service` = "seedvc"

### 4. 🎨 Interfaz

**Archivos:**
- `src/app/speech-synthesis/speech-to-speech/page.tsx`
- Componente de upload de audio

- [ ] Área de arrastre (drag & drop) para archivos
- [ ] Validación de formato en cliente
- [ ] Progress bar de subida
- [ ] Preview del audio original
- [ ] Selector de voz destino
- [ ] Reproducción de resultado

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Subir y convertir audio
- **Precondición:** Usuario con >50 créditos, archivo MP3 válido
- **Acción:** Subir audio, seleccionar voz, convertir
- **Resultado esperado:** Audio convertido generado

### ✅ Caso 2: Archivo no permitido
- **Precondición:** Usuario intenta subir .mp4
- **Acción:** Seleccionar archivo .mp4
- **Resultado esperado:** Error "Solo MP3 y WAV permitidos"

### ✅ Caso 3: URL pre-firmada expirada
- **Precondición:** URL generada hace >1 hora
- **Acción:** Intentar usar URL
- **Resultado esperado:** Error 403, se genera nueva URL

---

## ✅ Definición de Hecho

- [ ] Subida directa a S3 funcional
- [ ] Validación de formatos implementada
- [ ] Conversión de voz operativa
- [ ] Integración con Seed-VC API
- [ ] URLs pre-firmadas con expiración

---

# [HU-003] Generación de Efectos de Sonido

## 📖 Historia de Usuario

**Como** usuario  
**Quiero** generar efectos de sonido desde descripciones de texto  
**Para** crear audio efectos personalizados sin grabar

---

## 🔁 Flujo Esperado

1. Usuario accede a "Sound Effects"
2. Escribe descripción del sonido deseado (ej: "trueno en tormenta")
3. Presiona "Generar"
4. Sistema envía prompt a Make-An-Audio API
5. Se descuentan 50 créditos
6. Efecto de sonido se genera y guarda en S3
7. Usuario reproduce y descarga

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend

**Archivo:** `src/actions/generate-speech.ts`

- [ ] Función `generateSoundEffect(prompt: string)` implementada
- [ ] Integración con Make-An-Audio API
- [ ] Procesamiento mediante Inngest
- [ ] Descuento de créditos

### 2. 🎯 Worker de Inngest

**Archivo:** `src/inngest/functions.ts`

- [ ] Detección de servicio "make-an-audio"
- [ ] Llamada a API externa con prompt
- [ ] Procesamiento de respuesta
- [ ] Almacenamiento en S3

### 3. 📊 Base de Datos

- [ ] Campo `text` usado para almacenar prompt
- [ ] Campo `service` = "make-an-audio"
- [ ] Sin campo `voice` (no aplica)

### 4. 🎨 Interfaz

**Archivos:**
- `src/app/sound-effects/`
- Componente de generación de SFX

- [ ] Input para descripción del sonido
- [ ] Ejemplos de prompts sugeridos
- [ ] Botón de generación
- [ ] Historial de efectos generados

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Generar efecto de sonido
- **Acción:** Prompt "lluvia intensa"
- **Resultado esperado:** Audio de lluvia generado

### ✅ Caso 2: Prompt vacío
- **Acción:** Intentar generar sin texto
- **Resultado esperado:** Error de validación

---

## ✅ Definición de Hecho

- [ ] Generación desde texto funcional
- [ ] Integración con Make-An-Audio
- [ ] Historial de efectos disponible

---

# [HU-004] Sistema de Autenticación

## 📖 Historia de Usuario

**Como** visitante de la plataforma  
**Quiero** registrarme y autenticarme de forma segura  
**Para** acceder a las funcionalidades de generación de audio

---

## 🔁 Flujo Esperado

1. Usuario accede a página de login/registro
2. Puede registrarse con email y contraseña
3. O iniciar sesión con cuenta existente
4. Contraseña se hashea con seguridad
5. Se crea sesión con Auth.js
6. Usuario es redirigido a la aplicación
7. Sesión se mantiene entre navegaciones

---

## ✅ Criterios de Aceptación

### 1. 🔍 Endpoints de Autenticación

**Archivo:** `src/app/api/auth/[...nextauth]/route.ts`

- [ ] Endpoint `/api/auth/*` (NextAuth catch-all)
- [ ] Manejo de callbacks de autenticación
- [ ] Endpoints generados automáticamente:
  - `/api/auth/signin` - Página de login
  - `/api/auth/signout` - Cerrar sesión
  - `/api/auth/session` - Obtener sesión actual
  - `/api/auth/csrf` - Token CSRF
  - `/api/auth/providers` - Listar providers

### 2. 🔧 Backend

**Archivo:** `src/server/auth.ts`

- [ ] Auth.js (NextAuth) configurado
- [ ] Provider de credenciales implementado
- [ ] Hash de contraseñas (bcrypt asumido)
- [ ] Sesiones persistentes
- [ ] Middleware de autenticación

### 3. 📊 Base de Datos

**Archivo:** `prisma/schema.prisma`

Modelo `User`:
- [ ] Campo `email` (único)
- [ ] Campo `password` (hasheado)
- [ ] Campo `name` (opcional)
- [ ] Campo `credits` (default: 10000)

Modelos Auth.js:
- [ ] `Account` (para providers)
- [ ] `Session` (sesiones activas)
- [ ] `VerificationToken` (verificación email)

### 4. 🎨 Interfaz

**Archivos:**
- `src/app/sign-in/page.tsx`
- `src/app/sign-up/page.tsx`

- [ ] Formulario de login
- [ ] Formulario de registro
- [ ] Validación de campos
- [ ] Manejo de errores (credenciales inválidas)
- [ ] Redirección tras login exitoso

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Registro exitoso
- **Acción:** Registrar con email y password válidos
- **Resultado esperado:** Usuario creado con 10000 créditos

### ✅ Caso 2: Email duplicado
- **Acción:** Registrar con email existente
- **Resultado esperado:** Error "Email ya en uso"

### ✅ Caso 3: Login correcto
- **Acción:** Login con credenciales correctas
- **Resultado esperado:** Sesión creada, redirigido a /app

### ❌ Caso 4: Credenciales incorrectas
- **Acción:** Login con password incorrecta
- **Resultado esperado:** Error "Credenciales inválidas"

---

## ✅ Definición de Hecho

- [ ] Registro funcional
- [ ] Login funcional
- [ ] Contraseñas hasheadas
- [ ] Sesiones persistentes
- [ ] Protección de rutas privadas

---

# [HU-005] Visualización de Historial de Audios

## 📖 Historia de Usuario

**Como** usuario autenticado  
**Quiero** ver todos los audios que he generado previamente  
**Para** acceder rápidamente a mis creaciones anteriores

---

## 🔁 Flujo Esperado

1. Usuario accede a pestaña "History" en cualquier servicio
2. Sistema carga audios del usuario desde BD
3. Audios se agrupan por fecha (Today, Yesterday, etc.)
4. Usuario puede:
   - Ver texto/prompt de cada audio
   - Ver voz utilizada
   - Reproducir audio inline
   - Descargar audio
5. Barra de búsqueda permite filtrar por texto
6. Scroll infinito o paginación

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend

**Archivos identificados:**
- Server-side rendering en páginas de servicios
- Consultas Prisma para obtener audios del usuario

- [ ] Query a BD filtrando por `userId`
- [ ] Ordenamiento por fecha descendente
- [ ] Generación de URLs pre-firmadas de S3
- [ ] Agrupación por fecha

### 2. 🎨 Interfaz

**Archivo:** `src/components/client/speech-synthesis/history-panel.tsx`

- [ ] Componente `HistoryPanel` implementado
- [ ] Props: `service`, `searchQuery`, `historyItems`
- [ ] Input de búsqueda en tiempo real
- [ ] Agrupación visual por fecha
- [ ] Items con hover effects
- [ ] Botones de reproducir y descargar
- [ ] Indicador de voz con color (gradient)
- [ ] Timestamps formateados

### 3. 📊 Funcionalidades

**Archivo:** `src/lib/history.ts` (asumido)

- [ ] Búsqueda por título/texto
- [ ] Filtrado por servicio
- [ ] Formato de fechas relativas (Today, Yesterday)
- [ ] Formato de hora (12h format)

### 4. 🎵 Reproducción

**Archivo:** `src/stores/audio-store.ts`

- [ ] Store Zustand para manejo de audio
- [ ] Función `playAudio()` global
- [ ] Estado del reproductor compartido

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Ver historial con audios
- **Precondición:** Usuario con audios generados
- **Acción:** Acceder a pestaña History
- **Resultado esperado:** Lista de audios agrupados por fecha

### ✅ Caso 2: Historial vacío
- **Precondición:** Usuario sin audios
- **Acción:** Acceder a History
- **Resultado esperado:** Mensaje "No history items yet"

### ✅ Caso 3: Buscar en historial
- **Acción:** Escribir "hello" en barra de búsqueda
- **Resultado esperado:** Solo audios con "hello" en texto/voz

### ✅ Caso 4: Reproducir desde historial
- **Acción:** Click en botón play de un audio
- **Resultado esperado:** Audio se reproduce globalmente

---

## ✅ Definición de Hecho

- [ ] Lista de audios por usuario funcional
- [ ] Búsqueda en tiempo real implementada
- [ ] Agrupación por fecha visual
- [ ] Reproducción integrada con store global
- [ ] Descarga de archivos funcional

---

# [HU-006] Gestión Básica de Créditos

## 📖 Historia de Usuario

**Como** usuario  
**Quiero** que el sistema gestione automáticamente mis créditos  
**Para** poder generar audios sin preocuparme por cálculos manuales

---

## 🔁 Flujo Esperado

1. Usuario nuevo recibe 10,000 créditos iniciales
2. Cada generación de audio consume 50 créditos
3. Sistema valida créditos antes de generar
4. Créditos se descuentan automáticamente tras generación exitosa
5. Usuario puede ver balance actual (asumido en UI)

---

## ✅ Criterios de Aceptación

### 1. 📊 Base de Datos

**Archivo:** `prisma/schema.prisma`

Modelo `User`:
- [ ] Campo `credits` (Int, default: 10000)

### 2. 🔍 Lógica de Negocio

**Archivo:** `src/inngest/functions.ts`

- [ ] Step "deduct-credits" en worker
- [ ] Decremento de 50 créditos por generación
- [ ] Operación atómica en BD
- [ ] Se ejecuta solo tras generación exitosa

### 3. 🎯 Funcionalidades

- [ ] Créditos iniciales al registrarse (10,000)
- [ ] Descuento automático (-50 por audio)
- [ ] Validación implícita (no generar si insufficient)

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Usuario nuevo
- **Acción:** Registrarse
- **Resultado esperado:** User.credits = 10000

### ✅ Caso 2: Generación descuenta créditos
- **Precondición:** Usuario con 1000 créditos
- **Acción:** Generar audio exitosamente
- **Resultado esperado:** User.credits = 950

### ✅ Caso 3: Fallo no descuenta
- **Precondición:** Generación falla
- **Acción:** Error en API
- **Resultado esperado:** Créditos no descontados

---

## ✅ Definición de Hecho

- [ ] Sistema de créditos básico funcional
- [ ] Descuento automático implementado
- [ ] Créditos iniciales configurados

---

# [HU-002] Conversión de Voz (Voice-to-Voice)

## 📖 Historia de Usuario

**Como** usuario  
**Quiero** subir un audio con mi voz y convertirlo a otra voz  
**Para** transformar grabaciones existentes con diferentes voces

---

## 🔁 Flujo Esperado

1. Usuario accede a "Speech-to-Speech"
2. Sube archivo de audio (MP3 o WAV)
3. Sistema genera URL de subida pre-firmada a S3
4. Audio se sube directamente a S3 desde cliente
5. Usuario selecciona voz de destino
6. Presiona "Convertir"
7. Sistema envía trabajo a Seed-VC
8. Se descuentan 50 créditos
9. Audio convertido se guarda en S3
10. Usuario puede reproducir resultado

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend (Server Actions)

**Archivo:** `src/actions/generate-speech.ts`

- [ ] Función `generateSpeechToSpeech(originalVoiceS3Key, voice)` implementada
- [ ] Función `generateUploadUrl(fileType)` para subida segura
- [ ] Validación de tipos de archivo (solo MP3 y WAV)
- [ ] Generación de presigned URL de S3
- [ ] Integración con Seed-VC API

### 2. 🎯 Subida de Archivos

**Archivo:** `src/lib/s3.ts`

- [ ] Cliente S3 configurado con credenciales AWS
- [ ] Función `getUploadUrl()` genera URL pre-firmada
- [ ] Clave única generada con UUID
- [ ] Validación de Content-Type
- [ ] Expiración de URL (1 hora)

### 3. 📊 Base de Datos

Modelo `GeneratedAudioClip`:
- [ ] Campo `originalVoiceS3Key` (audio original subido)
- [ ] Campo `s3Key` (audio convertido)
- [ ] Campo `service` = "seedvc"

### 4. 🎨 Interfaz

**Archivos:**
- `src/app/speech-synthesis/speech-to-speech/page.tsx`
- Componente de upload de audio

- [ ] Área de arrastre (drag & drop) para archivos
- [ ] Validación de formato en cliente
- [ ] Progress bar de subida
- [ ] Preview del audio original
- [ ] Selector de voz destino
- [ ] Reproducción de resultado

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Subir y convertir audio
- **Precondición:** Usuario con >50 créditos, archivo MP3 válido
- **Acción:** Subir audio, seleccionar voz, convertir
- **Resultado esperado:** Audio convertido generado

### ✅ Caso 2: Archivo no permitido
- **Precondición:** Usuario intenta subir .mp4
- **Acción:** Seleccionar archivo .mp4
- **Resultado esperado:** Error "Solo MP3 y WAV permitidos"

### ✅ Caso 3: URL pre-firmada expirada
- **Precondición:** URL generada hace >1 hora
- **Acción:** Intentar usar URL
- **Resultado esperado:** Error 403, se genera nueva URL

---

## ✅ Definición de Hecho

- [x] Subida directa a S3 funcional
- [x] Validación de formatos implementada
- [x] Conversión de voz operativa
- [x] Integración con Seed-VC API
- [x] URLs pre-firmadas con expiración

---

# [HU-003] Generación de Efectos de Sonido

## 📖 Historia de Usuario

**Como** usuario  
**Quiero** generar efectos de sonido desde descripciones de texto  
**Para** crear audio efectos personalizados sin grabar

---

## 🔁 Flujo Esperado

1. Usuario accede a "Sound Effects"
2. Escribe descripción del sonido deseado (ej: "trueno en tormenta")
3. Presiona "Generar"
4. Sistema envía prompt a Make-An-Audio API
5. Se descuentan 50 créditos
6. Efecto de sonido se genera y guarda en S3
7. Usuario reproduce y descarga

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend

**Archivo:** `src/actions/generate-speech.ts`

- [x] Función `generateSoundEffect(prompt: string)` implementada
- [x] Integración con Make-An-Audio API
- [x] Procesamiento mediante Inngest
- [x] Descuento de créditos

### 2. 🎯 Worker de Inngest

**Archivo:** `src/inngest/functions.ts`

- [x] Detección de servicio "make-an-audio"
- [x] Llamada a API externa con prompt
- [x] Procesamiento de respuesta
- [x] Almacenamiento en S3

### 3. 📊 Base de Datos

- [x] Campo `text` usado para almacenar prompt
- [x] Campo `service` = "make-an-audio"
- [x] Sin campo `voice` (no aplica)

### 4. 🎨 Interfaz

**Archivos:**
- `src/app/sound-effects/`
- Componente de generación de SFX

- [x] Input para descripción del sonido
- [x] Ejemplos de prompts sugeridos
- [x] Botón de generación
- [x] Historial de efectos generados

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Generar efecto de sonido
- **Acción:** Prompt "lluvia intensa"
- **Resultado esperado:** Audio de lluvia generado

### ✅ Caso 2: Prompt vacío
- **Acción:** Intentar generar sin texto
- **Resultado esperado:** Error de validación

---

## ✅ Definición de Hecho

- [x] Generación desde texto funcional
- [x] Integración con Make-An-Audio
- [x] Historial de efectos disponible

---

# [HU-004] Sistema de Autenticación

## 📖 Historia de Usuario

**Como** visitante de la plataforma  
**Quiero** registrarme y autenticarme de forma segura  
**Para** acceder a las funcionalidades de generación de audio

---

## 🔁 Flujo Esperado

1. Usuario accede a página de login/registro
2. Puede registrarse con email y contraseña
3. O iniciar sesión con cuenta existente
4. Contraseña se hashea con seguridad
5. Se crea sesión con Auth.js
6. Usuario es redirigido a la aplicación
7. Sesión se mantiene entre navegaciones

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend

**Archivo:** `src/server/auth.ts`

- [x] Auth.js (NextAuth) configurado
- [x] Provider de credenciales implementado
- [x] Hash de contraseñas (bcrypt asumido)
- [x] Sesiones persistentes
- [x] Middleware de autenticación

### 2. 📊 Base de Datos

**Archivo:** `prisma/schema.prisma`

Modelo `User`:
- [x] Campo `email` (único)
- [x] Campo `password` (hasheado)
- [x] Campo `name` (opcional)
- [x] Campo `credits` (default: 10000)

Modelos Auth.js:
- [x] `Account` (para providers)
- [x] `Session` (sesiones activas)
- [x] `VerificationToken` (verificación email)

### 3. 🎨 Interfaz

**Archivos:**
- `src/app/sign-in/page.tsx`
- `src/app/sign-up/page.tsx`

- [x] Formulario de login
- [x] Formulario de registro
- [x] Validación de campos
- [x] Manejo de errores (credenciales inválidas)
- [x] Redirección tras login exitoso

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Registro exitoso
- **Acción:** Registrar con email y password válidos
- **Resultado esperado:** Usuario creado con 10000 créditos

### ✅ Caso 2: Email duplicado
- **Acción:** Registrar con email existente
- **Resultado esperado:** Error "Email ya en uso"

### ✅ Caso 3: Login correcto
- **Acción:** Login con credenciales correctas
- **Resultado esperado:** Sesión creada, redirigido a /app

### ❌ Caso 4: Credenciales incorrectas
- **Acción:** Login con password incorrecta
- **Resultado esperado:** Error "Credenciales inválidas"

---

## ✅ Definición de Hecho

- [x] Registro funcional
- [x] Login funcional
- [x] Contraseñas hasheadas
- [x] Sesiones persistentes
- [x] Protección de rutas privadas

---

# [HU-005] Visualización de Historial de Audios

## 📖 Historia de Usuario

**Como** usuario autenticado  
**Quiero** ver todos los audios que he generado previamente  
**Para** acceder rápidamente a mis creaciones anteriores

---

## 🔁 Flujo Esperado

1. Usuario accede a pestaña "History" en cualquier servicio
2. Sistema carga audios del usuario desde BD
3. Audios se agrupan por fecha (Today, Yesterday, etc.)
4. Usuario puede:
   - Ver texto/prompt de cada audio
   - Ver voz utilizada
   - Reproducir audio inline
   - Descargar audio
5. Barra de búsqueda permite filtrar por texto
6. Scroll infinito o paginación

---

## ✅ Criterios de Aceptación

### 1. 🔍 Backend

**Archivos identificados:**
- Server-side rendering en páginas de servicios
- Consultas Prisma para obtener audios del usuario

- [x] Query a BD filtrando por `userId`
- [x] Ordenamiento por fecha descendente
- [x] Generación de URLs pre-firmadas de S3
- [x] Agrupación por fecha

### 2. 🎨 Interfaz

**Archivo:** `src/components/client/speech-synthesis/history-panel.tsx`

- [x] Componente `HistoryPanel` implementado
- [x] Props: `service`, `searchQuery`, `historyItems`
- [x] Input de búsqueda en tiempo real
- [x] Agrupación visual por fecha
- [x] Items con hover effects
- [x] Botones de reproducir y descargar
- [x] Indicador de voz con color (gradient)
- [x] Timestamps formateados

### 3. 📊 Funcionalidades

**Archivo:** `src/lib/history.ts` (asumido)

- [x] Búsqueda por título/texto
- [x] Filtrado por servicio
- [x] Formato de fechas relativas (Today, Yesterday)
- [x] Formato de hora (12h format)

### 4. 🎵 Reproducción

**Archivo:** `src/stores/audio-store.ts`

- [x] Store Zustand para manejo de audio
- [x] Función `playAudio()` global
- [x] Estado del reproductor compartido

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Ver historial con audios
- **Precondición:** Usuario con audios generados
- **Acción:** Acceder a pestaña History
- **Resultado esperado:** Lista de audios agrupados por fecha

### ✅ Caso 2: Historial vacío
- **Precondición:** Usuario sin audios
- **Acción:** Acceder a History
- **Resultado esperado:** Mensaje "No history items yet"

### ✅ Caso 3: Buscar en historial
- **Acción:** Escribir "hello" en barra de búsqueda
- **Resultado esperado:** Solo audios con "hello" en texto/voz

### ✅ Caso 4: Reproducir desde historial
- **Acción:** Click en botón play de un audio
- **Resultado esperado:** Audio se reproduce globalmente

---

## ✅ Definición de Hecho

- [x] Lista de audios por usuario funcional
- [x] Búsqueda en tiempo real implementada
- [x] Agrupación por fecha visual
- [x] Reproducción integrada con store global
- [x] Descarga de archivos funcional

---

# [HU-006] Gestión Básica de Créditos

## 📖 Historia de Usuario

**Como** usuario  
**Quiero** que el sistema gestione automáticamente mis créditos  
**Para** poder generar audios sin preocuparme por cálculos manuales

---

## 🔁 Flujo Esperado

1. Usuario nuevo recibe 10,000 créditos iniciales
2. Cada generación de audio consume 50 créditos
3. Sistema valida créditos antes de generar
4. Créditos se descuentan automáticamente tras generación exitosa
5. Usuario puede ver balance actual (asumido en UI)

---

## ✅ Criterios de Aceptación

### 1. 📊 Base de Datos

**Archivo:** `prisma/schema.prisma`

Modelo `User`:
- [x] Campo `credits` (Int, default: 10000)

### 2. 🔍 Lógica de Negocio

**Archivo:** `src/inngest/functions.ts`

- [x] Step "deduct-credits" en worker
- [x] Decremento de 50 créditos por generación
- [x] Operación atómica en BD
- [x] Se ejecuta solo tras generación exitosa

### 3. 🎯 Funcionalidades

- [x] Créditos iniciales al registrarse (10,000)
- [x] Descuento automático (-50 por audio)
- [x] Validación implícita (no generar si insufficient)

---

## 🧪 Casos de Prueba

### ✅ Caso 1: Usuario nuevo
- **Acción:** Registrarse
- **Resultado esperado:** User.credits = 10000

### ✅ Caso 2: Generación descuenta créditos
- **Precondición:** Usuario con 1000 créditos
- **Acción:** Generar audio exitosamente
- **Resultado esperado:** User.credits = 950

### ✅ Caso 3: Fallo no descuenta
- **Precondición:** Generación falla
- **Acción:** Error en API
- **Resultado esperado:** Créditos no descontados

---

## ✅ Definición de Hecho

- [x] Sistema de créditos básico funcional
- [x] Descuento automático implementado
- [x] Créditos iniciales configurados

