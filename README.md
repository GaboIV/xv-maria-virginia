# 🎉 XV Años de María Virginia

Una hermosa página web para celebrar los XV años de María Virginia, inspirada en la magia de Nueva Orleans y un pantano encantado.

## ✨ Características

- **🎯 Contador regresivo** - Cuenta los días, horas, minutos y segundos hasta el gran día
- **🗺️ Ubicación interactiva** - Enlaces directos a Google Maps y Waze
- **🔍 Buscador de mesas** - Los invitados pueden encontrar su mesa asignada
- **💝 Muro de deseos** - Los invitados pueden dejar mensajes especiales
- **📸 Galería colaborativa** - Subida y visualización de fotos de la fiesta
- **📱 Diseño responsive** - Se adapta perfectamente a todos los dispositivos
- **⚡ Tiempo real** - Sincronización en tiempo real con Firebase

## 🚀 Tecnologías Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Backend**: Firebase (Firestore, Storage)
- **Fuentes**: Google Fonts (Playfair Display, Tangerine, Montserrat)
- **Hosting**: Firebase Hosting

## 📋 Prerrequisitos

- Una cuenta de Firebase
- Un proyecto de Firebase configurado
- Conocimientos básicos de HTML, CSS y JavaScript

## 🔧 Instalación

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/xv-maria-virginia.git
   cd xv-maria-virginia
   ```

2. **Configura Firebase**
   - Ve a [Firebase Console](https://console.firebase.google.com/)
   - Crea un nuevo proyecto o usa uno existente
   - Habilita Firestore Database y Storage
   - Obtén las credenciales de configuración

3. **Configura las credenciales**
   ```bash
   # Copia el archivo de ejemplo
   cp config/firebase-config.example.js config/firebase-config.js
   
   # Edita el archivo con tus credenciales reales
   nano config/firebase-config.js
   ```

4. **Configura las reglas de Firestore**
   - Ve a Firestore Database > Rules
   - Configura las reglas de seguridad según tus necesidades

5. **Configura las reglas de Storage**
   - Ve a Storage > Rules
   - Configura las reglas para permitir subida de imágenes

## 🗄️ Estructura de la Base de Datos

### Firestore Collections

#### `guests`
```javascript
{
  displayName: "Nombre del Invitado",
  searchableName: ["nombre", "del", "invitado"], // Array para búsqueda
  table: "Mesa 1"
}
```

#### `wishes`
```javascript
{
  name: "Nombre de quien deja el deseo",
  message: "Mensaje del deseo",
  createdAt: Timestamp
}
```

#### `photos`
```javascript
{
  url: "URL de la imagen (base64 o Firebase Storage)",
  fileName: "nombre-del-archivo.jpg",
  createdAt: Timestamp,
  isBase64: true // Indica si es base64 o URL de Storage
}
```

## 🎨 Personalización

### Cambiar la fecha del evento
Edita la línea 175 en `public/index.html`:
```javascript
const countdownDate = new Date("Oct 11, 2025 20:00:00").getTime();
```

### Cambiar la ubicación
Edita las coordenadas en las líneas 95-96:
```html
<a href="https://www.google.com/maps/search/?api=1&query=-12.029750,-76.926694">
<a href="waze://?ll=-12.029750,-76.926694&navigate=yes">
```

### Cambiar las imágenes de fondo
Edita las URLs en las líneas 25-35 del CSS:
```css
.hero-bg {
    background-image: url('tu-imagen-de-fondo.jpg');
}
```

## 🚀 Despliegue

### Firebase Hosting
1. Instala Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```

2. Inicia sesión en Firebase:
   ```bash
   firebase login
   ```

3. Inicializa el proyecto:
   ```bash
   firebase init hosting
   ```

4. Despliega:
   ```bash
   firebase deploy
   ```

### Otros servicios
También puedes desplegar en:
- GitHub Pages
- Netlify
- Vercel
- Cualquier servidor web estático

## 🔒 Seguridad

- **Nunca subas** el archivo `config/firebase-config.js` a GitHub
- Configura reglas de seguridad apropiadas en Firestore y Storage
- Considera implementar autenticación si es necesario
- Revisa regularmente las reglas de seguridad

## 📱 Funcionalidades

### Buscador de Mesas
Los invitados pueden buscar su mesa escribiendo su nombre. El sistema busca en la colección `guests` usando un array de términos de búsqueda.

### Muro de Deseos
Los invitados pueden dejar mensajes que se sincronizan en tiempo real. Los mensajes se ordenan por fecha de creación (más recientes primero).

### Galería de Fotos
Los invitados pueden subir fotos que se almacenan como base64 en Firestore. Para proyectos más grandes, considera usar Firebase Storage.

## 🐛 Solución de Problemas

### Error de conexión a Firebase
- Verifica que las credenciales en `config/firebase-config.js` sean correctas
- Asegúrate de que el proyecto de Firebase esté activo
- Revisa las reglas de Firestore y Storage

### Las fotos no se cargan
- Verifica las reglas de Storage
- Asegúrate de que los archivos sean imágenes válidas
- Revisa el tamaño de los archivos (máximo 5MB)

### El buscador de mesas no funciona
- Verifica que la colección `guests` exista en Firestore
- Asegúrate de que los documentos tengan los campos correctos
- Revisa la estructura del array `searchableName`

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👥 Autores

- **Gabriel Caraballo** - *Desarrollo inicial* - [GaboIV](https://github.com/gaboiv)

## 🙏 Agradecimientos

- María Virginia por la inspiración
- Firebase por proporcionar una excelente plataforma
- Tailwind CSS por el hermoso diseño
- La comunidad de desarrolladores por el apoyo

## 📞 Contacto

Si tienes alguna pregunta o sugerencia, no dudes en contactarme:
- Email: gabrielcaraballo1907@gmail.com
- GitHub: [@gaboiv](https://github.com/gaboiv)

---

**¡Que la magia de los XV años de María Virginia sea inolvidable!** ✨🎉
