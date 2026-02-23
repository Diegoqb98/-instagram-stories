# 📋 Guía de Entrega del Proyecto

## ✅ Checklist de Entrega

### 1. Verificar que Funciona en Local

- [ ] Ejecutar `npm install` sin errores
- [ ] Ejecutar `npm run dev` y abrir en navegador
- [ ] Subir al menos 3-4 historias de prueba
- [ ] Verificar que las historias se ven correctamente
- [ ] Probar navegación entre historias (tap izquierdo/derecho, flechas)
- [ ] Verificar barra de progreso funciona
- [ ] Probar modo responsive (F12 → Toggle device toolbar)

### 2. Capturas Requeridas

Guárdalas en una carpeta `screenshots/` en la raíz del proyecto.

#### Capturas Obligatorias:

**📸 Captura 1: Vista Inicial ✅ COMPLETADA**
- Aplicación recién abierta, sin historias
- Botón "+" visible
- Archivo: `01-vista-inicial.png` ✅

**📸 Captura 2: Lista de Historias ✅ COMPLETADA**
- Mínimo 3-4 historias en la lista horizontal
- Círculos con gradiente visibles
- Archivo: `03-lista-historias.png` ✅

**📸 Captura 3: Visor Fullscreen ✅ COMPLETADA**
- Historia en modo pantalla completa
- Barra de progreso visible arriba
- Archivo: `04-visor-historia.png` ✅

**📸 Captura 4: LocalStorage ⏳ PENDIENTE**
- F12 → Application → Local Storage
- Mostrar keys: `instagram_stories` y `instagram_users`
- Archivo: `06-localstorage-devtools.png`

#### Capturas Opcionales (Recomendadas):

**📸 Captura 5: Responsive Móvil**
- F12 → Toggle device toolbar → iPhone/Android
- Archivo: `07-responsive-movil.png`

**📸 Captura 6: Código Fuente**
- Captura de VS Code mostrando algún archivo clave
- Ejemplo: `useStoryViewer.ts` o `StoryViewer.tsx`
- Archivo: `08-codigo-fuente.png`

### 3. Documentación

- [ ] README.md actualizado con instrucciones claras
- [ ] Sección de instalación completa
- [ ] Descripción de características implementadas
- [ ] Screenshots incluidos en el repositorio

### 4. Código

- [ ] Código comentado en partes críticas
- [ ] Sin errores en consola (F12)
- [ ] Sin warnings importantes de TypeScript
- [ ] Estructura de carpetas organizada

## 🚀 Cómo Tomar las Capturas

### En Windows:
1. **Snipping Tool**: Buscar "Recortes" en el menú inicio
2. **Atajo rápido**: `Win + Shift + S` (captura parcial)
3. **Atajo completo**: `Win + PrtScr` (captura pantalla completa)

### Para DevTools (LocalStorage):
1. Abre la aplicación en Chrome/Edge
2. Presiona `F12` para abrir DevTools
3. Ve a la pestaña **Application** (o **Aplicación** en español)
4. En el panel izquierdo: **Storage** → **Local Storage** → `http://localhost:5173`
5. Haz la captura mostrando las claves y valores

### Para Vista Responsive:
1. Abre DevTools (`F12`)
2. Click en el icono de dispositivos (Toggle device toolbar) o `Ctrl + Shift + M`
3. Selecciona un dispositivo (iPhone 12 Pro, Samsung Galaxy, etc.)
4. Captura la vista móvil

## 📦 Organización de Archivos para Entrega

```
instagram-stories-clone/
├── screenshots/              ← CREAR ESTA CARPETA
│   ├── 01-vista-inicial.png
│   ├── 03-lista-historias.png
│   ├── 04-visor-historia.png
│   ├── 06-localstorage-devtools.png
│   ├── 07-responsive-movil.png     (opcional)
│   └── 08-codigo-fuente.png        (opcional)
├── src/
├── docs/
├── README.md                 ← VERIFICAR QUE ESTÉ ACTUALIZADO
└── package.json
```

## 📝 Formato de Entrega

### Opción 1: GitHub (Recomendado)
1. Crear repositorio en GitHub
2. Subir todo el código
3. Incluir carpeta `screenshots/`
4. Entregar link del repositorio

### Opción 2: ZIP
1. Comprimir carpeta del proyecto
2. Asegurarte de incluir:
   - Código fuente completo (`src/`)
   - `package.json`
   - `README.md`
   - Carpeta `screenshots/`
3. **NO incluir** `node_modules/` (muy pesado)
4. Entregar archivo ZIP

## ⚠️ Errores Comunes a Evitar

❌ **No incluir node_modules** en la entrega
- Es muy pesado y se puede regenerar con `npm install`

❌ **Capturas borrosas o muy pequeñas**
- Usa resolución completa
- Asegúrate de que se lea el código/texto

❌ **Olvidar la barra de direcciones**
- Incluye `http://localhost` en las capturas para demostrar que funciona local

❌ **No probar antes de entregar**
- Haz una prueba completa antes de comprimir/subir

## 🎯 Aspectos que se Evaluarán

1. ✅ **Funcionalidad**: La aplicación funciona correctamente
2. ✅ **Código limpio**: Estructura organizada, TypeScript sin errores
3. ✅ **UI/UX**: Interfaz similar a Instagram, responsive
4. ✅ **Documentación**: README claro con instrucciones
5. ✅ **Capturas**: Screenshots que demuestren el funcionamiento
6. ✅ **Persistencia**: LocalStorage funciona correctamente

## 💡 Tips Finales

- 🔍 **Revisa la consola**: Asegúrate de no tener errores (F12 → Console)
- 🎨 **Sube imágenes variadas**: Prueba con diferentes tamaños y formatos
- ⏰ **Verifica el timer**: Las historias deben avanzar automáticamente cada 3 segundos
- 📱 **Prueba en móvil**: Si puedes, abre en un dispositivo real
- 🧪 **Limpia LocalStorage**: Prueba desde cero borrando datos (DevTools → Application → Clear storage)

---

**¿Dudas?** Revisa la documentación en:
- [README.md](../README.md) - Documentación general
- [CLASE_MAGISTRAL.md](CLASE_MAGISTRAL.md) - Tutorial detallado
- [bitacora.md](bitacora.md) - Proceso de desarrollo

**Última revisión**: Febrero 2026
