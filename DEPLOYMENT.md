# 🚀 Guía de Despliegue

Esta guía te ayudará a desplegar el proyecto de XV Años de María Virginia en diferentes plataformas.

## 📋 Prerrequisitos

1. **Cuenta de Firebase**
   - Ve a [Firebase Console](https://console.firebase.google.com/)
   - Crea un nuevo proyecto
   - Habilita Firestore Database y Storage

2. **Firebase CLI** (para despliegue en Firebase Hosting)
   ```bash
   npm install -g firebase-tools
   ```

## 🔧 Configuración Inicial

### 1. Configurar Firebase

1. **Obtener credenciales**:
   - Ve a Configuración del proyecto > Configuración general
   - En "Tus apps", crea una nueva app web
   - Copia la configuración

2. **Configurar el archivo de credenciales**:
   ```bash
   # Copia el archivo de ejemplo
   cp config/firebase-config.example.js config/firebase-config.js
   
   # Edita con tus credenciales reales
   nano config/firebase-config.js
   ```

### 2. Configurar Firestore

1. **Habilitar Firestore**:
   - Ve a Firestore Database > Crear base de datos
   - Selecciona "Comenzar en modo de prueba"

2. **Configurar reglas** (firestore.rules):
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       // Permitir lectura pública
       match /{document=**} {
         allow read: if true;
       }
       
       // Permitir escritura en wishes y photos
       match /wishes/{document} {
         allow write: if true;
       }
       
       match /photos/{document} {
         allow write: if true;
       }
       
       // Permitir lectura de guests
       match /guests/{document} {
         allow read: if true;
       }
     }
   }
   ```

3. **Configurar Storage** (storage.rules):
   ```javascript
   rules_version = '2';
   service firebase.storage {
     match /b/{bucket}/o {
       match /{allPaths=**} {
         allow read, write: if true;
       }
     }
   }
   ```

## 🌐 Opciones de Despliegue

### Opción 1: Firebase Hosting (Recomendado)

1. **Inicializar Firebase**:
   ```bash
   firebase login
   firebase init hosting
   ```

2. **Configurar el proyecto**:
   - Selecciona tu proyecto de Firebase
   - Directorio público: `public`
   - Configurar como SPA: `Sí`
   - Sobrescribir index.html: `No`

3. **Desplegar**:
   ```bash
   firebase deploy
   ```

### Opción 2: GitHub Pages

1. **Crear repositorio en GitHub**

2. **Configurar GitHub Pages**:
   - Ve a Settings > Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)

3. **Subir código**:
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

### Opción 3: Netlify

1. **Crear cuenta en Netlify**

2. **Conectar repositorio**:
   - New site from Git
   - Conecta tu repositorio de GitHub
   - Build command: (dejar vacío)
   - Publish directory: `public`

3. **Configurar variables de entorno** (opcional):
   - Ve a Site settings > Environment variables
   - Agrega las credenciales de Firebase si es necesario

### Opción 4: Vercel

1. **Instalar Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Desplegar**:
   ```bash
   vercel
   ```

## 🔒 Configuración de Seguridad

### Reglas de Firestore Recomendadas

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Permitir lectura pública de guests
    match /guests/{document} {
      allow read: if true;
    }
    
    // Permitir lectura y escritura de wishes
    match /wishes/{document} {
      allow read, write: if true;
    }
    
    // Permitir lectura y escritura de photos
    match /photos/{document} {
      allow read, write: if true;
    }
  }
}
```

### Reglas de Storage Recomendadas

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      // Permitir lectura pública
      allow read: if true;
      
      // Permitir escritura solo de imágenes
      allow write: if request.resource.contentType.matches('image/.*')
                   && request.resource.size < 5 * 1024 * 1024; // 5MB max
    }
  }
}
```

## 📊 Monitoreo y Mantenimiento

### Firebase Console

1. **Monitorear uso**:
   - Ve a Usage and billing
   - Revisa el consumo de Firestore y Storage

2. **Logs y errores**:
   - Ve a Functions > Logs (si usas Cloud Functions)
   - Revisa los logs de hosting

### Análisis de Rendimiento

1. **Google Analytics** (opcional):
   - Integra Google Analytics en tu proyecto
   - Monitorea el tráfico y comportamiento de usuarios

## 🐛 Solución de Problemas Comunes

### Error: "Firebase App not initialized"

- Verifica que `config/firebase-config.js` existe y tiene las credenciales correctas
- Asegúrate de que el archivo está siendo importado correctamente

### Error: "Permission denied"

- Revisa las reglas de Firestore y Storage
- Asegúrate de que las reglas permiten las operaciones necesarias

### Error: "CORS policy"

- Si usas un dominio personalizado, agrégalo a la lista de dominios autorizados en Firebase Console

### Error: "Quota exceeded"

- Revisa el uso en Firebase Console
- Considera actualizar tu plan si es necesario

## 📞 Soporte

Si encuentras problemas durante el despliegue:

1. Revisa los logs en Firebase Console
2. Verifica la configuración de credenciales
3. Consulta la [documentación oficial de Firebase](https://firebase.google.com/docs)
4. Abre un issue en el repositorio de GitHub

---

**¡Tu sitio web de XV años estará listo para celebrar!** 🎉
