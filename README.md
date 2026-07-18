<div align="center">

<img src="./auri.png" width="170" alt="Auri, la mascota de Audix"/>

# 🎧 Audix AI

**Transforma audio, video y documentos en conocimiento accionable con IA.**

[🚀 Ver demo](https://komu-flow-magic.lovable.app/) · Acceso beta por invitación

![Estado](https://img.shields.io/badge/estado-beta%20privada-orange?style=flat-square)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![GPT--4](https://img.shields.io/badge/GPT--4-412991?style=flat-square&logo=openai&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)

</div>

> ⚠️ **El código fuente es privado.** Este repositorio documenta la arquitectura, las decisiones técnicas y el alcance del producto.

## ¿Qué es?

Audix AI es una plataforma de estudio con IA: subes cualquier contenido (audio, video, enlaces de YouTube, PDFs y más) y lo convierte en material de aprendizaje — transcripciones, traducciones a +50 idiomas, resúmenes, flashcards, quizzes y un chat contextual que responde sobre tu propio contenido.

## Funcionalidades

- **Transcripción** de alta precisión (Whisper), robusta ante ruido y acentos.
- **Procesamiento de video**: archivos locales y YouTube, con subtítulos y marcas de tiempo.
- **Chat con RAG** (Retrieval-Augmented Generation): preguntas y respuestas contextuales sobre el material propio de cada usuario.
- **Clases inteligentes**: rutas de aprendizaje personalizadas, flashcards y quizzes generados automáticamente.
- **Traducción de documentos** manteniendo formato, tablas e imágenes.
- **Exportación** a PDF, TXT, SRT y DOCX.

## Arquitectura

```
Usuario → Frontend (React + TypeScript)
        → Supabase (auth · Postgres · storage)
        → Pipeline multimedia (FFmpeg → Whisper)
        → Capa de IA (GPT-4 · embeddings · RAG)
        → Google Cloud (procesamiento y servicios)
```

**Decisiones técnicas clave:**

- Pipeline asíncrono para archivos pesados: FFmpeg normaliza el audio antes de Whisper, reduciendo errores de transcripción.
- RAG con embeddings por usuario: cada quien chatea solo con *su* contenido, con personalización del contexto.
- Supabase como backend integral (auth, Postgres, storage) para minimizar la carga operativa.

## Autor

**Axel Mestanza** — [LinkedIn](https://www.linkedin.com/in/axel-mestanza-920a071b9/) · [Perfil](https://github.com/axelsmith11)
