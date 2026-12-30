# Aegis 360 — guía para asistentes de programación

Aegis 360 es un garaje digital para carros, motos, bicicletas, scooters, eléctricos y flotas en Colombia (Bogotá primero). Lo desarrolla Prestige Service Group S.A.S. Fundador y CEO: Carlos Walther Rodríguez Celis. Cofundadora: Anamaría Rodríguez Celis.

## Estado actual

- **Etapa:** TRL 4 (prototipo Alpha), BRL 3, CRL 2. Sin clientes ni ingresos todavía.
- **Lo que existe:** una sola página, `index.html` (HTML, CSS y JavaScript sin frameworks), publicada en GitHub Pages: https://carloswrc.github.io/aegis360
- **Datos:** todo es demo. Se guarda en `localStorage` del navegador del visitante (clave `aegis360_demo_v1`). No hay backend ni base de datos.
- **Cuentas (simuladas):** el visitante crea un perfil en el navegador, sin contraseña: personal (hasta 4 vehículos) o de flota y empresa (más de 4, con razón social, NIT y conductor por vehículo). La cuenta pide tipo y número de documento para alinearse con SIMIT y RUNT. No son cuentas reales; cuando haya backend, el acceso será con código al correo y aceptación de la política de datos.
- **Integraciones simuladas:** pagos (PSE, Nequi, Daviplata, tarjeta), aseguradoras, talleres aliados, dispositivo OBD2 + GPS y el envío del reporte de siniestro. Ninguna está conectada.
- **Mapa:** Leaflet 1.9.4 desde cdnjs, con teselas de OpenStreetMap y un filtro CSS oscuro.
- **QR:** `vendor/qrcode-generator-1.4.4.js` (Kazuhiko Arase, licencia MIT en la cabecera del archivo), servido desde el mismo sitio.

## Módulos de la página (pestañas)

Inicio (mensaje «Prevenir sale más barato», maqueta de celular con datos de ejemplo, cifras verificadas del RUNT sobre SOAT y técnico-mecánica vencidos y de seguridad vial y seguros: OMS y Fasecolda, citadas en la página) · Demo en vivo (flota simulada en Bogotá, falla OBD2 y siniestro en la Calle 80) · Mi garaje (multi-vehículo con alertas, verificación SIMIT registrada por el usuario con enlace a la consulta oficial, checklist de seguridad y documentos, fotos y ficha técnica para compartir por WhatsApp, correo o PDF, más una carta de venta tipo coleccionable en imagen con QR; el QR lleva los datos básicos codificados en el enlace `#carta=` y abre una vista de solo lectura, sin backend) · Análisis IA (reglas de mantenimiento, no un modelo real; incluye huella de carbono estimada por vehículo y por garaje con factores EPA, ahorros de referencia del DOE de EE. UU. y rendimiento editable en la ficha, más un simulador de ejemplo de CO₂ evitable en una flota) · Talleres y servicios (agendamiento con pago anticipado) · Tienda (Tarjeta Aegis simulada: saldo, recargas con bono por Bre-B, Nequi, Daviplata, PSE o tarjeta, recarga automática, límite diario y Kilómetros Aegis por compra, redimibles en Tienda y servicios) · Seguros · Combustible y carga (estaciones y precios ficticios, comparador, pago acercando el celular a un datáfono simulado, prepago con código QR, aceite y aditivos para recoger) · Planes y OBD2 (estados Demo funcional / Buscamos piloto / Próximamente, ilustración SVG propia del dispositivo y conectividad por tipo de vehículo: el OBD2 no es universal) · Siniestro.

## Reglas del proyecto

Las reglas de ingeniería vienen de ECC (Everything Claude Code, licencia MIT, `.claude/rules/LICENSE-ECC`): `common/` siempre, `web/` y `typescript/` para la web, y `react-native/` para la futura app móvil. Encima de ellas, estas reglas propias:

1. **Honestidad ante todo.** La página se muestra a evaluadores e inversionistas. Nunca agregues cifras de mercado, clientes, alianzas (por ejemplo Terpel, Sura o Seguros Bolívar), premios ni precios reales que no estén confirmados. Lo simulado se marca como DEMO o SIMULACIÓN.
2. **Pagos.** Nunca pidas ni guardes números de tarjeta o de cuenta en la demo. La Tarjeta Aegis real la emitiría una entidad financiera autorizada; el saldo de los clientes nunca queda en una cuenta de Aegis. Porcentajes de Kilómetros y bonos son de ejemplo hasta tener cifras de aliados y emisor. Los pagos reales irán por la pasarela del proveedor (PSE, Nequi, Daviplata), nunca por código propio.
3. **Seguros.** Aegis es canal digital; las pólizas las emite siempre una aseguradora o un intermediario autorizado. No escribas textos que presenten a Aegis como aseguradora.
4. **SIMIT y RUNT.** No hay integración automática: nunca inventes resultados de comparendos. El usuario consulta en el sitio oficial y registra lo que ve; los datos de ejemplo se marcan como ejemplo. La ficha no publica números de motor ni de chasis.
5. **Datos personales y ubicación.** La ubicación GPS se usa solo en el navegador y con permiso. Cuando exista backend, aplica la ley colombiana de protección de datos (consulta a un abogado: no inventes normas ni artículos).
6. **Mantenimiento.** Los intervalos de aceite y llantas son referencias generales; la página debe seguir diciendo que manda el manual del fabricante.
7. **Emergencias.** El botón de siniestro siempre ofrece llamar al 123 cuando hay heridos.
8. **Idioma.** Todo el texto visible va en español de Colombia.
9. **Accesibilidad.** La página pasa axe-core (WCAG 2 A y AA) en todas las pestañas: botones naranja con texto oscuro, `<main>` y enlace para saltar al contenido, y `nombrarCampos()` da nombre accesible a los campos que se crean dinámicamente. Revisa con axe antes de cada entrega.

## Próxima fase (cuando haya backend)

Backend y base de datos, app móvil (React Native / Expo), integración del dispositivo OBD2 + GPS, pasarela de pagos, y alianzas reales con talleres y una aseguradora. Antes de cada entrega, pasa una revisión de seguridad (`common/security.md`, `web/security.md`).
