# Configurar Google y Supabase (proyecto de desarrollo)

Se hace desde el navegador del teléfono. No pegues claves ni secretos en el chat ni en el repositorio.

## 1. Supabase: proyecto y base
1. En supabase.com creá un proyecto gratis. Guardá la contraseña de la base para vos.
2. **SQL Editor** > New query: pegá todo `supabase/schema.sql` (está dentro del ZIP) y tocá **Run**. Se puede ejecutar de nuevo sin romper nada.
3. **Authentication** > **Sign In / Providers** > **Google**: copiá la **Callback URL** (`https://TU-PROYECTO.supabase.co/auth/v1/callback`). Dejá la pestaña abierta.

## 2. Google Cloud: inicio de sesión
1. En console.cloud.google.com creá un proyecto.
2. Buscá **Google Auth Platform** y completá el nombre de la app y tu correo (tipo de usuario: externo).
3. En **Audience** (Público), dejalo en modo de prueba y agregá en **Test users** cada correo que vaya a entrar.
4. **Clients** > **Create client** > tipo **Web application** (no "Android").
5. En **Authorized redirect URIs** pegá la Callback URL de Supabase.
6. Copiá el **Client ID** y el **Client secret**.

## 3. Volver a Supabase
1. En el proveedor **Google**: activalo, pegá Client ID y Client secret, y guardá. El secreto queda solo ahí.
2. **Authentication** > **URL Configuration** > **Redirect URLs** > agregá `fvckdev://auth`.

## 4. GitHub: las dos variables
En tu repositorio: **Settings** > **Secrets and variables** > **Actions** > pestaña **Variables** (no Secrets):

| Nombre | Valor |
|---|---|
| `FVCK_SUPABASE_URL` | La URL del proyecto, `https://TU-PROYECTO.supabase.co` |
| `FVCK_SUPABASE_ANON_KEY` | La clave **publishable** o **anon** |

Nunca la `service_role` ni una `sb_secret_`: la compilación la rechaza.

## Si algo falla
- **Google dice `redirect_uri_mismatch`:** la Callback URL del paso 2.5 no coincide exactamente.
- **"Acceso bloqueado":** tu correo no está en Test users.
- **Después de elegir la cuenta no vuelve a la app:** falta `fvckdev://auth` en Redirect URLs.

## Más adelante
- Antes de la 1.0: otro proyecto de Supabase para producción, con `fvck://auth`.
- El registro por correo no está: necesita un servicio SMTP.
- El plan gratis pausa los proyectos sin actividad.
