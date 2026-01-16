# Documentación de Autenticación JWT

## Implementación Completada

Se ha integrado exitosamente la protección JWT (JSON Web Tokens) en la aplicación NestJS.

## Archivos Creados/Modificados

### Nuevos Archivos

1. **src/auth/strategies/jwt.strategy.ts**
   - Estrategia de validación JWT con Passport
   - Valida el token y carga los datos del usuario desde la base de datos
   - Retorna el objeto `user` disponible en `req.user`

2. **src/auth/guards/jwt-auth.guard.ts**
   - Guard de autenticación JWT
   - Se aplica a rutas que requieren autenticación

3. **src/auth/decorators/current-user.decorator.ts**
   - Decorador personalizado para acceder al usuario autenticado
   - Uso: `@CurrentUser() user`

### Archivos Modificados

1. **src/auth/auth.module.ts**
   - Integración de `JwtModule` y `PassportModule`
   - Configuración del secreto JWT y tiempo de expiración

2. **src/auth/auth.service.ts**
   - Generación de tokens JWT en login y registro
   - Los métodos retornan `access_token` en las respuestas

3. **src/auth/auth.controller.ts**
   - Protección de ruta `/auth/hostnames/:userId` con JWT
   - Nueva ruta `/auth/profile` para obtener datos del usuario autenticado

4. **src/hostnames/hostnames.controller.ts**
   - Protegidas las rutas de gestión de hostnames con JWT

5. **src/payments/payments.controller.ts**
   - Protegida la ruta de procesamiento de pagos con JWT

6. **src/templates/templates.controller.ts**
   - Protegidas las rutas de gestión de templates con JWT
   - La ruta pública `/templates` (GET) permanece sin protección
   - La ruta de renderizado `/site/:hostname` permanece pública

7. **.env y .env.example**
   - Variables de entorno `JWT_SECRET` y `JWT_EXPIRES_IN`

## Configuración

### Variables de Entorno

```env
JWT_SECRET=eirl-pe-secret-key-2026-change-in-production
JWT_EXPIRES_IN=24h
```

**IMPORTANTE**: Cambia el `JWT_SECRET` en producción por un valor secreto y seguro.

## Uso

### 1. Registro de Usuario

**Endpoint:** `POST /auth/register`

**Body:**
```json
{
  "email": "usuario@example.com",
  "password": "password123",
  "name": "Juan Pérez",
  "userProfile": {
    "hostname_id": "miempresa",
    "document": "12345678",
    "phone": "987654321",
    "company_name": "Mi Empresa EIRL"
  }
}
```

**Respuesta:**
```json
{
  "success": true,
  "message": "Usuario registrado correctamente",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "usuario@example.com",
    "name": "Juan Pérez",
    "userProfile": {
      "document": "12345678",
      "phone": "987654321",
      "company_name": "Mi Empresa EIRL",
      "hostname_id": 1,
      "hostname": "miempresa"
    }
  }
}
```

### 2. Iniciar Sesión

**Endpoint:** `POST /auth/login`

**Body:**
```json
{
  "email": "usuario@example.com",
  "password": "password123"
}
```

**Respuesta:**
```json
{
  "success": true,
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "usuario@example.com",
    "userProfile": {
      "id": 1,
      "document": "12345678",
      "phone": "987654321",
      "company_name": "Mi Empresa EIRL",
      "hostname_id": 1
    }
  }
}
```

### 3. Acceder a Rutas Protegidas

Para acceder a rutas protegidas, incluye el token en el header `Authorization`:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Ejemplo con curl:**
```bash
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Ejemplo con fetch:**
```javascript
fetch('http://localhost:3000/auth/profile', {
  headers: {
    'Authorization': `Bearer ${accessToken}`,
    'Content-Type': 'application/json'
  }
})
```

### 4. Obtener Perfil del Usuario

**Endpoint:** `GET /auth/profile` (Protegida con JWT)

**Headers:**
```
Authorization: Bearer YOUR_TOKEN_HERE
```

**Respuesta:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "email": "usuario@example.com",
    "userProfile": {
      "id": 1,
      "document": "12345678",
      "phone": "987654321",
      "company_name": "Mi Empresa EIRL",
      "hostname_id": 1
    }
  }
}
```

## Rutas Protegidas

### Auth
- `GET /auth/profile` - Obtener perfil del usuario autenticado
- `GET /auth/hostnames/:userId` - Obtener hostnames del usuario

### Hostnames
- `POST /hostnames/register-with-user` - Registrar hostname con usuario
- `GET /hostnames` - Listar todos los hostnames
- `GET /hostnames/:id` - Obtener hostname por ID
- `PATCH /hostnames/:id` - Actualizar hostname
- `DELETE /hostnames/:id` - Eliminar hostname

### Payments
- `POST /payments/process` - Procesar pago

### Templates
- `GET /templates/:id` - Obtener detalles de template
- `POST /templates/personalize` - Personalizar template
- `GET /templates/personalize/:hostnameId/:userId` - Obtener personalización

## Rutas Públicas (Sin JWT)

- `POST /auth/register` - Registro de usuarios
- `POST /auth/login` - Inicio de sesión
- `GET /hostnames/check/:hostname` - Verificar disponibilidad de hostname
- `POST /hostnames` - Registrar hostname básico
- `GET /payments/config` - Obtener configuración de Culqi
- `POST /payments/webhook` - Webhook de Culqi
- `GET /templates` - Listar templates disponibles
- `GET /site/:hostname` - Renderizar sitio web

## Uso del Decorador CurrentUser

En los controladores, puedes acceder al usuario autenticado usando el decorador personalizado:

```typescript
import { CurrentUser } from '../auth/decorators/current-user.decorator';

@UseGuards(JwtAuthGuard)
@Get('mi-ruta')
async miRuta(@CurrentUser() user) {
  // user contiene: { id, email, userProfile }
  console.log('Usuario autenticado:', user.email);
  return { userId: user.id };
}
```

## Estructura del Token JWT

**Payload:**
```json
{
  "sub": 1,           // ID del usuario
  "email": "usuario@example.com",
  "iat": 1234567890,  // Issued at
  "exp": 1234654290   // Expiration (24h por defecto)
}
```

## Manejo de Errores

### Token Inválido o Expirado
```json
{
  "statusCode": 401,
  "message": "Unauthorized"
}
```

### Usuario No Encontrado
```json
{
  "statusCode": 401,
  "message": "Usuario no encontrado"
}
```

### Sin Token
```json
{
  "statusCode": 401,
  "message": "Unauthorized"
}
```

## Próximos Pasos (Opcionales)

1. **Refresh Tokens**: Implementar tokens de actualización para sesiones más largas
2. **Roles y Permisos**: Agregar sistema de roles (admin, user, etc.)
3. **Blacklist de Tokens**: Implementar invalidación de tokens (logout)
4. **Rate Limiting**: Limitar intentos de login
5. **2FA**: Autenticación de dos factores

## Seguridad

- El `JWT_SECRET` debe ser una cadena larga y aleatoria en producción
- Los tokens expiran en 24 horas por defecto
- Las contraseñas se hashean con bcrypt (10 rounds)
- La validación del token se hace en cada request a rutas protegidas
