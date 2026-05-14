# lab09nube

Aplicación web de galería de imágenes con almacenamiento en Amazon S3. Permite subir, visualizar y eliminar imágenes de forma segura usando URLs presignadas de AWS S3.

## 📋 Descripción del Proyecto

Este proyecto es una aplicación full-stack que implementa una galería de imágenes en la nube utilizando:

- **Backend**: Node.js con Express.js
- **Frontend**: HTML5, CSS3 y JavaScript vanilla
- **Almacenamiento**: Amazon S3
- **Seguridad**: URLs presignadas para uploads seguros

## 🏗️ Arquitectura

### Backend (Node.js/Express)
El servidor actúa como intermediario entre el frontend y AWS S3:

1. **Generación de URLs presignadas**: Crea URLs temporales para subir archivos directamente a S3
2. **Validación**: Verifica tipo y tamaño de archivos antes de generar la URL
3. **Listado de imágenes**: Obtiene la lista de objetos en S3 y genera URLs presignadas para visualización
4. **Eliminación**: Permite borrar imágenes de S3

### Frontend (HTML/CSS/JS)
Interfaz simple y funcional:

1. **Selección de archivos**: Input de tipo file con filtros de tipo
2. **Subida**: Envía metadatos al backend, luego sube directamente a S3
3. **Galería**: Muestra todas las imágenes en un grid responsive
4. **Eliminación**: Botón para borrar cada imagen

## 🚀 Características

### Seguridad
- **URLs presignadas**: Los archivos se suben directamente a S3 sin pasar por el servidor
- **Validación de tipos**: Solo permite JPEG, PNG y WebP
- **Límite de tamaño**: Máximo 5MB por archivo
- **Nombres seguros**: Sanitiza nombres de archivos para evitar conflictos

### Funcionalidades
- ✅ Subir imágenes a S3
- ✅ Visualizar galería de imágenes
- ✅ Eliminar imágenes
- ✅ Validación de tipo y tamaño
- ✅ URLs temporales (5 min para upload, 15 min para visualización)
- ✅ Nombres únicos con timestamp y random bytes

## 📁 Estructura del Proyecto

```
lab-s3-app/
├── backend/
│   ├── server.js          # Servidor Express con AWS S3
│   ├── .env               # Variables de entorno (AWS credentials)
│   └── .gitignore         # Archivos ignorados por git
├── frontend/
│   ├── index.html         # Estructura HTML
│   ├── app.js             # Lógica JavaScript
│   └── styles.css         # Estilos CSS
└── README.md              # Este archivo
```

## 🔧 Requisitos Previos

- Node.js (v14 o superior)
- npm o yarn
- Cuenta de AWS con:
  - S3 bucket creado
  - Credenciales de AWS (Access Key ID y Secret Access Key)
  - Permisos de S3 (s3:PutObject, s3:GetObject, s3:DeleteObject, s3:ListBucket)

## 📦 Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/raul23as/lab09nube.git
cd lab09nube
```

### 2. Instalar dependencias del backend
```bash
cd backend
npm install
```

Dependencias instaladas:
- `express` - Framework web
- `cors` - Habilita CORS
- `dotenv` - Gestión de variables de entorno
- `@aws-sdk/client-s3` - SDK de AWS S3
- `@aws-sdk/s3-request-presigner` - Generación de URLs presignadas

### 3. Configurar variables de entorno
Crear archivo `backend/.env` con:
```env
AWS_REGION=us-east-1
S3_BUCKET=nombre-de-tu-bucket
AWS_ACCESS_KEY_ID=tu-access-key
AWS_SECRET_ACCESS_KEY=tu-secret-key
```

### 4. Configurar CORS en el bucket S3
En la consola de AWS S3, configurar CORS para tu bucket:
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["PUT", "GET", "DELETE"],
    "AllowedOrigins": ["http://localhost:3000"],
    "ExposeHeaders": []
  }
]
```

## 🏃 Ejecución

### Iniciar el backend
```bash
cd backend
node server.js
```
El servidor iniciará en `http://localhost:3000`

### Abrir el frontend
Simplemente abre `frontend/index.html` en tu navegador, o usa un servidor HTTP:
```bash
cd frontend
npx serve
```

## 🔌 API Endpoints

### POST `/api/upload-url`
Genera una URL presignada para subir un archivo a S3.

**Request Body:**
```json
{
  "filename": "imagen.jpg",
  "contentType": "image/jpeg",
  "sizeBytes": 1024000
}
```

**Response:**
```json
{
  "uploadUrl": "https://bucket.s3.amazonaws.com/key?X-Amz-Signature=...",
  "key": "originales/1234567890-abc123-imagen.jpg"
}
```

**Validaciones:**
- Tipo debe ser: `image/jpeg`, `image/png`, o `image/webp`
- Tamaño máximo: 5MB

### GET `/api/images`
Lista todas las imágenes en el bucket S3 con URLs presignadas.

**Response:**
```json
[
  {
    "key": "originales/1234567890-abc123-imagen.jpg",
    "size": 1024000,
    "lastModified": "2024-01-01T00:00:00.000Z",
    "url": "https://bucket.s3.amazonaws.com/key?X-Amz-Signature=..."
  }
]
```

### DELETE `/api/images/:key`
Elimina una imagen del bucket S3.

**Response:**
```json
{
  "deleted": true
}
```

## 🎯 Flujo de Trabajo

### Subida de Imagen
1. Usuario selecciona archivo en el frontend
2. Frontend valida tipo y tamaño localmente
3. Frontend envía metadatos a `/api/upload-url`
4. Backend genera URL presignada de S3 (válida por 5 minutos)
5. Frontend sube archivo directamente a S3 usando la URL
6. Frontend actualiza la galería

### Visualización de Galería
1. Frontend solicita lista a `/api/images`
2. Backend lista objetos en S3 con prefijo `originales/`
3. Backend genera URLs presignadas para cada objeto (válidas por 15 minutos)
4. Frontend muestra imágenes en grid

### Eliminación de Imagen
1. Usuario hace clic en "Eliminar"
2. Frontend envía DELETE a `/api/images/:key`
3. Backend elimina objeto de S3
4. Frontend recarga la galería

## 🔒 Seguridad

### URLs Presignadas
- **Upload URLs**: Válidas por 5 minutos
- **View URLs**: Válidas por 15 minutos
- Solo permiten la operación específica (PUT, GET, DELETE)
- No exponen credenciales de AWS

### Validaciones
- Tipo de archivo validado en backend y frontend
- Tamaño máximo de 5MB
- Nombres de archivo sanitizados
- Prefijo `originales/` para organizar archivos

## 📝 Tecnologías Utilizadas

### Backend
- **Node.js**: Runtime de JavaScript
- **Express.js**: Framework web
- **AWS SDK v3**: Cliente de AWS S3
- **crypto**: Generación de nombres únicos

### Frontend
- **HTML5**: Estructura
- **CSS3**: Estilos
- **JavaScript ES6+**: Lógica
- **Fetch API**: Comunicación con el backend

### Infraestructura
- **Amazon S3**: Almacenamiento de objetos
- **AWS IAM**: Gestión de permisos

## 🐛 Troubleshooting

### Error: "Tipo no permitido"
- Verifica que el archivo sea JPEG, PNG o WebP
- Revisa la lista `ALLOWED_TYPES` en `server.js` y `app.js`

### Error: "Archivo demasiado grande"
- El archivo debe ser menor a 5MB
- Modifica `MAX_SIZE_MB` en ambos archivos si necesitas cambiar el límite

### Error: "Access Denied"
- Verifica que las credenciales AWS sean correctas
- Confirma que el usuario IAM tenga permisos S3 necesarios
- Revisa la configuración CORS del bucket

### Error: "Network Error"
- Verifica que el backend esté corriendo en puerto 3000
- Confirma que la URL del API en `app.js` sea correcta

## 📄 Licencia

Este proyecto es para fines educativos (Laboratorio 09 - Nube).

## 👤 Autor

Raul - https://github.com/raul23as

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request.

---

**Nota**: Este proyecto utiliza variables de entorno sensibles en `.env`. Asegúrate de no commitear este archivo a git (ya está en `.gitignore`).
