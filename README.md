# 📱 Instagram Stories Clone

> **Un clon funcional de Instagram Stories construido con React, TypeScript y LocalStorage**

![React](https://img.shields.io/badge/React-18.2-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.3-blue)
![Vite](https://img.shields.io/badge/Vite-5.0-purple)
![Tailwind](https://img.shields.io/badge/Tailwind-3.4-cyan)

## 🚀 Demo en Vivo

[Ver Demo](https://maximofernandezriera.github.io/instagram-stories-clone/)

## 📸 Capturas de Pantalla

### Vista Inicial
![Vista Inicial](screenshots/01-vista-inicial.png)
*Pantalla de inicio mostrando el botón para añadir historias*

### Lista de Historias
![Lista de Historias](screenshots/03-lista-historias.png)
*Historias activas mostradas en círculos con gradiente característico de Instagram*

### Visor de Historia
![Visor de Historia](screenshots/04-visor-historia.png)
*Modo fullscreen con barra de progreso y navegación táctil*

## ✨ Características

- 📸 **Subir imágenes** que se convierten automáticamente a historias
- ⏰ **Expiración de 24 horas** - Las historias desaparecen automáticamente
- ⏱️ **Timer de 3 segundos** por historia con barra de progreso
- 👆 **Gestos táctiles** - Swipe, tap y hold para navegar
- 💾 **Sin backend** - Todo se guarda en LocalStorage
- 📱 **100% Responsive** - Funciona en móvil y desktop
- 🎨 **UI estilo Instagram** - Círculos con gradiente, animaciones fluidas

## 🛠️ Tecnologías

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite
- **Estilos**: Tailwind CSS
- **Almacenamiento**: LocalStorage (Browser API)
- **Procesamiento de Imágenes**: Canvas API + FileReader

## 📦 Instalación y Ejecución Local

### Requisitos Previos
- Node.js 16+ (recomendado 18 o superior)
- npm o yarn

### Pasos para Ejecutar en Local

```bash
# 1. Clonar repositorio (si no lo tienes)
git clone https://github.com/maximofernandezriera/instagram-stories-clone.git
cd instagram-stories-clone

# 2. Instalar dependencias
npm install

# 3. Iniciar servidor de desarrollo
npm run dev

# 4. Abrir en el navegador
# Por defecto: http://localhost:5173
# Si el puerto está ocupado, Vite usará el siguiente disponible (ej: 5174)
```

### Comandos Disponibles

```bash
npm run dev      # Inicia servidor de desarrollo con hot-reload
npm run build    # Compila para producción
npm run preview  # Vista previa del build de producción
```

### ✅ Verificar que Funciona
1. Abre `http://localhost:5173` (o el puerto que indique la terminal)
2. Deberías ver el botón "+" en el centro
3. Click en "+" y sube una imagen
4. La historia aparece en la lista y puedes hacer click para verla

## 🏗️ Estructura del Proyecto

```
src/
├── components/          # Componentes UI
│   ├── StoryList.tsx   # Lista horizontal de historias
│   ├── StoryViewer.tsx # Visor fullscreen
│   └── ProgressBar.tsx # Barras de progreso animadas
├── hooks/              # Custom Hooks
│   ├── useStories.ts   # Gestión de historias
│   └── useStoryViewer.ts # Control del visor
├── utils/              # Utilidades
│   ├── storage.ts      # LocalStorage + expiración
│   └── imageUtils.ts   # Procesamiento de imágenes
└── types/              # Tipos TypeScript
```

## 📚 Documentación

### Para Desarrolladores Junior

- 📖 **[CLASE MAGISTRAL](docs/CLASE_MAGISTRAL.md)** - Tutorial completo paso a paso
- 📝 **[Bitácora de Desarrollo](docs/bitacora.md)** - Proceso de desarrollo detallado

### Conceptos Clave Explicados

1. **FileReader API** - Cómo convertir archivos a Base64
2. **Canvas API** - Redimensionar y comprimir imágenes
3. **LocalStorage** - Persistencia sin backend
4. **React Hooks** - useState, useEffect, useCallback, useRef
5. **Gestión de Timers** - Sincronización de animaciones
6. **Detección de Gestos** - Touch events y swipe

## 🎮 Cómo Usar

### Subir una Historia
1. Click en el botón "+" 
2. Selecciona una imagen
3. La imagen se procesa y aparece en la lista

### Ver Historias
- **Click** en cualquier historia para verla
- **Tap izquierdo** (25% pantalla): Historia anterior
- **Tap derecho** (75% pantalla): Historia siguiente
- **Swipe horizontal**: Navegar entre historias
- **Mantener presionado**: Pausar historia
- **Teclas ←/→**: Navegar (desktop)
- **ESC**: Cerrar visor

## 🔧 Configuración Técnica

### Límites
- **Tamaño máximo imagen**: 1080x1920px (se redimensiona automáticamente)
- **Almacenamiento**: ~5MB (límite de LocalStorage)
- **Duración historia**: 24 horas
- **Timer por historia**: 3 segundos

### Optimizaciones
- Compresión JPEG al 85%
- Redimensionado automático
- Limpieza automática de historias expiradas
- Animaciones a 60fps

## � Capturas para la Entrega

Para documentar el funcionamiento del proyecto, captura las siguientes pantallas:

### 1. Vista Inicial ✅ COMPLETADA
**Captura**: Aplicación recién cargada sin historias
- Muestra el estado vacío con el botón "+" visible
- Archivo: `01-vista-inicial.png` ✅

### 2. Subir Historia
**Captura**: Proceso de subida de imagen
- Click en el botón "+" y selección de archivo
- Nombre del archivo sugerido: `02-subir-historia.png`

### 3. Lista de Historias ✅ COMPLETADA
**Captura**: Vista horizontal con múltiples historias
- Mínimo 3-4 historias visibles en la lista
- Muestra los círculos con gradiente característicos
- Archivo: `03-lista-historias.png` ✅

### 4. Visor de Historia ✅ COMPLETADA
**Captura**: Historia en modo fullscreen
- Barra de progreso visible en la parte superior
- Historia ocupando toda la pantalla
- Archivo: `04-visor-historia.png` ✅

### 5. Múltiples Barras de Progreso
**Captura**: Historia con varias barras (indicando múltiples historias del mismo usuario)
- Se ve la progresión de historias con barras completadas y pendientes
- Nombre del archivo sugerido: `05-progreso-multiple.png`

### 6. LocalStorage (DevTools)
**Captura**: Consola de desarrollador mostrando datos guardados
- Abre DevTools (F12) → Application/Almacenamiento → Local Storage
- Muestra las claves `instagram_stories` y `instagram_users`
- Nombre del archivo sugerido: `06-localstorage-devtools.png`

### 7. Responsive - Vista Móvil
**Captura**: Aplicación en modo responsive (DevTools mobile view)
- F12 → Toggle device toolbar → Selecciona iPhone o Android
- Muestra cómo se adapta la interfaz
- Nombre del archivo sugerido: `07-responsive-movil.png`

### 8. Código Principal (Opcional)
**Captura**: Editor mostrando algún archivo clave
- Por ejemplo: `useStoryViewer.ts` o `StoryViewer.tsx`
- Muestra tu estructura de código
- Nombre del archivo sugerido: `08-codigo-fuente.png`

### Tips para Capturas de Calidad
- ✅ Usa herramientas como **Snipping Tool** (Windows) o **Win + Shift + S**
- ✅ Asegúrate de que las capturas sean **claras y legibles**
- ✅ Incluye la **barra de direcciones** para mostrar que funciona en local
- ✅ Captura en **resolución completa** (no recortadas)
- ✅ Organiza las imágenes en una carpeta `screenshots/` dentro del proyecto

## �🐛 Problemas Conocidos y Soluciones

### "Las historias no avanzan"
**Solución aplicada**: Fix de stale closure en `useStoryViewer` usando refs

### "Storage lleno"
**Solución**: Las imágenes se comprimen automáticamente. Límite ~25 historias

### "Memory leaks"
**Solución**: Limpieza de timers en cleanup de useEffect

## 🚀 Deploy

### GitHub Pages
```bash
npm run build
gh pages deploy dist
```

### Vercel/Netlify
Compatible con deploy automático desde GitHub

## 📄 Licencia

MIT - Proyecto educativo de código abierto

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! 

1. Fork el proyecto
2. Crea tu feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add: nueva característica'`)
4. Push a la branch (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📧 Contacto

Máximo Fernández Riera - [GitHub](https://github.com/maximofernandezriera)

---

⭐ **Si te gustó este proyecto, dale una estrella!**

🎓 **Perfecto para aprender**: React, TypeScript, APIs del navegador, y más.
