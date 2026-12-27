# Compilar FVCK Dev 0.5.0 con GitHub Actions

## Antes
- Configurá las cuentas con `SUPABASE.md`. Sin eso, marcá `sin_cuentas` al compilar.
- La fuente `Norse.otf` o `Norse.ttf` tiene que estar en la raíz del repositorio.

## Subir
1. Raíz del repositorio: **Add file** > **Upload files** > `fvck-0.5.0-final.zip` > **Commit**. No lo descomprimas ni le cambies el nombre.
2. Abrí `.github/workflows/android-0.5.0.yml`, reemplazá todo su contenido por el nuevo y confirmá. Si no existe: **Add file** > **Create new file**, con esa ruta como nombre.

## Compilar
1. **Actions** > **FVCK Dev (0.5.0)** > **Run workflow**.
2. Dejá las opciones como vienen y confirmá. Puede tardar bastante (límite: 60 minutos).
3. El APK queda en **Releases** como `FVCK-Dev.apk`.

Si falla, abrí el paso en rojo y mandame las últimas líneas. Si falla en la lectura de audio o al compilar `FvckAudioTap`, probá desmarcando `pulse_sin_microfono` (esa versión pide micrófono).

## Instalar
- Es **FVCK Dev**, una app aparte. No desinstales ni toques tu FVCK.
- Empieza sin canciones: importalas de nuevo.

## Qué probar
1. Importar, reproducir, pasar de canción y usar la cola.
2. Bloquear el teléfono, dejar que cambie de canción sola y usar los controles.
3. Una llamada y desconectar los auriculares.
4. EXPERIENCE, sobre todo PULSE, y que no pida micrófono.
5. Continuar sin cuenta y ver estadísticas después de escuchar.
6. Entrar con Google, crear usuario, marcar una favorita y ver "Sincronizado".
7. Modo avión: la música sigue; al volver, sincroniza.
8. Cerrar sesión. Eliminar cuenta, solo con una de prueba.
