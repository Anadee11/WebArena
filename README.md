





## Student Contribution

### Developer Information
- **Name:**  Ramírez Ramírez Lizeth
- **University:** Universidad Tecnológica (ING. Desarrollo y Gestión de Software)
- **Date:** 01 de Junio del 2026

### Proposed Improvements
1. Implementar documentación interactiva con Swagger para facilitar el onboarding de nuevos desarrolladores.
2. Agregar tests automatizados de integración para el flujo multi-tenant.
3. Optimizar las consultas a MongoDB con índices compuestos en tenantId + timestamp.
4. Implementar un sistema de caché con Redis para reducir latencia en catálogos frecuentes.
5. Agregar un dashboard de monitoreo en tiempo real para administradores.

### Observations
Miga-Co nace de una necesidad real en LATAM: las pastelerías artesanales carecen de herramientas digitales accesibles. La plataforma resuelve este problema mediante un modelo SaaS multi-tenant con arquitectura limpia por capas.

---

## Project Strengths (Actividad A)

1. **Arquitectura Limpia por Capas**  
   Separación clara entre Presentación, Aplicación, Dominio e Infraestructura. Esto facilita el mantenimiento, las pruebas unitarias y la evolución del sistema sin afectar capas externas.

2. **Modelo Multi-tenant con Aislamiento de Datos**  
   Uso del patrón *Shared Database con discriminador tenantId*. Cada pastelería tiene sus datos completamente separados a nivel lógico, con índices optimizados para consultas seguras y rápidas.

3. **Stack Tecnológico Moderno y Escalable**  
   - **Backend:** Node.js + Express.js (asíncrono no bloqueante).  
   - **Frontend:** React 18 + Vite (SPA reactiva).  
   - **Base de datos:** MongoDB Atlas (esquema flexible, ideal para evolucionar sin migraciones complejas).  
   - **Contenedores:** Docker + Compose (entornos homogéneos).

4. **Patrones de Diseño Aplicados Correctamente**  
   - *Middleware Chain (Express)*: Resolución de tenantId, validación JWT y logging como eslabones independientes.  
   - *Observer (React Context API)*: Theming dinámico por tenant sin sobrecarga.  
   - *Composite (React)*: Componentes reutilizables (ProductCard, TenantHeader) compartidos entre pastelerías.

5. **Enfoque en un Problema Real del Mercado LATAM**  
   Las pastelerías artesanales no tienen herramientas digitales pensadas para su escala. Miga-Co llena ese vacío integrando catálogo visual, personalización de productos, pagos y logística en una sola plataforma.

---

## Improvement Opportunities (Actividad B)

1. **Migrar de Express.js a NestJS a Largo Plazo**  
   Aunque Express funciona y el equipo lo conoce bien, NestJS ofrece inyección de dependencias nativa, módulos dinámicos para multi-tenant y mejor estructura para equipos grandes. Podría planearse una migración gradual.

2. **Implementar Caché Distribuida con Redis**  
   Los catálogos de productos se consultan con frecuencia. Un caché Redis reduciría latencia y carga sobre MongoDB, especialmente en horarios pico (días festivos, temporadas altas).

3. **Agregar Tests Automatizados en Pipelines de CI/CD**  
   El proyecto carece de pruebas unitarias y de integración documentadas. Integrar Jest + Supertest en un pipeline de GitHub Actions mejoraría la confiabilidad antes de cada despliegue.

4. **Mejorar la Documentación de APIs con OpenAPI/Swagger**  
   Actualmente no hay documentación interactiva de los endpoints REST. Implementar `swagger-jsdoc` permitiría a nuevos desarrolladores entender rápidamente el contrato de la API.

5. **Implementar un Sistema de Logs Centralizado**  
   Con múltiples tenants, es difícil depurar errores específicos. Agregar Winston o Pino con transporte a servicios como Datadog o ELK facilitaría el monitoreo y la trazabilidad.

---

## Technology Stack Table (Actividad C)

| Technology | Purpose | Version |
| :--- | :--- | :--- |
| **React 18** | Frontend SPA. UI reactiva con componentes reutilizables | 18.2.0 |
| **Vite** | Build tool y dev server. Bundling rápido y HMR | 4.x |
| **Node.js** | Entorno de ejecución para el backend | 18.x o superior |
| **Express.js** | Framework backend minimalista. API REST y middleware chain | 4.18.x |
| **TypeScript** | Tipado estático entre capas. Evita errores en tiempo de ejecución | 5.x |
| **MongoDB Atlas** | Base de datos NoSQL. Esquema flexible y discriminador tenantId | 6.x |
| **JWT + bcrypt** | Autenticación stateless con tenantId embebido | Latest |
| **Docker + Compose** | Contenedorización para entornos homogéneos (dev/prod) | Latest |
| **React Router DOM** | Enrutamiento del lado del cliente | 6.x |
| **Axios** | Cliente HTTP para consumo de API REST | 1.x |

---

## Functional Requirements

| ID | Requisito Funcional |
| :--- | :--- |
| **RF-01** | El sistema deberá permitir el registro de pastelerías (tenants) con datos de negocio, dirección y configuración visual. |
| **RF-02** | El sistema deberá autenticar usuarios (dueños/empleados) mediante JWT con tenantId embebido en el token. |
| **RF-03** | El sistema deberá mostrar un catálogo de productos por tenant, con imágenes, descripción, precio y opciones de personalización. |
| **RF-04** | El sistema deberá permitir agregar productos al carrito de compras, calculando subtotales y aplicando descuentos si existen. |
| **RF-05** | El sistema deberá calcular el costo de envío en tiempo real basado en la dirección del cliente y la ubicación de la pastelería. |
| **RF-06** | El sistema deberá integrar una pasarela de pagos (Mercado Pago / Stripe) para procesar transacciones de forma segura. |
| **RF-07** | El sistema deberá permitir a los clientes rastrear el estado de su pedido (pendiente, confirmado, en preparación, en camino, entregado). |
| **RF-08** | El sistema deberá aislar los datos por tenant mediante un discriminador tenantId en cada colección de MongoDB. |
| **RF-09** | El sistema deberá aplicar la identidad visual de cada pastelería (colores, logo, tipografía) mediante Context API + CSS variables. |
| **RF-10** | El sistema deberá generar reportes de ventas por período (día, semana, mes) para que cada tenant pueda analizar su negocio. |

# 📸 Evidencias de la Práctica

## Evidencia 1: Fork del repositorio creado
<img width="1919" height="970" alt="image" src="https://github.com/user-attachments/assets/e729c3b5-d624-4f5a-81b7-76618ee57466" />


## Evidencia 2: Configuración de remotos - `git remote -v`
<img width="1913" height="1010" alt="Captura de pantalla 2026-06-01 185007" src="https://github.com/user-attachments/assets/64729663-eb56-474e-ad52-bb19fad2251e" />


## Evidencia 3: Ramas del proyecto - `git branch`
<img width="1247" height="320" alt="image" src="https://github.com/user-attachments/assets/7e68e398-83af-4849-b132-989e54346abd" />


## Evidencia 4: Historial de commits - `git log --oneline`
<img width="1256" height="584" alt="image" src="https://github.com/user-attachments/assets/ae9a57c2-fb99-4680-bf55-3710a174a767" />


## Evidencia 5: Pull Request creado
<img width="1919" height="970" alt="Captura de pantalla 2026-06-01 192558" src="https://github.com/user-attachments/assets/ef3967a5-4f1f-4a59-8045-9b75b90e03cc" />

## Evidencia 6: URL del Pull Request
https://github.com/LiizethRR/WebArena/pull/2

## Reto: 
<img width="1918" height="981" alt="image" src="https://github.com/user-attachments/assets/b20ac046-bfa4-40aa-91ca-b7f37a23c16c" />



## Architecture Diagram (Actividad D)

```mermaid
graph TB
    subgraph "Cliente (Browser)"
        A[React SPA<br/>Componentes + Context API]
    end

    subgraph "Backend - Express.js"
        B[Middleware Chain<br/>CORS → Logger → tenantId → JWT]
        C[Controladores<br/>Producto, Pedido, Auth]
        D[Servicios<br/>Lógica de negocio]
        E[Repositorios<br/>Acceso a datos]
    end

    subgraph "Infraestructura"
        F[(MongoDB Atlas<br/>Colecciones c/ tenantId)]
        G[Docker Container<br/>Node.js + Express]
    end

    subgraph "Patrones de Diseño"
        H[Middleware Chain<br/>Chain of Responsibility]
        I[Observer<br/>React Context]
        J[Composite<br/>Componentes UI]
        K[Singleton<br/>Módulos compartidos]
    end

    A -- "HTTP / JSON" --> B
    B --> C
    C --> D
    D --> E
    E --> F
    G --> G

    style A fill:#61dafb,stroke:#20232a,stroke-width:2px
    style B fill:#68a063,stroke:#333,stroke-width:2px
    style F fill:#4db33d,stroke:#333,stroke-width:2px
    style H fill:#ffc107,stroke:#333,stroke-width:1px
    style I fill:#ffc107,stroke:#333,stroke-width:1px
    style J fill:#ffc107,stroke:#333,stroke-width:1px
    style K fill:#ffc107,stroke:#333,stroke-width:1px
