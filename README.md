# SecurCAD Pro

Aplicación web responsiva de ingeniería, diseño en planos 2D y cotización comercial para sistemas de seguridad electrónica (CCTV, Alarmas y Control de Acceso).

## Características Principales
- **Plano CAD 2D Táctil y de Escritorio**: Carga de planos base, calibración de escala en metros, muros estructurales, pinch-to-zoom y barra flotante rápida para celular.
- **Apuntado Visual Inmediato**: Al colocar cámaras o sensores direccionales (PIR) permite orientar el cono de visión al instante (arrastre, toque en plano o brújula de 8 direcciones).
- **Cables Multi-Punto Editables**: Trazado por vértices sucesivos (`UTP Cat6`, `Alarma 4x22`, `Energía`) con edición posterior de esquinas, puntos intermedios y cálculo automático de holgura.
- **Parámetros Técnicos Opcionales**: Voltaje, consumo (`W`), modo (`ColorVu`, `IR Nocturno`, `PIR+MW`, `Fail-Safe NC/NO`), lente, grado IP y canal/zona reflejados en tiempo real y en balance eléctrico.
- **Cotización COP Personalizable**: Ediciones puntuales sin alterar el catálogo base, logo y datos de empresa configurables, incrustación automática del plano CAD, copia formateada para WhatsApp e impresión PDF.

## Despliegue en Vercel desde GitHub
1. Sube `index.html`, `vercel.json` y `README.md` a un repositorio en GitHub.
2. En [Vercel](https://vercel.com), selecciona **Add New Project**, importa el repositorio y haz clic en **Deploy** (Framework Preset: `Other`, sin comandos de build).
