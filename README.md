# Adrisoft Legal

Portal estático en Vercel para alojar las políticas de privacidad, avisos legales y el archivo raíz `app-ads.txt` de todas las apps de **Adrisoft**.

## Estructura

- `/` → Índice de apps de Adrisoft
- `/app-ads.txt` → Verificación de Google AdMob para todas las apps de la cuenta (`pub-9144935432934856`)
- `/dividy/privacy` → Política de privacidad de **Dividy**
- `/dividy/terms` → Aviso legal y términos de **Dividy**
- `/nocturno/privacy` → Política de privacidad de **Nocturno**
- `/nocturno/terms` → Aviso legal y términos de **Nocturno**

## Añadir una nueva app

1. Crea `<nombre-app>/privacy/index.html` y `<nombre-app>/terms/index.html`.
2. Añade una tarjeta en `index.html`.
3. Haz `git push`: Vercel despliega automáticamente en segundos.
