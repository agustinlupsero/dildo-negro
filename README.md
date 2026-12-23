# Mi App – APK para Android

Proyecto Android listo para generar un **APK instalable** a partir de tu archivo HTML.

## Cómo generar el APK (muy fácil)

### 1. Instalá Android Studio (si no lo tenés)
Descargalo gratis desde:  
https://developer.android.com/studio

### 2. Abrí el proyecto
1. Abrí **Android Studio**
2. Elegí **Open** (o File → Open)
3. Seleccioná la carpeta **mi-app-android**
4. Esperá a que termine de sincronizar Gradle (puede tardar la primera vez)

### 3. Generá el APK
**Opción A – APK de depuración (más rápida):**
- Menú **Build → Build Bundle(s) / APK(s) → Build APK(s)**
- Cuando termine, hacé clic en **locate**
- El archivo estará en:  
  `app/build/outputs/apk/debug/app-debug.apk`

**Opción B – APK firmado para instalar en cualquier dispositivo:**
1. Menú **Build → Generate Signed Bundle / APK**
2. Elegí **APK**
3. Creá un nuevo keystore (seguí las instrucciones en pantalla)
4. Elegí **release**
5. Generá el APK

### 4. Instalá el APK en tu teléfono
- Transferí el archivo `.apk` a tu Android
- Activá “Instalar apps de orígenes desconocidos” (o “Permitir desde esta fuente”)
- Abrí el archivo e instalá

---

## Características incluidas

- WebView a pantalla completa (sin barra de Android)
- JavaScript + localStorage activados (para tu splash personalizado y sesión)
- Tema de color morado (#9966CC) igual que tu app
- Icono básico morado
- Soporta Android 7.0 (API 24) en adelante

## Notas importantes

- Las imágenes por defecto del splash (`1000187542.jpg` etc.) **no están incluidas**.  
  La app usará los fondos de colores de respaldo que ya tenés en el código, o las imágenes que subas desde Perfil.
- Si querés cambiar el nombre de la app o el icono, se puede hacer fácilmente desde Android Studio.

---

¿Querés que te prepare también la versión con icono personalizado o que agregue alguna función nativa extra? Decime y lo hacemos.
