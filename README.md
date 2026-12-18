# Tax-Inference
Sistema de inferencia de impuestos asistido por IA.

## Problemática
Las PyMEs, vendedores independientes y comercios en México enfrentan dificultades para identificar correctamente la aplicación del IVA en sus catálogos debido a la complejidad y actualización constante de la normativa fiscal vigente. Este proceso manual genera errores, discrepancias fiscales y variaciones en los precios de venta.

## Objetivo
Desarrollar un sistema inteligente basado en Inteligencia Artificial que automatice la clasificación fiscal de productos a partir de sus títulos, permitiendo inferir la aplicación del IVA con una precisión superior al 95% y con trazabilidad normativa conforme a la legislación mexicana vigente.

## Funcionalidades principales
- Inferencia fiscal asistida por IA (IVA)
- Optimización de costos y memoria en caché
- Procesamiento por lotes y reportes
- Gestión de reglas fiscales y categorías
- Dashboard, navegación e historial
- Configuración de modelos y control de créditos
- Autenticación y seguridad
- Integración externa y despliegue

## Stack tecnológico seleccionado
- **Backend:** Python con FastAPI (API REST)
- **Frontend:** Node.js con React + Vite (aplicación web responsiva)
- **Base de datos y caché:** MySQL (esquemas normalizados) y Redis (memoria caché recurrente para optimizar consumo de tokens)
- **Infraestructura y despliegue:** Contenedores Docker alojados en servidor con dominio propio y enrutamiento/protección mediante Cloudflare

## Arquitectura del sistema
El sistema sigue una arquitectura cliente-servidor desacoplada y contenerizada en Docker. Los usuarios acceden desde el navegador al frontend en React + Vite a través de un dominio propio enrutado con Cloudflare.

El frontend se comunica mediante HTTPS con la API REST en FastAPI, la cual separa la autenticación de usuarios, la consulta previa en caché (Redis) para reutilizar inferencias existentes y ahorrar tokens, la orquestación de modelos LLM apoyada en reglas fiscales de la LIVA, la carga por lotes en CSV y la administración de reglas e historial. La persistencia de usuarios, productos, reglas fiscales e historial de consultas se almacena en MySQL.

![Diagrama de componentes del sistema](assets/arquitectura-componentes.png)

![](image.png)

Los diagramas completos (conceptual, componentes, despliegue, secuencias y flujo de datos) se encuentran documentados dentro de `docs/`.

## Estructura del repositorio
- `docs/` — entregables de investigación, wireframes y arquitectura
- `src/backend/` — API REST en FastAPI y motor de inferencia
- `src/frontend/` — aplicación web en React + Vite
- `tests/backend/` y `tests/frontend/` — pruebas unitarias y de integración
- `assets/` — recursos gráficos y diagramas del proyecto

## Integrantes y sus usuarios de GitHub
- Manriquez Guerrero Ramón — `(pendiente)`
- Ureta Armenta Carlos Ariel — `@Cybercomander`
- Zepeda Avila Luis Carlos — `@LukasMoriarty`

## Enlace al prototipo de alta fidelidad
- Pendiente de enlazar (en desarrollo en Figma)
