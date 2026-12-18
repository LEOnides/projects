# Slide 4: Alcance del proyecto

**Título:** De 642 páginas publicadas, el proyecto trabaja 65

## Contenido del slide

| Cifra | Concepto | Detalle |
|---|---|---|
| 642 | Páginas publicadas | 14 secciones principales, según el sitemap |
| 536 | Fuera de alcance | Corporativo, negocios y socios, con 208 notas de prensa |
| 106 | Páginas para el consumidor | Beneficios, productos, cómo usarlos y soporte |
| 41 | Se quedan fuera | 13 sin contenido, 23 con poco contenido y 5 de seguridad |
| **65** | **Páginas con contenido que sí se trabajan** | En 5 secciones principales y 3 páginas sueltas |

**Las 65 páginas por sección**

| Páginas | Sección | Qué incluye |
|---|---|---|
| 40 | Pague con Visa | Tarjetas, solicitud, tecnologías, e-commerce |
| 8 | Promociones | Convenios y beneficios por marca |
| 5 | Visa Club | Cashback y cómo participar |
| 5 | Soporte | Ayuda y consulta de saldo |
| 4 | Sin contacto | Cómo y dónde pagar |
| 3 | Páginas sueltas | Click to Pay, Travel with Visa, Patrocinios |

**Qué se hace en ellas**
- **Copy:** guía de tono y reescritura de subtítulo, H1, H2 y H3, unos 550 titulares. No incluye párrafos.
- **UX:** 12 diseños, 4 plantillas y 8 landings, que cubren las 65 páginas.

Pie: Conteo con el sitemap público y el HTML de cada página, 18 dic 2026.

## De dónde sale cada número

**Fuente:** `https://www.visa.com.mx/sitemap.xml`, revisado el 18 dic 2026. 642 URLs únicas (645 entradas, 3 repetidas). Todas respondieron HTTP 200. Detalle por URL en `paginas-visa-por-alcance.md` y `.csv`.

**642 y 14 secciones.** Total de URLs únicas. Las 14 secciones son las rutas principales con más páginas: acerca-de-visa 219, dirija-su-negocio 100, asociandose-con-nosotros 79, pague-con-visa 55, supporting-info 47, la-diferencia-visa 23, visa-club 23, products 21, soluciones 13, soporte 12, promociones 9, legal 7, our-purpose 7, services 6. Hay además unas 30 URLs sueltas en otras rutas.

**536 fuera de alcance.** Todo lo que no es de consumidor. Incluye 208 notas de prensa dentro de acerca-de-visa (sala-de-noticias), 100 de negocios, 79 de socios, 47 de supporting-info, productos y soluciones para empresas, legal y páginas de error.

**106 de consumidor.** Clasificadas por ruta, sin abrir cada página:
- Beneficios y promociones: 38 (visa-club, promociones, portal de beneficios, promociones de Pague con Visa)
- Productos: 33 (tarjetas y solicita-tu-tarjeta)
- Cómo usarlos y dónde pagar: 23 (sin contacto, e-commerce, tecnologías, Click to Pay consumidores)
- Soporte y seguridad: 12

**Medición de contenido.** Se descargó el HTML de cada URL y se contaron las palabras del cuerpo, sin menú ni pie. Sin contenido: menos de 20 palabras. Poco contenido: 20 a 79. Con contenido: 80 o más.

**41 que se quedan fuera, 65 que se trabajan.**

| Concepto | Páginas |
|---|---|
| Consumidor | 106 |
| Sin contenido | -13 |
| Poco contenido | -23 |
| Con contenido | 70 |
| De seguridad (La diferencia Visa y Soporte) | -5 |
| **En alcance** | **65** |

**550 titulares.** Suma de etiquetas H1 (67), H2 (231) y H3 (253) del cuerpo de las 65 páginas: 551. No incluye los subtítulos. Puede contar algún titular repetido de plantilla, así que es una estimación.

**12 diseños (propuesta, por confirmar).**

| Tipo | Páginas | Diseño |
|---|---|---|
| Ficha de tarjeta | 24 | 1 plantilla |
| Ficha de tecnología | 9 | 1 plantilla |
| Promoción o convenio | 8 | 1 plantilla |
| Ayuda y soporte | 5 | 1 plantilla |
| Sin contacto | 5 | 1 landing |
| Visa Club | 5 | 1 landing |
| Portal de beneficios, e-commerce, checkout | 5 | 2 landings |
| Click to Pay, Travel with Visa, Patrocinios | 3 | 3 landings |
| Otras | 1 | Cubierta por plantilla |

Total: 4 plantillas y 8 landings.

## Límites

- La clasificación por sección es por ruta de la URL, no por lectura del contenido.
- Solo se ve lo que el servidor entrega en el HTML. Si una página arma su contenido con JavaScript (por ejemplo las ofertas de Visa Club), puede aparecer con poco o nada de texto aunque se vea completa en pantalla.
- Las 12 plantillas y landings son una propuesta de agrupación que falta validar con el equipo de diseño.
