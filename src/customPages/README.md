# Custom Pages Templates

Este directorio contiene los templates HTML para los sitios web personalizables de EIRL.PE.

## Estructura

```
customPages/
├── professional-business/
│   └── index.html
├── modern-portfolio/
│   └── index.html
└── ecommerce-basic/
    └── index.html
```

## Templates Disponibles

### 1. Professional Business (`professional-business`)
- **Precio**: S/ 99.99
- **Características**:
  - Diseño corporativo profesional
  - Hero section con imagen de fondo
  - Sección "Sobre Nosotros" con highlights
  - Galería de proyectos
  - Formulario de contacto
  - Colores por defecto: Azul (#2563EB, #1E40AF)
  - Fuente: Inter

### 2. Modern Portfolio (`modern-portfolio`)
- **Precio**: S/ 79.99
- **Características**:
  - Diseño moderno y creativo
  - Animaciones flotantes
  - Portfolio con efectos hover
  - Tarjetas de contacto con gradientes
  - Colores por defecto: Verde (#10B981, #059669)
  - Fuente: Poppins

### 3. E-commerce Basic (`ecommerce-basic`)
- **Precio**: S/ 149.99
- **Características**:
  - Diseño de tienda online
  - Barra de características destacadas
  - Grid de productos
  - Newsletter subscription
  - Colores por defecto: Naranja (#F59E0B, #D97706)
  - Fuente: Roboto

## Estructura de Datos del Template JSON

Cada template utiliza la siguiente estructura de datos que se almacena en la base de datos:

```json
{
  "version": "1.0.0",
  "companyName": "Nombre de la Empresa",
  "sections": {
    "jumbotron": {
      "enabled": true,
      "title": "Título Principal",
      "subtitle": "Subtítulo o descripción",
      "backgroundImage": "/ruta/imagen.jpg",
      "ctaButton": {
        "text": "Texto del botón",
        "link": "#destino"
      }
    },
    "aboutUs": {
      "enabled": true,
      "title": "Sobre Nosotros",
      "description": "Descripción de la empresa",
      "image": "/ruta/imagen.jpg",
      "highlights": [
        "Punto destacado 1",
        "Punto destacado 2",
        "Punto destacado 3",
        "Punto destacado 4"
      ]
    },
    "ourWork": {
      "enabled": true,
      "title": "Nuestros Proyectos",
      "description": "Descripción de la sección",
      "items": [
        {
          "title": "Proyecto 1",
          "description": "Descripción del proyecto",
          "image": "/ruta/imagen.jpg"
        }
      ]
    },
    "contactUs": {
      "enabled": true,
      "title": "Contáctanos",
      "description": "Descripción",
      "email": "correo@empresa.com",
      "phone": "+51 999 999 999",
      "address": "Dirección física",
      "socialMedia": {
        "facebook": "https://facebook.com/...",
        "instagram": "https://instagram.com/...",
        "linkedin": "https://linkedin.com/..."
      },
      "showForm": true
    }
  },
  "theme": {
    "primaryColor": "#2563EB",
    "secondaryColor": "#1E40AF",
    "fontFamily": "Inter, sans-serif",
    "logoUrl": "/ruta/logo.png"
  }
}
```

## Sistema de Personalización

### Base de Datos

**Tabla `template`:**
- Contiene los templates base predefinidos
- Cada template tiene un `template_json` con la estructura completa
- `folder_template`: Nombre de la carpeta del template

**Tabla `template_user_personalization`:**
- Almacena las personalizaciones de cada usuario
- Vincula `hostname_id`, `user_id` y `template_id`
- `template_json_personalization`: JSON con solo los cambios del usuario

### Flujo de Renderizado

1. El usuario accede a `/site/{hostname}`
2. El sistema busca el hostname en la base de datos
3. Si existe `template_user_personalization`:
   - Carga el template base
   - Combina (merge) con las personalizaciones del usuario
4. Si NO existe personalización:
   - Usa el template por defecto (ID 1)
5. Compila el template HTML con Handlebars
6. Reemplaza las variables con los datos JSON
7. Devuelve el HTML renderizado

## API Endpoints

### Templates

- `GET /templates` - Lista todos los templates disponibles
- `GET /templates/:id` - Obtiene detalles de un template específico
- `POST /templates/personalize` - Crea/actualiza personalización
  ```json
  {
    "hostnameId": 1,
    "userId": 1,
    "templateId": 1,
    "customData": {
      "companyName": "Mi Empresa",
      "theme": {
        "primaryColor": "#FF5733"
      }
    }
  }
  ```
- `GET /templates/personalize/:hostnameId/:userId` - Obtiene personalización

### Sites

- `GET /site/:hostname` - Renderiza el sitio web del hostname

## Tecnologías

- **Tailwind CSS**: Framework CSS utility-first incluido vía CDN
- **Handlebars**: Motor de templates para renderizado server-side
- **NestJS**: Framework backend
- **TypeORM**: ORM para PostgreSQL

## Agregar un Nuevo Template

1. Crear carpeta en `customPages/nuevo-template/`
2. Crear `index.html` con la estructura de Handlebars
3. Insertar en la base de datos:
   ```sql
   INSERT INTO eirl.template (template_json, folder_template, prices_stimation)
   VALUES ('{"version":"1.0.0", ...}', 'nuevo-template', 199.99);
   ```
4. El template estará disponible automáticamente

## Variables de Handlebars

Los templates usan Handlebars para variables dinámicas:

- `{{companyName}}` - Nombre de la empresa
- `{{primaryColor}}` - Color primario
- `{{#if condition}}...{{/if}}` - Condicionales
- `{{#each items}}...{{/each}}` - Loops

## Notas Importantes

- Todos los templates usan Tailwind CSS via CDN
- Los colores se configuran dinámicamente en el `tailwind.config`
- Las imágenes por defecto usan gradientes de colores si no hay URL
- Cada template debe incluir el footer con el enlace a EIRL.PE
