# ELEVENLABS-CLON
En este proyecto se construyó un clon de ElevenLabs con texto a voz, conversión de voz y generación de audio. En lugar de servicios API externos, alojarás tú mismo tres modelos de IA (StyleTTS2, Seed-VC y Make-An-Audio) desde GitHub, los ajustarás a voces específicas, luego los containerizarás con Docker y expondrás endpoints de inferencia mediante FastAPI. El backend de IA se construirá usando Python y PyTorch. Crearás una aplicación Next.js donde los usuarios podrán usar los modelos de IA para generar audio, también cambiar entre voces y ver archivos de audio generados anteriormente, almacenados en un bucket S3. El proyecto incluye autenticación de usuarios, un sistema de créditos y una cola Inngest para prevenir la sobrecarga del servidor que aloja los modelos de IA. La aplicación web está construida sobre el T3 Stack con Next.js, React, Tailwind y Auth.js. Desde el proceso de desarrollo hasta el despliegue.

🔊 Síntesis de texto a voz con StyleTTS2
🎭 Conversión de voz con Seed-VC
🎵 Generación de audio desde texto con Make-An-Audio
🤖 Capacidades de ajuste fino de voz personalizada
🐳 Containerización Docker de modelos de IA
🚀 Endpoints de backend FastAPI
📊 Sistema de gestión de créditos de usuario
🔄 Cola Inngest para prevenir sobrecarga del servidor
💾 AWS S3 para almacenamiento de archivos de audio
👥 Múltiples modelos de voz pre-entrenados
📱 Interfaz web Next.js responsive
🔐 Autenticación de usuarios con Auth.js
🎛 Selector de voces
📝 Historial de audio generado
🎨 UI moderna con Tailwind CSS
