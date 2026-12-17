Alexey Garcés Herrera 3ro ing informática 

# Proyecto-React-Native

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

 Archivos del proyecto

src/app/_layout.tsx

```tsx
import { NativeTabs } from 'expo-router/native-tabs';
import { StatusBar } from 'expo-status-bar';
import { GestureHandlerRootView } from 'react-native-gesture-handler';

export default function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <NativeTabs
        tintColor="#ffd33d"
        backgroundColor="#25292e"
        indicatorColor="rgba(255, 211, 61, 0.2)"
        rippleColor="rgba(255, 211, 61, 0.3)"
      >
        <NativeTabs.Trigger name="index">
          <NativeTabs.Trigger.Label>Home</NativeTabs.Trigger.Label>
          <NativeTabs.Trigger.Icon
            sf={{ default: 'house', selected: 'house.fill' }}
            md="home"
          />
        </NativeTabs.Trigger>
        <NativeTabs.Trigger name="about">
          <NativeTabs.Trigger.Label>About</NativeTabs.Trigger.Label>
          <NativeTabs.Trigger.Icon
            sf={{ default: 'info.circle', selected: 'info.circle.fill' }}
            md="info"
          />
        </NativeTabs.Trigger>
      </NativeTabs>
      <StatusBar style="light" />
    </GestureHandlerRootView>
  );
}
```

src/app/index.tsx

```tsx
import * as ImagePicker from 'expo-image-picker';
import * as MediaLibrary from 'expo-media-library';
import { useEffect, useRef, useState } from 'react';
import {
  Alert,
  Platform,
  Pressable,
  StyleSheet,
  Text,
  View,
} from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import { captureRef } from 'react-native-view-shot';

import EmojiPicker from '@/components/emoji-picker';
import EmojiSticker from '@/components/emoji-sticker';
import ImageViewer from '@/components/imagen-viewer';

export default function Index() {
  const [selectedImage, setSelectedImage] = useState<string | null>(null);
  const [isPickerVisible, setIsPickerVisible] = useState(false);
  const [emoji, setEmoji] = useState<string | null>(null);

  const imageRef = useRef<React.ComponentRef<typeof View>>(null);

  const [permissionResponse, requestPermission] = MediaLibrary.usePermissions({
    writeOnly: true,
  });

  useEffect(() => {
    if (Platform.OS !== 'web' && !permissionResponse?.granted) {
      requestPermission();
    }
  }, [permissionResponse]);

  const pickImageAsync = async () => {
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      allowsEditing: true,
      quality: 1,
    });

    if (!result.canceled) {
      setSelectedImage(result.assets[0].uri);
      setEmoji(null);
    } else {
      Alert.alert('No seleccionaste ninguna imagen.');
    }
  };

  const onSelectEmoji = (selectedEmoji: string) => {
    setEmoji(selectedEmoji);
    setIsPickerVisible(false);
  };

  const saveImage = async () => {
    if (!imageRef.current) return;

    const uri = await captureRef(imageRef, { format: 'png', quality: 1 });

    if (Platform.OS === 'web') {
      const link = document.createElement('a');
      link.href = uri;
      link.download = 'sticker-smash.png';
      link.click();
    } else {
      await MediaLibrary.saveToLibraryAsync(uri);
      Alert.alert('¡Imagen guardada en tu galería!');
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>StickerSmash</Text>

      <View ref={imageRef} collapsable={false} style={styles.imageContainer}>
        {selectedImage ? (
          <>
            <ImageViewer imgSource={{ uri: selectedImage }} />
            {emoji && <EmojiSticker emoji={emoji} />}
          </>
        ) : (
          <Text style={styles.placeholderText}>No hay imagen seleccionada</Text>
        )}
      </View>

      <View style={styles.optionsRow}>
        <Pressable onPress={pickImageAsync} style={styles.button}>
          <Text style={styles.buttonText}>Elegir imagen</Text>
        </Pressable>

        <Pressable
          onPress={() => setIsPickerVisible(true)}
          style={[styles.button, !selectedImage && styles.buttonDisabled]}
          disabled={!selectedImage}
        >
          <Text style={styles.buttonText}>Usar este emoji</Text>
        </Pressable>

        <Pressable
          onPress={saveImage}
          style={[styles.button, !selectedImage && styles.buttonDisabled]}
          disabled={!selectedImage}
        >
          <Text style={styles.buttonText}>Guardar</Text>
        </Pressable>
      </View>

      <EmojiPicker
        isVisible={isPickerVisible}
        onClose={() => setIsPickerVisible(false)}
        onSelect={onSelectEmoji}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#25292e',
    alignItems: 'center',
    padding: 16,
  },
  title: {
    color: '#fff',
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  imageContainer: {
    width: 320,
    height: 440,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#333',
    borderRadius: 18,
    overflow: 'hidden',
    marginVertical: 16,
  },
  placeholderText: { color: '#fff' },
  optionsRow: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'center',
    gap: 10,
  },
  button: {
    backgroundColor: '#007AFF',
    paddingVertical: 10,
    paddingHorizontal: 16,
    borderRadius: 8,
  },
  buttonDisabled: { opacity: 0.5 },
  buttonText: { color: '#fff', fontSize: 14 },
});
```

src/app/about.tsx

```tsx
import { StyleSheet, Text, View } from 'react-native';

export default function AboutScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>About screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#25292e',
    justifyContent: 'center',
    alignItems: 'center',
  },
  text: { color: '#fff' },
});
```

src/app/+not-found.tsx

```tsx
import { Link, Stack } from 'expo-router';
import { StyleSheet, View } from 'react-native';

export default function NotFoundScreen() {
  return (
    <>
      <Stack.Screen options={{ title: 'Oops! Not Found' }} />
      <View style={styles.container}>
        <Link href="/" style={styles.button}>
          Go back to Home screen!
        </Link>
      </View>
    </>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#25292e',
    justifyContent: 'center',
    alignItems: 'center',
  },
  button: {
    fontSize: 20,
    textDecorationLine: 'underline',
    color: '#fff',
  },
});
```

src/components/imagen-viewer.tsx

```tsx
import { StyleSheet } from 'react-native';
import { Image, ImageSource } from 'expo-image';

type Props = {
  imgSource: ImageSource;
};

export default function ImageViewer({ imgSource }: Props) {
  return <Image source={imgSource} style={styles.image} />;
}

const styles = StyleSheet.create({
  image: {
    width: 320,
    height: 440,
    borderRadius: 18,
  },
});
```

src/components/emoji-picker.tsx

```tsx
import {
  FlatList,
  Modal,
  Pressable,
  StyleSheet,
  Text,
  View,
} from 'react-native';

const EMOJIS = ['😀', '😂', '❤️', '🔥', '⭐', '🎉', '😎', '🥳', '👍', '💯'];

type Props = {
  isVisible: boolean;
  onClose: () => void;
  onSelect: (emoji: string) => void;
};

export default function EmojiPicker({ isVisible, onClose, onSelect }: Props) {
  return (
    <Modal
      animationType="slide"
      transparent
      visible={isVisible}
      onRequestClose={onClose}
    >
      <View style={styles.overlay}>
        <View style={styles.sheet}>
          <View style={styles.header}>
            <Text style={styles.title}>Elige un sticker</Text>
            <Pressable onPress={onClose} style={styles.closeButton}>
              <Text style={styles.closeText}>Cerrar</Text>
            </Pressable>
          </View>
          <FlatList
            data={EMOJIS}
            keyExtractor={(item) => item}
            numColumns={5}
            renderItem={({ item }) => (
              <Pressable
                onPress={() => onSelect(item)}
                style={styles.emojiButton}
              >
                <Text style={styles.emoji}>{item}</Text>
              </Pressable>
            )}
          />
        </View>
      </View>
    </Modal>
  );
}

const styles = StyleSheet.create({
  overlay: {
    flex: 1,
    backgroundColor: 'rgba(0,0,0,0.5)',
    justifyContent: 'flex-end',
  },
  sheet: {
    backgroundColor: '#25292e',
    borderTopLeftRadius: 20,
    borderTopRightRadius: 20,
    padding: 16,
    maxHeight: '60%',
  },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 12,
  },
  title: { color: '#fff', fontSize: 18, fontWeight: 'bold' },
  closeButton: {
    paddingHorizontal: 12,
    paddingVertical: 6,
    backgroundColor: '#444',
    borderRadius: 8,
  },
  closeText: { color: '#fff' },
  emojiButton: { flex: 1, alignItems: 'center', padding: 10 },
  emoji: { fontSize: 36 },
});
```

src/components/emoji-sticker.tsx

```tsx
import { StyleSheet } from 'react-native';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSpring,
} from 'react-native-reanimated';

type Props = { emoji: string };

export default function EmojiSticker({ emoji }: Props) {
  const scale = useSharedValue(1);
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);

  const pan = Gesture.Pan().onChange((event) => {
    translateX.value += event.changeX;
    translateY.value += event.changeY;
  });

  const doubleTap = Gesture.Tap()
    .numberOfTaps(2)
    .onStart(() => {
      scale.value = withSpring(scale.value === 1 ? 2 : 1);
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.value },
      { translateY: translateY.value },
      { scale: scale.value },
    ],
  }));

  return (
    <GestureDetector gesture={Gesture.Simultaneous(pan, doubleTap)}>
      <Animated.Text style={[styles.emoji, animatedStyle]}>
        {emoji}
      </Animated.Text>
    </GestureDetector>
  );
}

const styles = StyleSheet.create({
  emoji: { fontSize: 100 },
});
```

app.json (configuración de producción)

```json
{
  "expo": {
    "name": "StickerSmash",
    "slug": "StickerSmash",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "scheme": "stickersmash",
    "userInterfaceStyle": "automatic",
    "newArchEnabled": true,
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.example.stickersmash"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#25292e"
      },
      "package": "com.example.stickersmash"
    },
    "web": {
      "bundler": "metro",
      "output": "static",
      "favicon": "./assets/images/favicon.png"
    },
    "plugins": [
      "expo-router",
      [
        "expo-splash-screen",
        {
          "image": "./assets/images/splash-icon.png",
          "imageWidth": 200,
          "resizeMode": "contain",
          "backgroundColor": "#25292e"
        }
      ],
      [
        "expo-media-library",
        {
          "photosPermission": "Permitir a StickerSmash acceder a tus fotos.",
          "savePhotosPermission": "Permitir a StickerSmash guardar fotos en tu galería."
        }
      ]
    ],
    "experiments": {
      "typedRoutes": true
    }
  }
}

5. Recorrido completo de los 8 capítulos

Capítulo 1 — Creación del proyecto

```bash
npx create-expo-app@latest StickerSmash
cd StickerSmash
```
Capítulo 1 — Creación del proyecto

```bash
npx create-expo-app@latest StickerSmash
cd StickerSmash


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
