# NexoFit · Fase 2

Aplicación de entrenamiento y seguimiento. El código completo está en `index.html`.
La demo ficticia funciona sin cuenta y guarda sus datos solo en el navegador.
«Mi cuenta · Guardar online» usa Supabase Auth y PostgreSQL para registrar entrenamientos propios.

## Modelo

`modelo/00-NexoFit-EC-completo.json` contiene 29 entidades y 54 correspondencias.
Validado en el Editor E-R docente: «29 entidades y 54 correspondencias, sin avisos».
Editor: https://claude.ai/artifact/FZrMKiUaCnzcHdhkwUMNUW
Los otros siete JSON son vistas por bloques. Las entidades repetidas son referencias.

## Alcance online

Entrenamiento libre: una serie bilateral por entrada, varios ejercicios, historial privado.
La planificación, el entrenador, nutrición, modalidades y catálogo propio se demuestran en la demo local.
No se copian perfiles ficticios a Supabase. Los tokens de acceso se mantienen solo en memoria.
La clave publishable identifica el proyecto; no es una contraseña ni concede acceso a datos personales.

## Cambio en directo

Solicitar un cambio mediante prompt, revisar el diff de `index.html`, guardar un commit y enviarlo a main.
Esperar a que GitHub Pages complete la publicación y recargar la misma URL.
No publicar contraseñas, archivos .env, Secrets ni datos reales.
