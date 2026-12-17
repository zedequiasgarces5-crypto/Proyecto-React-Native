Alexey Garcés Herrera 3ro ing informática 

# Proyecto-React-Native
3. README.md (instrucciones del repositorio)

```markdown
# 📸 StickerSmash

Aplicación móvil multiplataforma (Android, iOS y Web) construida con **Expo**,
**Expo Router** y **TypeScript**. Permite elegir una imagen de la galería,
superponer un sticker (emoji) arrastrable y redimensionable, y guardar la
composición resultante en la galería del dispositivo o descargarla en Web.

## 🚀 Requisitos previos

- Node.js 18+ y npm 9+
- Expo CLI (`npm install -g expo-cli` o usar `npx expo`)
- Para pruebas nativas: **Expo Go** en Android/iOS o un emulador
- Para pruebas Web: cualquier navegador moderno

## 🧬 Clonar el repositorio

```bash
git clone https://github.com/<tu-usuario>/StickerSmash.git
cd StickerSmash
```

📥 Instalar dependencias

```bash
npm install
```

▶️ Ejecutar el proyecto

```bash
npx expo start
```

Se abre el Metro Bundler. Desde la terminal:

Tecla Acción
a Abrir en Android (emulador o Expo Go)
i Abrir en iOS Simulator (macOS)
w Abrir en el navegador (Web)
r Recargar la app
m Menú de desarrollador

Escanea el QR con Expo Go (Android) o la app Cámara (iOS) para correrlo en
un dispositivo físico.

🧱 Estructura del proyecto

```
src/
├── app/
│   ├── _layout.tsx       # NativeTabs + StatusBar + GestureHandlerRootView
│   ├── index.tsx         # Pantalla principal (StickerSmash)
│   ├── about.tsx         # Pantalla About
│   └── +not-found.tsx    # Ruta 404
└── components/
    ├── imagen-viewer.tsx # Muestra la imagen seleccionada
    ├── emoji-picker.tsx  # Modal bottom sheet con emojis
    └── emoji-sticker.tsx # Sticker con gestos (pan + double tap)
```

✨ Funcionalidades

· 🖼️ Selección de imagen desde la galería (nativa o Web)
· 🪟 Selector de stickers en bottom sheet (Modal)
· 👆 Arrastrar el sticker con gesto Pan
· 🔍 Redimensionar el sticker con doble tap
· 💾 Captura de la composición (imagen + sticker) con react-native-view-shot
· 📤 Guardado en galería nativa (expo-media-library) o descarga en Web
· 🎨 Splash screen, icono y status bar personalizados

🛠️ Stack tecnológico

· Expo SDK 52+
· Expo Router — enrutamiento basado en archivos
· TypeScript
· React Native Gesture Handler
· React Native Reanimated
· expo-image-picker
· expo-media-library
· react-native-view-shot

🐛 Troubleshooting

Warning No route named "index" exists in nested children
→ Asegúrate de que index.tsx y about.tsx estén directamente en src/app/
(no dentro de (tabs)/). Borra cualquier directorio (tabs) heredado de la plantilla.

Warning No screens are declared in ./_layout.tsx
→ Revisa que NativeTabs.Trigger declare explícitamente cada pantalla con el
mismo name que el archivo de ruta (index, about).

Caché corrupta tras mover archivos
→ npx expo start --clear

Permisos de galería en Android 13+
→ Acepta el diálogo de permisos al abrir la app; si no aparece, revisa
app.json → plugins → expo-media-library.

📄 Licencia

MIT

```

---

## 4. Cómo publicar el repositorio en GitHub y obtener tu enlace

```bash
# 1. En la raíz de StickerSmash/
git init
git add .
git commit -m "feat: StickerSmash con Expo Router, TS y gestos"

# 2. Crea el repo vacío en https://github.com/new (nombre: StickerSmash)
# 3. Conéctalo y sube
git remote add origin https://github.com/<tu-usuario>/StickerSmash.git
git branch -M main
git push -u origin main
```

Tu enlace al repositorio será: https://github.com/<tu-usuario>/StickerSmash

---

5. Recorrido completo de los 8 capítulos

Capítulo 1 — Creación del proyecto

```bash
npx create-expo-app@latest StickerSmash
cd StickerSmash
```

La plantilla default ya trae TypeScript, Expo Router y Metro.
Se conserva la estructura src/app/ con enrutamiento basado en archivos.
➡️ Archivos resultantes: package.json, app.json, src/app/_layout.tsx, src/app/index.tsx.

Capítulo 2 — Navegación con Native Tabs

En src/app/_layout.tsx se importa NativeTabs de expo-router/native-tabs y se
declaran dos triggers: name="index" (Home) y name="about" (About), cada uno
con Label e Icon (SF Symbols en iOS, Material en Android).
➡️ Cada name debe coincidir con el archivo de ruta (src/app/index.tsx, src/app/about.tsx).

Capítulo 3 — Diseño con Flexbox

· index.tsx usa SafeAreaView con flex: 1, alignItems: 'center',
  backgroundColor: '#25292e', y una fila inferior optionsRow con
  flexDirection: 'row', flexWrap: 'wrap', gap: 10.
· about.tsx centra su contenido con justifyContent: 'center',
  alignItems: 'center'.
· Se usan componentes nativos: View, Text, Pressable, StyleSheet.

Capítulo 4 — Selector de imágenes (Image Picker)

```bash
npx expo install expo-image-picker
```

En index.tsx, pickImageAsync() llama a ImagePicker.launchImageLibraryAsync
con mediaTypes: ['images'], allowsEditing: true, quality: 1. El URI
resultante se guarda en selectedImage y se pasa a ImageViewer.

Capítulo 5 — Modal y selector de stickers

src/components/emoji-picker.tsx usa el componente nativo Modal con
animationType="slide" y transparent, simulando un bottom sheet en todas
las plataformas (incluida Web, donde BottomSheet de Expo UI no siempre está
disponible). Recibe isVisible, onClose y onSelect. Al elegir un emoji se
cierra el modal y se actualiza emoji en index.tsx.

Capítulo 6 — Gestos táctiles

```bash
npx expo install react-native-gesture-handler react-native-reanimated
```

src/components/emoji-sticker.tsx combina dos gestos con
Gesture.Simultaneous(pan, doubleTap):

· Pan: actualiza translateX/translateY con onChange (movimiento suave).
· Double Tap: alterna scale entre 1 y 2 con withSpring.
  El estilo animado se aplica con useAnimatedStyle. El GestureHandlerRootView
  en _layout.tsx envuelve toda la app.

Capítulo 7 — Captura y almacenamiento

```bash
npx expo install react-native-view-shot expo-media-library html2canvas-pro
```

La View que envuelve imagen + sticker lleva ref={imageRef} y
collapsable={false}. captureRef(imageRef, { format: 'png', quality: 1 })
devuelve un URI:

· Web: se descarga con un <a download>.
· Nativo: MediaLibrary.saveToLibraryAsync(uri) guarda en la galería.
  Los permisos se solicitan con MediaLibrary.usePermissions({ writeOnly: true }).

Capítulo 8 — Configuración de producción

· Status bar: <StatusBar style="light" /> de expo-status-bar en _layout.tsx.
· Splash screen: configurado en app.json vía expo-splash-screen con
  backgroundColor: "#25292e", imageWidth: 200 y resizeMode: "contain".
· Icono: ./assets/images/icon.png (1024×1024) y
  adaptive-icon.png para Android.
· Permisos: plugin expo-media-library con mensajes personalizados.

---

6. Verificación final

Al ejecutar npx expo start:

Plataforma Resultado esperado
Android (Expo Go) NativeTabs en la parte inferior, picker de imagen nativo, bottom sheet modal, gestos fluidos, guardado en galería
iOS (Simulator/Expo Go) Igual + SF Symbols en las pestañas
Web (w) Pestañas como tab bar, input[type=file] para el picker, modal centrado, descarga del PNG
