# Herramientas y Tecnologías

## Justificación de la selección tecnológica

| Capa | Tecnología | Por qué |
|---|---|---|
| **Frontend** | Next.js (React) | El equipo ya domina JavaScript/React, lo que evita curva de aprendizaje. Se integra directamente con Vercel para el despliegue. |
| **Backend** | NestJS (Node.js) | Todos los integrantes manejan JavaScript/Node, mismo lenguaje que el frontend, lo que facilita que cualquiera apoye en cualquier parte del sistema. |
| **Base de datos** | MongoDB Atlas | Es un servicio en la nube: no hay que instalar ningún motor de base de datos en el computador. Basta con una cuenta gratuita para que todo el equipo acceda desde cualquier equipo. |
| **Despliegue Backend** | Render | Plataforma ya conocida por el equipo, con plan gratuito suficiente para el alcance del proyecto. |
| **Despliegue Frontend** | Vercel | Integración directa con Next.js, despliegue automático desde GitHub. |

## Detalle por herramienta

### Frontend: Next.js (React)
Se eligió porque el equipo ya tiene experiencia práctica con JavaScript y React, lo que permite avanzar sin necesidad de capacitación adicional. Next.js se despliega de forma directa en Vercel, plataforma que el equipo ya definió usar.

### Backend: NestJS (Node.js)
Se seleccionó NestJS porque todos los integrantes del equipo tienen experiencia previa con JavaScript/Node.js. Al usar el mismo lenguaje en frontend y backend, se facilita el trabajo en equipo y cualquier integrante puede apoyar en cualquier módulo del sistema sin depender de un especialista en otro lenguaje.

### Base de datos: MongoDB Atlas
Se eligió MongoDB Atlas porque es un servicio en la nube: ningún integrante necesita instalar un motor de base de datos en su computador, ni configurarlo localmente. Basta con crear una cuenta gratuita y conectarse desde cualquier equipo, lo que facilita el trabajo colaborativo sin importar el sistema operativo de cada integrante.

### Despliegue: Render + Vercel
Se eligieron por ser plataformas ya conocidas por el equipo, evitando así curva de aprendizaje en configuración de infraestructura, y porque ambas ofrecen planes gratuitos suficientes para el alcance académico del proyecto.