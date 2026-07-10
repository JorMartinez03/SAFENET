# SafeNet

**Diagnóstico de Seguridad Digital** — Herramienta interactiva para evaluar el nivel de vulnerabilidad digital de jóvenes ante ciberacoso, suplantación de identidad, violación de privacidad y exclusión digital.

Forma parte del **Protocolo MOCIBA 2024-2026**, una iniciativa orientada a la prevención de delitos digitales contra niños, niñas y adolescentes.

## Características

- **Cuestionario interactivo** con 10 preguntas sobre hábitos y experiencias digitales
- **Cálculo dinámico de puntuación** basado en respuestas y datos demográficos (edad y género)
- **Clasificación de riesgo en 4 niveles**: Alerta Roja, Riesgo Elevado, Vulnerabilidad Moderada, Seguro/Óptimo
- **Plan de mitigación personalizado** según el nivel de riesgo detectado
- **Descarga de informe en PDF** con resultado, recomendaciones y detalle completo de preguntas y respuestas
- **Animaciones fluidas** y diseño responsivo optimizado para dispositivos móviles y escritorio

## Tecnologías

- HTML5 semántico
- JavaScript (ES6+) — sin frameworks ni dependencias externas
- Tailwind CSS v3 (CDN)
- CSS3 con animaciones personalizadas
- Google Fonts — Plus Jakarta Sans

## Uso

1. Abre el archivo `index.html` en cualquier navegador moderno.
2. Selecciona tu edad y género en la pantalla inicial.
3. Responde las 10 preguntas sobre tu experiencia digital.
4. Obtén tu nivel de riesgo y recomendaciones personalizadas.
5. Descarga el informe completo en PDF con el botón **"Descargar Informe"**.

No se requiere servidor web, build system ni conexión a base de datos. Todo se ejecuta del lado del cliente.

## Estructura del proyecto

```
SafeNet/
├── index.html      # Aplicación completa (HTML + JS)
├── style.css       # Estilos personalizados
└── README.md       # Este archivo
```

## Licencia

Distribuido bajo licencia MIT. Consulta el archivo `LICENSE` para más información.
