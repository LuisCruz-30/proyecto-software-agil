
# DESARROLLO DE LA PRÁCTICA DE LABORATORIO 01
  Cruz Esquivel Luis Josmell - Paz Romero Álvaro Joseph

## 3. Aplicación de 3 principios ágiles AL proyecto de e-commerce

### Principio 1: "Entregar frecuentemente software funcionando"

**Aplicación concreta:**
Se aplicará desplegando una versión nueva cada 2 semanas (sprint). Por ejemplo, en las semanas 1-2 se pondrá en producción un carrito de compras básico y en las semanas 3-4 se integrará una pasarela de pago. Esto permite que los usuarios den feedback temprano, los errores se detecten rápido y genera confianza en el negocio. Técnicamente se implementará con un pipeline CI/CD automático que haga pruebas automáticas antes de cada cambio.

### Principio 2: "Colaboración con el cliente sobre negociación contractual"

**Aplicación concreta:**
Se aplicará con reuniones semanales de 30 minutos con el dueño del negocio. Por ejemplo, el lunes se muestra un prototipo de una nueva funcionalidad, el cliente da feedback, se ajusta y el viernes va a producción. Esto permite que los requisitos se validen temprano sin sorpresas y el cliente ve el progreso real cada semana. Técnicamente se usará Figma o Miro para compartir diseños, Slack para comunicación diaria y demostraciones vivas del producto.

### Principio 3: "Respuesta ante el cambio sobre seguimiento de un plan"

**Aplicación concreta:**
Se aplicará con un backlog flexible que se prioriza semanalmente según métricas. Por ejemplo, si los usuarios reportan un error en el checkout que causa mucho abandono, se pausa la nueva funcionalidad y se arregla en el sprint actual. Esto impacta inmediatamente en el negocio y no se desperdician meses en un plan perfecto que queda obsoleto. Técnicamente se usará Jira o GitHub para gestión y reuniones diarias cortas para replanificar.

---

## 4. Estructura de carpetas del repositorio

proyecto-software-agil/
│
├── backend/
│
├── frontend/
│
└── docs/
    ├── comparativa.md    # Cuadro comparativo y comparación de metodologías en proyectos (Entregable 1 y Entregable 2)
    └── manifiesto.md     # Aplicación de principios (Entregable 3)

---

## 5. Conclusiones

Como conclusiones finales, se puede mencionar que no existe una metodología perfecta para todos los proyectos, sino que depende del contexto. Las metodologías tradicionales funcionan bien cuando los requisitos son claros y no cambian mucho, mientras que las ágiles son mejores cuando hay incertidumbre y se necesita adaptarse rápido. En proyectos con regulaciones estrictas, lo mejor es un enfoque híbrido que combine lo mejor de ambos mundos. También vimos que aplicar los principios ágiles no es solo seguir reglas, sino cambiar la forma de trabajar: entregar valor rápido, colaborar con el cliente y estar dispuesto a cambiar el plan cuando sea necesario. Esta práctica nos permitió comprender que la elección de la metodología correcta es tan importante como la tecnología que se usa para desarrollar el software.