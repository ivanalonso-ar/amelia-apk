# Super Amelia Bros 🎮

Juego mobile hecho con HTML5 + Canvas, empaquetado con Capacitor.

## Estructura
```
amelia-apk/
├── www/index.html        ← el juego completo
├── capacitor.config.json
├── package.json
└── ionic.config.json
```

## Para compilar APK localmente

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

En Android Studio: Build → Build APK(s)

## Para compilar en Ionic Appflow

1. Subir este repo a GitHub
2. Importar en dashboard.ionicframework.com
3. New Build → Android → APK
