# Hinsdale Humane Society — API Integration & Custom WordPress Dev

> Integración end-to-end de la API REST de Shelterluv con WordPress 
> para automatizar la publicación y gestión de mascotas en adopción.
> **Cliente:** Hinsdale Humane Society, Illinois, EE.UU.
> **Duración:** Jun 2025 – Ago 2025

🌐 **Sitio en producción:** [hinsdalehumanesociety.org](https://hinsdalehumanesociety.org)

---

## 🧩 El problema

El shelter actualizaba manualmente cada perfil de mascota en adopción 
en su sitio web — imágenes, descripciones, estado de adopción. 
Con 100+ animales activos, esto consumía horas semanales del equipo 
y generaba inconsistencias entre la plataforma interna (Shelterluv) 
y el sitio público.

---

## ✅ La solución

Integración directa de la API REST de Shelterluv con el sitio 
WordPress del shelter, sincronizando automáticamente todos los 
registros de adopción en tiempo real.

---

## 🏗️ Arquitectura de la solución

```
Shelterluv Platform
       │
       │  REST API (autenticada)
       ▼
Custom WordPress Plugin (PHP)
       │
       ├── Autenticación y manejo de errores
       ├── Mapeo y transformación de datos
       ├── Templates personalizados por tipo de animal
       └── Sincronización en tiempo real
       │
       ▼
Sitio Público WordPress
(Catálogo de adopciones actualizado automáticamente)
```

---

## 🛠️ Stack técnico

| Tecnología | Uso |
|------------|-----|
| PHP | Plugin custom y lógica de integración |
| JavaScript | Interactividad del catálogo frontend |
| WordPress | CMS base y sistema de templates |
| Shelterluv REST API | Fuente de datos de adopciones |
| HTML5 / CSS3 | Templates y estilos del catálogo |

---

## 🔑 Implementación clave

**1. Autenticación y conexión a la API**
```php
// Conexión autenticada a Shelterluv API
$response = wp_remote_get($api_url, [
    'headers' => [
        'X-API-Key' => $api_key,
        'Content-Type' => 'application/json'
    ]
]);
```

**2. Mapeo y transformación de datos**
```php
// Transformación de respuesta API a estructura WordPress
$pet_data = [
    'name'   => $animal['Animal Name'],
    'breed'  => $animal['Primary Breed'],
    'age'    => $animal['Age'],
    'status' => $animal['Intake Type'],
    'image'  => $animal['Photo 1']
];
```

**3. Render dinámico con template custom**
```php
// Template dinámico por tipo de animal
get_template_part('template-parts/pet-card', $pet_data['type']);
```

---

## 📊 Resultado

| Métrica | Antes | Después |
|---------|-------|---------|
| Actualizaciones manuales semanales | ~5-8 horas | 0 horas |
| Consistencia de datos | Manual / inconsistente | Tiempo real / automatizado |
| Perfiles activos sincronizados | 100+ | 100+ automático |
| Intervención post-lanzamiento | — | Cero |

---

## 💡 Aprendizajes

- Manejo de autenticación y rate limiting en APIs de terceros
- Transformación y mapeo de estructuras de datos externas
- Desarrollo de plugins WordPress custom sin dependencia de plugins genéricos
- Configuración de error handling para entornos de producción
