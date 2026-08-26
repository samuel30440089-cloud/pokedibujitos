# PokeDibujos comunitario

## Qué incluye
- Cuentas e inicio de sesión
- Dibujos almacenados en la nube
- Galería pública
- Likes
- Comentarios
- Dibujador integrado
- Compatible con GitHub Pages

## Configuración
1. Crea un proyecto en Supabase: https://supabase.com/
2. Abre SQL Editor.
3. Copia y ejecuta `supabase.sql`.
4. Ve a Storage y crea un bucket público llamado `drawings`.
5. En Project Settings > API copia la URL y la clave pública (publishable/anon).
6. Abre PokeDibujos y pega esos datos en "Conectar la comunidad".
7. Sube `index.html` a GitHub Pages.

NO pongas nunca una clave `service_role` o secret en el HTML.
