# Fichas de 53 conectores MCP para ventas y marketing

Qué puede leer y cambiar la IA en cada herramienta, qué plan necesitas y qué saber antes de conectarla. De la A a la Z. Datos leídos en las páginas de cada fabricante el 30 de diciembre de 2026.

[Volver a la lista](README.es.md) | [English](TOOLS.md)

## Ahrefs

Consulta palabras clave, enlaces, posiciones y menciones en IA, y crea o cambia proyectos y listas de palabras clave.

- **Servidor MCP:** `https://api.ahrefs.com/mcp/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/ahrefs). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** palabras clave, enlaces, posiciones, menciones en IA
- **Escribe:** proyectos y competidores, listas de palabras clave, informes de Brand Radar, publicaciones en redes
- **Plan necesario:** Lite, Standard, Advanced o Enterprise
- **Precio:** 119 € al mes. Lite, con 200.000 unidades de API
- **Antes de conectar:** El plan Starter (27 €) y el gratuito no incluyen el conector. La IA también puede borrar proyectos.
- **Fuentes:** [documentación](https://docs.ahrefs.com/en/mcp/docs/introduction), [precios](https://ahrefs.com/pricing), [guía de Ahrefs de LeverCrew](https://www.levercrew.com/es/herramientas-ia/ahrefs/)

```bash
claude mcp add --transport http ahrefs https://api.ahrefs.com/mcp/mcp
```

## Apify

Busca y ejecuta herramientas ya hechas, llamadas Actors, que recogen datos de redes sociales, mapas, tiendas y webs.

- **Servidor MCP:** `https://mcp.apify.com`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/apify-773fbb). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** datos de redes sociales, Google Maps, páginas web, resultados anteriores
- **Escribe:** recogidas de datos
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** 5 $ de uso al mes, sin tarjeta.
- **Precio:** 19 $ al mes. Starter, con 19 $ de uso incluido
- **Antes de conectar:** Cada Actor tiene su precio. Para redes sociales y mapas, añade el servidor por su dirección.
- **Fuentes:** [documentación](https://docs.apify.com/platform/integrations/mcp), [precios](https://apify.com/pricing)

```bash
claude mcp add --transport http apify https://mcp.apify.com
```

## Apollo

Busca personas y empresas, añade sus emails y teléfonos y las mete en secuencias de email.

- **Servidor MCP:** `https://mcp.apollo.io/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/apollo-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** personas, empresas, ofertas de empleo, resultados de secuencias
- **Escribe:** contactos, oportunidades, secuencias de email, emails sueltos
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** 75 créditos por usuario al mes. La búsqueda pide un email de empresa.
- **Precio:** 49 $ por usuario al mes, con pago anual. Basic, con 2.500 créditos por usuario
- **Antes de conectar:** Los créditos que no usas se pierden al acabar el mes. Una búsqueda en proveedores de datos extra puede gastar créditos aunque no encuentre nada.
- **Fuentes:** [documentación](https://docs.apollo.io/docs/apollo-mcp), [precios](https://www.apollo.io/pricing), [guía de Apollo de LeverCrew](https://www.levercrew.com/es/herramientas-ia/apollo/)

```bash
claude mcp add --transport http apollo https://mcp.apollo.io/mcp
```

## Attio

Consulta y actualiza contactos y oportunidades, busca en emails y llamadas y crea notas y tareas.

- **Servidor MCP:** `https://mcp.attio.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/attio). Inicio de sesión: con tu cuenta.
- **Lee:** personas y oportunidades, emails, grabaciones de llamadas (plan Pro), informes de ventas
- **Escribe:** personas y oportunidades, notas y tareas, listas, campos personalizados
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** Hasta 3 usuarios y 50.000 registros.
- **Precio:** 45 € al mes. Plus, con un usuario. Cada usuario extra cuesta 39 €.
- **Antes de conectar:** El conector pide a la IA que confirme contigo cada cambio. Para leer no hace falta confirmación.
- **Fuentes:** [documentación](https://docs.attio.com/mcp/overview), [precios](https://attio.com/pricing)

```bash
claude mcp add --transport http attio https://mcp.attio.com/mcp
```

## Brevo

Lee resultados de campañas, contactos y segmentos, y guarda borradores de email y SMS que tú envías.

- **Servidor MCP:** `https://mcp.brevo.com/v1/brevo/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/brevo). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** resultados de campañas, contactos y listas, segmentos, campañas de SMS
- **Escribe:** borradores de email, plantillas de email, borradores de SMS
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** Hasta 300 emails al día.
- **Precio:** 9 $ al mes. Starter, desde 5.000 emails
- **Antes de conectar:** El conector del directorio de Claude no puede enviar ni programar campañas. Una conexión directa con clave puede leer y cambiar todo.
- **Fuentes:** [documentación](https://developers.brevo.com/docs/mcp-protocol), [precios](https://www.brevo.com/pricing/)

```bash
claude mcp add --transport http brevo https://mcp.brevo.com/v1/brevo/mcp
```

## Canva

Busca tus diseños, crea otros a partir de una descripción, los edita y los exporta en PDF, PNG o vídeo.

- **Servidor MCP:** `https://mcp.canva.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/canva-connector). Inicio de sesión: con tu cuenta.
- **Lee:** diseños, carpetas, comentarios, kits de marca
- **Escribe:** diseños nuevos, cambios en diseños, comentarios, archivos exportados
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** Buscar, crear, editar y exportar diseños.
- **Precio:** 12 € al mes. Pro, para una persona
- **Antes de conectar:** Necesitas Pro o superior para cambiar tamaños, usar kits de marca y rellenar textos automáticamente.
- **Fuentes:** [documentación](https://www.canva.dev/docs/apps/mcp/), [precios](https://www.canva.com/pricing/), [guía de Canva de LeverCrew](https://www.levercrew.com/es/herramientas-ia/canva/)

```bash
claude mcp add --transport http canva https://mcp.canva.com/mcp
```

## Clay

Busca personas y empresas, añade datos de contacto y de empresa y ejecuta los flujos que tu equipo creó en Clay.

- **Servidor MCP:** `https://api.clay.com/v3/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/clay). Inicio de sesión: con tu cuenta.
- **Lee:** personas, empresas, emails y teléfonos, créditos restantes
- **Escribe:** flujos de Clay, registros del CRM, contactos en secuencias
- **Plan necesario:** Todos los planes, incluido el gratuito. Los cambios en el CRM empiezan en el plan Growth.
- **Gratis:** 100 créditos de datos y 500 acciones al mes, sin teléfonos.
- **Precio:** 50 $ al mes. Flex, con 500 créditos de datos y 3.000 acciones
- **Antes de conectar:** Las páginas de Clay no coinciden en si una búsqueda vacía gasta créditos. En los planes de pago, pon antes un límite de créditos por persona.
- **Fuentes:** [documentación](https://university.clay.com/docs/using-clay-in-claude), [precios](https://www.clay.com/pricing), [guía de Clay de LeverCrew](https://www.levercrew.com/es/herramientas-ia/clay/)

```bash
claude mcp add --transport http clay https://api.clay.com/v3/mcp
```

## Close

Busca y actualiza clientes potenciales y oportunidades, consulta la actividad de ventas y escribe plantillas de email y SMS.

- **Servidor MCP:** `https://mcp.close.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/close). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** clientes potenciales y contactos, oportunidades, actividad de ventas, plantillas
- **Escribe:** clientes potenciales y contactos, oportunidades, plantillas de email y SMS, flujos
- **Plan necesario:** Todos los planes
- **Precio:** 19 $ al mes. Solo, para un usuario. Los equipos empiezan en 49 $ por usuario.
- **Antes de conectar:** Eliges el acceso al conectar: solo lectura, cambios seguros o acceso completo con borrados.
- **Fuentes:** [documentación](https://help.close.com/docs/mcp-server), [precios](https://www.close.com/pricing)

```bash
claude mcp add --transport http close https://mcp.close.com/mcp
```

## Crunchbase

Consulta empresas, rondas de inversión e inversores y guarda los resultados en una lista.

- **Servidor MCP:** `https://mcp.crunchbase.com/`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/crunchbase-mcp). Inicio de sesión: con tu cuenta.
- **Lee:** perfiles de empresa, rondas de inversión, inversores, personas
- **Escribe:** listas de empresas
- **Plan necesario:** Free, Pro o Business
- **Gratis:** Una cantidad de datos al mes. Crunchbase no publica cuánta.
- **Precio:** 99 $ por usuario al mes. Pro, con una cantidad mensual de datos
- **Antes de conectar:** Las consultas se paran cuando se acaban los datos del mes. Crunchbase no publica la cantidad de Free y Pro.
- **Fuentes:** [documentación](https://data.crunchbase.com/docs/mcp-overview), [precios](https://www.crunchbase.com/buy/select-product)

```bash
claude mcp add --transport http crunchbase https://mcp.crunchbase.com/
```

## Crustdata

Busca personas y empresas, añade datos de perfil y avisa cuando cambia una empresa o una persona.

- **Servidor MCP:** `https://mcp.crustdata.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/crustdata). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** personas, empresas, emails y teléfonos de trabajo, ofertas de empleo
- **Escribe:** alertas de cambios, mensajes a Slack
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** Créditos gratis. La cantidad no está publicada.
- **Precio:** Pago por uso. Créditos cuando los necesitas. El precio no está publicado.
- **Antes de conectar:** La documentación coloca la búsqueda de emails y teléfonos en los planes Enterprise.
- **Fuentes:** [documentación](https://docs.crustdata.com/for-agents/mcp), [precios](https://crustdata.com/pricing)

```bash
claude mcp add --transport http crustdata https://mcp.crustdata.com/mcp
```

## DataForSEO

Consulta resultados de búsqueda, volúmenes de palabras clave, enlaces, auditorías web y menciones en respuestas de IA.

- **Servidor MCP:** `https://mcp.dataforseo.com/v3/mcp`
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** resultados de Google, volúmenes de búsqueda, enlaces, menciones en IA
- **Escribe:** Nada: solo consulta
- **Plan necesario:** Cualquier cuenta con saldo. No hay planes.
- **Gratis:** 1 $ de crédito de prueba, una sola vez.
- **Precio:** 50 $ en un pago. Pago mínimo. El saldo no caduca.
- **Antes de conectar:** Cada consulta se descuenta del saldo. Una página de resultados de Google cuesta desde 0,0006 $.
- **Fuentes:** [documentación](https://dataforseo.com/model-context-protocol), [precios](https://dataforseo.com/pricing), [guía de DataForSEO de LeverCrew](https://www.levercrew.com/es/herramientas-ia/dataforseo/)

```bash
claude mcp add --transport http dataforseo https://mcp.dataforseo.com/v3/mcp
```

## DesignerBox

Crea fotos de producto, anuncios y vídeos cortos a partir de una petición escrita, con tu kit de marca.

- **Servidor MCP:** `https://mcp.designerbox.ai/api`
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta.
- **Lee:** kit de marca, flujos de trabajo y apps guardados, tus imágenes y vídeos, plan y créditos
- **Escribe:** imágenes y anuncios, vídeos, avatares, perfil de marca, ejecución de flujos de trabajo
- **Plan necesario:** Todos los planes pueden crear imágenes desde el chat, incluido el gratuito. Para usar tus propias fotos de producto y escribir tus propios prompts necesitas Pro. Para crear vídeos necesitas el plan siguiente, de 75 € al mes. Desde el 1 de enero de 2027, en la UE solo las empresas con un número de IVA válido (NIF-IVA) pueden contratar un plan de pago.
- **Gratis:** Imágenes para uso personal, con marca de agua.
- **Precio:** 15 € al mes. Primer plan de pago, para uso personal. Pro cuesta 35 € y añade tus propias fotos, tus propios prompts y la licencia para anuncios y tiendas.
- **Antes de conectar:** Cada imagen o vídeo gasta créditos de tu plan. El chat te pide permiso antes de gastarlos, y puedes desactivar esa pregunta en la app del chat. La IA también puede borrar imágenes, vídeos y flujos de trabajo.
- **Transparencia:** uno de los fundadores de LeverCrew dirige esta herramienta.
- **Fuentes:** [documentación](https://designerbox.ai/mcp/docs), [precios](https://designerbox.ai/es/pricing)

```bash
claude mcp add --transport http designerbox https://mcp.designerbox.ai/api
```

## ElevenLabs

Crea locuciones, imágenes, vídeo y música a partir de una descripción, y crea agentes de voz.

- **Servidor MCP:** `https://api.elevenlabs.io/v1/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/elevenlabs). Inicio de sesión: con tu cuenta.
- **Lee:** agentes de voz, transcripciones de llamadas, voces, audio que transcribes
- **Escribe:** locuciones, imágenes y vídeo, música y sonidos, agentes de voz
- **Plan necesario:** Las páginas que leímos no nombran ningún plan
- **Gratis:** 10.000 créditos al mes, sin licencia comercial.
- **Precio:** 6 $ al mes. Starter, con 30.000 créditos
- **Antes de conectar:** El conector del directorio de Claude no crea imágenes, vídeo ni música. Para eso, añade la dirección del servidor.
- **Fuentes:** [documentación](https://elevenlabs.io/docs/eleven-api/resources/mcp-server), [precios](https://elevenlabs.io/pricing), [guía de ElevenLabs de LeverCrew](https://www.levercrew.com/es/herramientas-ia/elevenlabs/)

```bash
claude mcp add --transport http elevenlabs https://api.elevenlabs.io/v1/mcp
```

## Exa

Busca en la web, lee páginas y hace investigaciones largas que pueden crear listas de empresas o personas.

- **Servidor MCP:** `https://mcp.exa.ai/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/exa-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** resultados de búsqueda, páginas web, empresas y personas, informes
- **Escribe:** Nada: solo consulta
- **Plan necesario:** Todos los planes. La búsqueda básica funciona también sin cuenta.
- **Gratis:** 10 $ de crédito al mes.
- **Precio:** 4 $ por 1.000 búsquedas Lite. Las búsquedas Auto cuestan 7 $.
- **Antes de conectar:** Los emails (0,02 $) y teléfonos (0,07 $) que encuentra la investigación se pagan aparte.
- **Fuentes:** [documentación](https://exa.ai/docs/get-started/exa-mcp), [precios](https://exa.ai/pricing)

```bash
claude mcp add --transport http exa https://mcp.exa.ai/mcp
```

## Firecrawl

Busca en la web y lee páginas y PDF, para que la IA investigue empresas y competidores.

- **Servidor MCP:** `https://mcp.firecrawl.dev/v2/mcp-oauth`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/firecrawl-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** resultados de búsqueda, páginas web, PDF, listas de datos
- **Escribe:** Nada: solo consulta
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** 1.000 créditos al mes, sin tarjeta.
- **Precio:** 19 $ al mes. Hobby, con 15.000 créditos
- **Antes de conectar:** Leer una página cuesta 1 crédito. Una página que no existe (error 404) también cuesta 1 crédito.
- **Fuentes:** [documentación](https://docs.firecrawl.dev/mcp-server), [precios](https://www.firecrawl.dev/pricing)

```bash
claude mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp-oauth
```

## FullEnrich

Busca personas y empresas, encuentra emails de trabajo y móviles y exporta la lista en un archivo.

- **Servidor MCP:** `https://mcp.fullenrich.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/fullenrich-mcp). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** personas, empresas, emails de trabajo, móviles
- **Escribe:** Nada: solo consulta
- **Plan necesario:** Pro, Enterprise o la prueba gratuita
- **Precio:** 29 € al mes. Pro, con 500 créditos
- **Antes de conectar:** El conector no pregunta antes de gastar créditos. Pide a la IA que te enseñe primero el coste.
- **Fuentes:** [documentación](https://help.fullenrich.com/en/articles/14190120-mcp-server), [precios](https://fullenrich.com/pricing)

```bash
claude mcp add --transport http fullenrich https://mcp.fullenrich.com/mcp
```

## Google Ads

Muestra resultados de campañas y añade recursos, etiquetas y palabras clave negativas. No crea campañas ni cambia presupuestos.

- **Servidor MCP:** Lo instalas tú
- **Conexión:** Lo instala una persona técnica con la guía del fabricante. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** informes de campañas, términos de búsqueda, palabras clave, cuentas
- **Escribe:** recursos de texto e imagen, etiquetas, palabras clave negativas
- **Plan necesario:** Cualquier cuenta y un proyecto de Google Cloud
- **Precio:** Solo pagas los anuncios. Sin suscripción. El servidor es de código abierto.
- **Antes de conectar:** Google no aloja este servidor. Lo instala una persona técnica, y antes Google debe aprobar el acceso a la API.
- **Fuentes:** [documentación](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server), [precios](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server), [guía de Google Ads de LeverCrew](https://www.levercrew.com/es/herramientas-ia/google-ads/)

## Google Analytics

Responde preguntas sobre visitantes, fuentes de tráfico y conversiones de tu web.

- **Servidor MCP:** Lo instalas tú
- **Conexión:** Lo instala una persona técnica con la guía del fabricante. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** informes de tráfico, visitas en tiempo real, embudos, ajustes de la cuenta
- **Escribe:** notas en informes, dimensiones personalizadas, eventos clave
- **Plan necesario:** Cualquier cuenta de Google Analytics y un proyecto de Google Cloud
- **Gratis:** Google Analytics estándar.
- **Precio:** Gratis. La versión estándar. El servidor es de código abierto.
- **Antes de conectar:** Google no aloja este servidor, así que lo instala una persona técnica. Solo lee hasta que activas el modo de escritura.
- **Fuentes:** [documentación](https://developers.google.com/analytics/devguides/MCP), [precios](https://marketingplatform.google.com/about/analytics/compare/), [guía de Google Analytics de LeverCrew](https://www.levercrew.com/es/herramientas-ia/google-analytics/)

## Holded

Responde preguntas sobre facturas y cobros, prepara presupuestos, añade contactos y mueve oportunidades del CRM.

- **Servidor MCP:** `https://mcp.holded.com/mcp`
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta.
- **Lee:** facturas y presupuestos, cobros y pagos, contactos y oportunidades, stock
- **Escribe:** presupuestos y facturas, contactos y oportunidades, notas, registros de pago
- **Plan necesario:** Todos los planes de pago. El plan gratuito Light no tiene acceso.
- **Precio:** 19 € al mes. Starter, para un autónomo
- **Antes de conectar:** Los planes para empresas empiezan en 34 € al mes sin impuestos. Al conectar eliges solo lectura o lectura y escritura.
- **Fuentes:** [documentación](https://www.holded.com/es/desarrolladores/mcp), [precios](https://www.holded.com/pricing), [guía de Holded de LeverCrew](https://www.levercrew.com/es/herramientas-ia/holded/)

```bash
claude mcp add --transport http holded https://mcp.holded.com/mcp
```

## HubSpot

Busca y actualiza registros del CRM, crea notas y tareas, muestra resultados de campañas y prepara borradores de email.

- **Servidor MCP:** `https://mcp.hubspot.com/anthropic`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/hubspot). Inicio de sesión: con tu cuenta.
- **Lee:** contactos y oportunidades, tickets, resultados de emails, tráfico de páginas
- **Escribe:** contactos y oportunidades, notas y tareas, borradores de email, páginas de destino
- **Plan necesario:** Todos los planes, incluidas las herramientas gratuitas
- **Gratis:** El CRM gratuito, sin fecha de fin.
- **Precio:** 20 $ por usuario al mes. Starter, para un usuario
- **Antes de conectar:** Un administrador de HubSpot debe aprobar el conector antes de que lo conecten otros usuarios.
- **Fuentes:** [documentación](https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude), [precios](https://www.hubspot.com/products/crm/starter), [guía de HubSpot de LeverCrew](https://www.levercrew.com/es/herramientas-ia/hubspot/)

```bash
claude mcp add --transport http hubspot https://mcp.hubspot.com/anthropic
```

## Hunter

Encuentra y comprueba emails de trabajo, guarda clientes potenciales e inicia secuencias de email.

- **Servidor MCP:** `https://mcp.hunter.io/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/hunter). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** emails de trabajo, comprobación de emails, empresas, resultados de secuencias
- **Escribe:** clientes potenciales y listas, secuencias de email, clientes potenciales del CRM
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** 50 créditos al mes y una cuenta de email.
- **Precio:** 49 € al mes. Starter, con 2.000 créditos
- **Antes de conectar:** Las páginas de Hunter no dan un precio para teléfonos. Los créditos del mes no pasan al siguiente.
- **Fuentes:** [documentación](https://hunter.io/mcp), [precios](https://hunter.io/pricing)

```bash
claude mcp add --transport http hunter https://mcp.hunter.io/mcp
```

## Instantly

Crea campañas de email, añade clientes potenciales, lee resultados y contesta a quien responde.

- **Servidor MCP:** `https://mcp.instantly.ai`
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** campañas y resultados, clientes potenciales, respuestas, cuentas de envío
- **Escribe:** campañas, clientes potenciales, respuestas
- **Plan necesario:** Un plan Outreach de pago con acceso a la API
- **Precio:** 47 $ al mes. Growth, con 5.000 emails al mes
- **Antes de conectar:** Las páginas de Instantly no coinciden sobre Growth. El centro de ayuda dice que Growth incluye la API. La tabla de precios no lo indica. Pregunta antes de pagar.
- **Fuentes:** [documentación](https://developer.instantly.ai/mcp/introduction), [precios](https://instantly.ai/pricing)

```bash
claude mcp add --transport http instantly https://mcp.instantly.ai
```

## Intercom

Busca en conversaciones y contactos, escribe artículos de ayuda y añade notas internas.

- **Servidor MCP:** `https://mcp.intercom.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/intercom-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** conversaciones y tickets, contactos, empresas, artículos de ayuda
- **Escribe:** artículos de ayuda, notas internas, estado de conversaciones
- **Plan necesario:** La documentación de Intercom no nombra ningún plan
- **Precio:** 39 $ por usuario al mes. Essential, para un usuario
- **Antes de conectar:** El conector del directorio de Claude solo llega a cuentas alojadas en EE. UU. Una cuenta en la UE necesita la dirección de la UE.
- **Fuentes:** [documentación](https://developers.intercom.com/docs/guides/mcp), [precios](https://www.intercom.com/pricing)

```bash
claude mcp add --transport http intercom https://mcp.intercom.com/mcp
```

## Klaviyo

Muestra resultados de campañas y flujos, consulta perfiles y segmentos y crea campañas y plantillas.

- **Servidor MCP:** `https://mcp.klaviyo.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/klaviyo). Inicio de sesión: con tu cuenta.
- **Lee:** informes de campañas, perfiles de clientes, listas y segmentos, artículos del catálogo
- **Escribe:** campañas, plantillas de email, flujos, perfiles
- **Plan necesario:** La documentación de Klaviyo no pone límite por plan
- **Gratis:** 250 perfiles activos y 500 emails al mes.
- **Precio:** 20 $ al mes. Plan Email, para 500 perfiles activos
- **Antes de conectar:** El servidor incluye una herramienta que envía campañas. Añade read-only=true a la dirección si la IA solo debe leer.
- **Fuentes:** [documentación](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server), [precios](https://www.klaviyo.com/pricing), [guía de Klaviyo de LeverCrew](https://www.levercrew.com/es/herramientas-ia/klaviyo/)

```bash
claude mcp add --transport http klaviyo https://mcp.klaviyo.com/mcp
```

## lemlist

Crea campañas de prospección, encuentra clientes potenciales y sus emails e inicia o pausa una campaña.

- **Servidor MCP:** `https://app.lemlist.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/lemlist). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** resultados de campañas, clientes potenciales y su estado, base de datos de personas
- **Escribe:** campañas, clientes potenciales, estado de las campañas
- **Plan necesario:** Plan Email o superior
- **Precio:** 69 $ al mes. Plan Email, con 50.000 emails al mes
- **Antes de conectar:** Los emails y teléfonos gastan créditos que se compran aparte, desde 20 $ al mes.
- **Fuentes:** [documentación](https://developer.lemlist.com/mcp/setup), [precios](https://www.lemlist.com/pricing)

```bash
claude mcp add --transport http lemlist https://app.lemlist.com/mcp
```

## Lusha

Busca contactos y empresas, añade emails y teléfonos y envía la lista a tu CRM.

- **Servidor MCP:** `https://mcp.lusha.com`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/lusha-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** contactos, empresas, señales de compra, empresas parecidas
- **Escribe:** tablas de Lusha, registros del CRM, perfiles de cliente ideal
- **Plan necesario:** Todos los planes, con límites en Free y Starter
- **Gratis:** 40 créditos al mes.
- **Precio:** 49,90 $ al mes. Starter, con 400 créditos para un usuario
- **Antes de conectar:** Los créditos de Starter no pasan al mes siguiente. Las páginas de Lusha no coinciden en si una búsqueda vacía gasta un crédito.
- **Fuentes:** [documentación](https://docs.lusha.com/mcp/overview), [precios](https://www.lusha.com/pricing/)

```bash
claude mcp add --transport http lusha https://mcp.lusha.com
```

## Mailchimp

Lee resultados de campañas y audiencias, crea segmentos y prepara campañas que tú confirmas.

- **Servidor MCP:** `https://mcp.mailchimp.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/intuit-mailchimp). Inicio de sesión: con tu cuenta.
- **Lee:** informes de campañas, audiencias, segmentos, productos vendidos
- **Escribe:** borradores de campaña, segmentos, emails de prueba, campañas programadas
- **Plan necesario:** Cualquier plan, incluido el gratuito
- **Gratis:** 250 contactos y 500 emails al mes.
- **Precio:** 12,18 € al mes. Essentials, para 500 contactos
- **Antes de conectar:** El conector del directorio de Claude solo planifica y crea borradores. Los informes y la programación necesitan la dirección del servidor.
- **Fuentes:** [documentación](https://mailchimp.com/developer/mcp/), [precios](https://mailchimp.com/pricing/marketing/)

```bash
claude mcp add --transport http mailchimp https://mcp.mailchimp.com/mcp
```

## Make

Ejecuta tus automatizaciones de Make desde el chat. En los planes de pago también las crea, cambia y borra.

- **Servidor MCP:** `https://mcp.make.com`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/make-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** automatizaciones, resultados, datos guardados
- **Escribe:** automatizaciones, datos guardados, webhooks, equipos
- **Plan necesario:** Todos los planes ejecutan automatizaciones. Los de pago también las crean.
- **Gratis:** 1.000 créditos al mes. La IA solo puede ejecutar automatizaciones.
- **Precio:** 12 $ al mes. Core, con 10.000 créditos
- **Antes de conectar:** La automatización debe estar activa y configurada para ejecutarse bajo demanda.
- **Fuentes:** [documentación](https://developers.make.com/mcp-server), [precios](https://www.make.com/en/pricing)

```bash
claude mcp add --transport http make https://mcp.make.com
```

## Meta Ads

Muestra resultados de anuncios de Facebook e Instagram y crea o edita campañas, anuncios, audiencias y pruebas A/B.

- **Servidor MCP:** `https://mcp.facebook.com/ads` (beta)
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** informes de campañas, calidad del píxel, errores del catálogo, registro de actividad
- **Escribe:** campañas y anuncios, audiencias, catálogos de productos, pruebas A/B
- **Plan necesario:** Cualquier cuenta publicitaria a la que Meta ya haya dado acceso
- **Precio:** Solo pagas los anuncios. Sin suscripción. Meta no cobra nada extra por conectar.
- **Antes de conectar:** No todas las cuentas tienen acceso todavía. Las campañas nuevas empiezan como borrador, y un administrador puede bloquear cambios de presupuesto.
- **Fuentes:** [documentación](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview), [precios](https://www.facebook.com/business/ads/pricing), [guía de Meta Ads de LeverCrew](https://www.levercrew.com/es/herramientas-ia/meta-ads/)

```bash
claude mcp add --transport http meta-ads https://mcp.facebook.com/ads
```

## More.You

Crea una página de link in bio, una sola página con todos tus enlaces para Instagram o TikTok, y lee sus visitas y clics.

- **Servidor MCP:** `https://mcp.more.you/api`
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta.
- **Lee:** páginas y enlaces, diseño de la página, visitas y clics, número de suscripciones por email
- **Escribe:** páginas, enlaces, productos y otros bloques, diseño de la página, dominio propio
- **Plan necesario:** Todos los planes, incluido el gratuito. Los límites de tu plan son los mismos que en el editor.
- **Gratis:** Una página, con las visitas y clics de los últimos 7 y 30 días.
- **Precio:** 7 $ al mes. Primer plan de pago. Añade tu propio dominio y quita la insignia de More.You.
- **Antes de conectar:** Las páginas nuevas empiezan sin publicar. En una página publicada, los visitantes ven cada cambio al momento.
- **Transparencia:** uno de los fundadores de LeverCrew dirige esta herramienta.
- **Fuentes:** [documentación](https://more.you/mcp/docs), [precios](https://more.you/es/pricing)

```bash
claude mcp add --transport http moreyou https://mcp.more.you/api
```

## n8n

Busca, ejecuta, prueba y crea flujos de n8n, como asignar un cliente potencial nuevo a la persona adecuada.

- **Servidor MCP:** La de tu cuenta de n8n
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/n8n). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** vistas previas de todos los flujos, flujos completos que activas, resultados, tablas de datos
- **Escribe:** flujos, ejecuciones, tablas de datos
- **Plan necesario:** Todos los planes alojados, o n8n en tu propio servidor
- **Gratis:** La Community Edition en tu propio servidor.
- **Precio:** 24 € al mes. Starter, con 2.500 ejecuciones
- **Antes de conectar:** Un propietario o administrador activa MCP y después cada flujo. Cada cuenta de n8n tiene su propia dirección.
- **Fuentes:** [documentación](https://docs.n8n.io/connect/connect-to-n8n-mcp-server), [precios](https://n8n.io/pricing/), [guía de n8n de LeverCrew](https://www.levercrew.com/es/herramientas-ia/n8n/)

## Peec AI

Muestra cómo mencionan los asistentes de IA a tu marca y a tus competidores, y edita los prompts que sigues.

- **Servidor MCP:** `https://api.peec.ai/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/peec-ai). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** visibilidad en IA, competidores, páginas que cita la IA, acciones recomendadas
- **Escribe:** prompts en seguimiento, temas y etiquetas, marcas
- **Plan necesario:** Todos los planes
- **Precio:** 95 $ al mes. Starter, con 50 prompts y 3 modelos de IA
- **Antes de conectar:** La mayoría de los cambios pide el rol de Editor en Peec AI.
- **Fuentes:** [documentación](https://docs.peec.ai/mcp/introduction), [precios](https://peec.ai/pricing)

```bash
claude mcp add --transport http peecai https://api.peec.ai/mcp
```

## Pipedrive

Busca oportunidades y contactos, actualiza registros, planifica seguimientos y redacta o envía emails.

- **Servidor MCP:** `https://mcp.pipedrive.ai/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/pipedrive-mcp). Inicio de sesión: con tu cuenta.
- **Lee:** oportunidades y clientes potenciales, contactos, actividades y notas, emails
- **Escribe:** oportunidades y clientes potenciales, actividades y notas, emails, productos, proyectos (extra de pago)
- **Plan necesario:** Los cuatro planes de pago
- **Precio:** 14 $ por usuario al mes, con pago anual. Lite, el primer plan
- **Antes de conectar:** Cada plan tiene un límite diario para herramientas conectadas. Al llegar a él, las consultas paran hasta el día siguiente.
- **Fuentes:** [documentación](https://support.pipedrive.com/en/article/mcp), [precios](https://www.pipedrive.com/en/pricing)

```bash
claude mcp add --transport http pipedrive https://mcp.pipedrive.ai/mcp
```

## PostNext

Escribe y programa publicaciones para Instagram, TikTok, LinkedIn, X y Threads, y lee los resultados de las publicaciones de Instagram y X.

- **Servidor MCP:** `https://mcp.postnext.io/api`
- **Conexión:** [Está en el directorio de Claude](https://claude.ai/directory/postnext). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** cuentas de redes sociales, borradores, publicaciones programadas, resultados de Instagram y X, perfil de marca
- **Escribe:** borradores, publicaciones programadas, subida de tus propias imágenes y vídeos
- **Plan necesario:** Todos los planes, incluido el gratuito. Las sugerencias sobre la mejor hora para publicar piden un plan de pago. Desde el 1 de enero de 2027, en la UE solo las empresas con un número de IVA válido (NIF-IVA) pueden contratar un plan de pago.
- **Gratis:** 1 cuenta de redes sociales y 10 publicaciones al mes. Los borradores no cuentan.
- **Precio:** 19 € al mes. Primer plan de pago, para una persona y 15 cuentas de redes sociales
- **Antes de conectar:** Las publicaciones de LinkedIn van a tu perfil personal, no a una página de empresa. Por defecto, las de TikTok llegan a tu bandeja de entrada de TikTok y las publicas tú allí.
- **Transparencia:** uno de los fundadores de LeverCrew dirige esta herramienta.
- **Fuentes:** [documentación](https://postnext.io/docs/mcp), [precios](https://postnext.io/es/pricing)

```bash
claude mcp add --transport http postnext https://mcp.postnext.io/api
```

## PrestaShop

Busca productos, pedidos y clientes, y actualiza productos, imágenes y el estado de los pedidos.

- **Servidor MCP:** Lo instalas tú
- **Conexión:** Lo instala una persona técnica con la guía del fabricante. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** productos y stock, pedidos y envíos, clientes, suscriptores de la newsletter
- **Escribe:** productos, imágenes de producto, pedidos, clientes
- **Plan necesario:** Una tienda con el módulo MCP de PrestaShop
- **Precio:** Descarga gratis. PrestaShop Classic. Pagas el alojamiento. No encontramos un precio público del módulo MCP.
- **Antes de conectar:** Instalas un módulo y recibes tu propia dirección. Un Viewer solo lee y un Editor puede cambiar datos.
- **Fuentes:** [documentación](https://prestashop.com/docs/mcp-server/), [precios](https://prestashop.com/prestashop-offers/classic/)

## Reply.io

Crea secuencias de prospección, gestiona contactos, contesta a quien responde y aprueba borradores de IA.

- **Servidor MCP:** `https://mcp.reply.io/`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/reply-io-mcp-for-claude). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** secuencias y resultados, contactos, bandeja de entrada, borradores de IA
- **Escribe:** secuencias, contactos, respuestas, tareas
- **Plan necesario:** Todos los planes y la prueba gratuita
- **Precio:** 59 $ por usuario al mes. Email Volume, con 1.000 contactos activos
- **Antes de conectar:** Si entras con tu cuenta, la IA recibe todas las herramientas. Una clave API puede tener menos permisos.
- **Fuentes:** [documentación](https://docs.reply.io/mcp/overview), [precios](https://reply.io/pricing/)

```bash
claude mcp add --transport http replyio https://mcp.reply.io/
```

## Salesforce

Responde preguntas sobre oportunidades y cuentas, resume casos de soporte y crea, actualiza o borra registros.

- **Servidor MCP:** `https://api.salesforce.com/platform/mcp/v1/platform/headless`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/salesforce-connector). Inicio de sesión: con tu cuenta.
- **Lee:** cuentas, oportunidades, casos de soporte
- **Escribe:** cuentas y oportunidades, campañas
- **Plan necesario:** Enterprise Edition o superior, con Flex Credits. Core ha sustituido a Enterprise. En Claude: Team o Enterprise.
- **Precio:** 195 € por usuario al mes, con pago anual. Core, el plan que sustituye a Enterprise
- **Antes de conectar:** La dirección solo funciona con una clave y un secreto de tu administrador de Salesforce. Un propietario de tu organización en Claude añade el conector.
- **Fuentes:** [documentación](https://support.claude.com/en/articles/16952184-set-up-salesforce-in-claude-for-your-organization), [precios](https://www.salesforce.com/eu/sales/pricing/), [guía de Salesforce de LeverCrew](https://www.levercrew.com/es/herramientas-ia/salesforce/)

## SE Ranking

Consulta palabras clave, enlaces, posiciones y menciones en IA, y crea proyectos, seguimientos y auditorías.

- **Servidor MCP:** `https://api.seranking.com/mcp`
- **Conexión:** Está en el directorio de Claude. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** palabras clave, enlaces, posiciones y auditorías, menciones en IA
- **Escribe:** proyectos, palabras clave en seguimiento, auditorías web, subcuentas
- **Plan necesario:** Todas las suscripciones y todos los planes de API
- **Precio:** 45 € en un pago. Pago por uso, con 250.000 créditos de API. El plan Core cuesta 109 € al mes.
- **Antes de conectar:** La IA puede borrar proyectos, y eso no se puede deshacer desde Claude.
- **Fuentes:** [documentación](https://seranking.com/api/integrations/mcp/), [precios](https://seranking.com/api-pricing.html)

```bash
claude mcp add --transport http seranking https://api.seranking.com/mcp
```

## Semrush

Consulta palabras clave, competidores, enlaces, tráfico web, posiciones y auditorías.

- **Servidor MCP:** `https://mcp.semrush.com/v2/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/semrush). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** palabras clave, enlaces, estimaciones de tráfico, posiciones y auditorías
- **Escribe:** Nada: solo consulta
- **Plan necesario:** Starter o Pro+. Advanced necesita unidades de API extra.
- **Precio:** 190 € al mes. Starter, con 50.000 unidades de API
- **Antes de conectar:** La mayoría de los informes gasta unidades de API. El plan gratuito no incluye el conector.
- **Fuentes:** [documentación](https://developer.semrush.com/api/v4/semrush-mcp/overview/), [precios](https://www.semrush.com/pricing/), [guía de Semrush de LeverCrew](https://www.levercrew.com/es/herramientas-ia/semrush/)

```bash
claude mcp add --transport http semrush https://mcp.semrush.com/v2/mcp
```

## Shopify

Lee productos, pedidos, clientes y ventas, y crea productos, cambia el stock y prepara códigos de descuento.

- **Servidor MCP:** `https://mcp.shopify.com`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/shopify). Inicio de sesión: con tu cuenta.
- **Lee:** productos, pedidos y clientes, stock, informes de la tienda
- **Escribe:** productos, stock, códigos de descuento, imágenes de producto
- **Plan necesario:** Las páginas de Shopify que leímos no ponen límite por plan
- **Precio:** 32 € al mes. Basic, para una tienda online
- **Antes de conectar:** Para una tienda que ya tienes, usa el conector del directorio de Claude. La dirección pública solo crea tiendas nuevas.
- **Fuentes:** [documentación](https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools), [precios](https://www.shopify.com/pricing), [guía de Shopify de LeverCrew](https://www.levercrew.com/es/herramientas-ia/shopify/)

## Similarweb

Consulta tráfico, fuentes de tráfico, audiencia y sitios parecidos de cualquier web o app.

- **Servidor MCP:** `https://mcp.similarweb.com`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/similarweb). Inicio de sesión: con tu cuenta.
- **Lee:** tráfico web, fuentes de tráfico, audiencias, datos de apps
- **Escribe:** Nada: solo consulta
- **Plan necesario:** API-only, Business o Enterprise
- **Precio:** Precio a consultar. Solo el equipo de ventas da el precio
- **Antes de conectar:** Los planes con precio público empiezan en 129 $ al mes. La guía de MCP no dice si incluyen el conector.
- **Fuentes:** [documentación](https://docs.similarweb.com/api-v5/mcp/getting-started-2/overview), [precios](https://www.similarweb.com/packages/sales/)

```bash
claude mcp add --transport http similarweb https://mcp.similarweb.com
```

## Smartlead

Crea campañas de email, añade clientes potenciales, revisa la salud de los buzones y contesta a quien responde.

- **Servidor MCP:** `https://mcp.smartlead.ai/mcp`
- **Conexión:** Se añade con su dirección. Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** campañas y resultados, respuestas, clientes potenciales, salud de los buzones
- **Escribe:** campañas, clientes potenciales, respuestas, pruebas de entrega
- **Plan necesario:** Cualquier plan de pago, según la guía de MCP
- **Precio:** 39 $ al mes. Base, con 6.000 emails al mes
- **Antes de conectar:** El archivo de precios de Smartlead dice que Base no tiene API, y Pro empieza en 94 $ al mes. Pregunta antes de pagar.
- **Fuentes:** [documentación](https://api.smartlead.ai/mcp/overview), [precios](https://www.smartlead.ai/pricing)

```bash
claude mcp add --transport http smartlead https://mcp.smartlead.ai/mcp
```

## Stripe

Lee clientes, pagos y datos de suscripciones, y crea enlaces de pago, cupones y facturas.

- **Servidor MCP:** `https://mcp.stripe.com`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/stripe-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** clientes, facturas y pagos, saldos, informes de ventas
- **Escribe:** enlaces de pago, cupones, facturas, reembolsos
- **Plan necesario:** Cualquier cuenta de Stripe. La documentación no nombra ningún plan.
- **Precio:** 1,5 % + 0,25 € por pago con una tarjeta europea estándar. Sin cuota mensual.
- **Antes de conectar:** Puede cambiar datos reales de pago, también reembolsos. Mantén tu aprobación activada para cada cambio.
- **Fuentes:** [documentación](https://docs.stripe.com/mcp), [precios](https://stripe.com/en-es/pricing)

```bash
claude mcp add --transport http stripe https://mcp.stripe.com
```

## Supermetrics

Junta en un chat los datos de anuncios, analítica, CRM y tienda, y puede editar campañas de anuncios.

- **Servidor MCP:** `https://mcp.supermetrics.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/supermetrics-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** anuncios de Google, Meta y TikTok, Google Analytics, datos de CRM y tienda, resultados en redes
- **Escribe:** campañas de anuncios, publicaciones en redes, paneles, audiencias
- **Plan necesario:** Cualquier suscripción
- **Precio:** 52 € al mes. Starter, con 2 fuentes de datos y 1 destino (adonde van los datos)
- **Antes de conectar:** En Starter, Claude ocupa el único destino. Google Sheets se paga aparte. Los cambios en campañas están desactivados hasta que los activas.
- **Fuentes:** [documentación](https://docs.supermetrics.com/docs/supermetrics-mcp-server), [precios](https://supermetrics.com/pricing)

```bash
claude mcp add --transport http supermetrics https://mcp.supermetrics.com/mcp
```

## Tavily

Busca en la web, lee páginas o sitios completos y devuelve respuestas investigadas con fuentes.

- **Servidor MCP:** `https://mcp.tavily.com/mcp/`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/tavily-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** resultados de búsqueda, páginas web, sitios completos, respuestas con fuentes
- **Escribe:** Nada: solo consulta
- **Plan necesario:** Cualquier plan. Las consultas gastan los créditos del plan.
- **Gratis:** 1.000 créditos al mes, sin tarjeta.
- **Precio:** 30 $ al mes. Project, con 4.000 créditos
- **Antes de conectar:** Una investigación larga puede gastar hasta 250 créditos. Una búsqueda básica gasta 1.
- **Fuentes:** [documentación](https://docs.tavily.com/documentation/mcp), [precios](https://www.tavily.com/pricing)

```bash
claude mcp add --transport http tavily https://mcp.tavily.com/mcp/
```

## TikTok Ads

Muestra resultados de anuncios de TikTok y crea o edita campañas, presupuestos, audiencias y catálogos de productos.

- **Servidor MCP:** `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/tiktok-for-business). Inicio de sesión: con tu cuenta.
- **Lee:** informes de campañas, audiencias, catálogos, conversiones
- **Escribe:** campañas y anuncios, presupuestos, audiencias, catálogos
- **Plan necesario:** Cualquier cuenta de TikTok for Business
- **Precio:** Solo pagas los anuncios. Sin suscripción. TikTok no publica ninguna tarifa por el servidor.
- **Antes de conectar:** La conexión dura 30 días. Después la apruebas otra vez con la misma cuenta.
- **Fuentes:** [documentación](https://business-api.tiktok.com/portal/docs/how-to-connect-to-tiktok-for-business-mcp-server/v1.3), [precios](https://ads.tiktok.com/help/article/budget)

```bash
claude mcp add --transport http tiktok-ads https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer
```

## Webflow

Edita páginas, actualiza contenido web en bloque, cambia títulos SEO y lee envíos de formularios.

- **Servidor MCP:** `https://mcp.webflow.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/webflow). Inicio de sesión: con tu cuenta.
- **Lee:** páginas, listas de contenido (CMS), envíos de formularios, comentarios
- **Escribe:** páginas, listas de contenido (CMS), títulos SEO, estilos de diseño
- **Plan necesario:** Todos los planes de sitio, incluido el Starter gratuito
- **Gratis:** Una dirección webflow.io, 2 páginas y 50 envíos de formularios.
- **Precio:** 25 $ al mes. Basic, para un sitio sin CMS
- **Antes de conectar:** No puede crear un sitio nuevo, así que créalo antes en Webflow. Los datos de tráfico son un extra de pago.
- **Fuentes:** [documentación](https://developers.webflow.com/mcp/reference/overview), [precios](https://webflow.com/pricing)

```bash
claude mcp add --transport http webflow https://mcp.webflow.com/mcp
```

## Windsor.ai

Junta en un chat los datos de anuncios, analítica, redes y tienda, y puede cambiar campañas y publicaciones.

- **Servidor MCP:** `https://mcp.windsor.ai/`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/windsor-ai-connector). Inicio de sesión: con tu cuenta o una clave API.
- **Lee:** anuncios de Google, Meta y TikTok, Search Console, resultados en redes, datos de CRM y tienda
- **Escribe:** campañas y presupuestos, publicaciones de Instagram y Facebook, Perfil de Empresa en Google, registros de Salesforce
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** 1 fuente de datos, 1 cuenta y los últimos 30 días.
- **Precio:** 23 $ al mes. Basic, con 3 fuentes de datos
- **Antes de conectar:** Los cambios están activados desde el principio, y algunos se hacen sin preguntar. En Claude, pon cada uno en Always ask.
- **Fuentes:** [documentación](https://windsor.ai/documentation/mcp/), [precios](https://windsor.ai/pricing/)

```bash
claude mcp add --transport http windsorai https://mcp.windsor.ai/
```

## WooCommerce

Busca productos, pedidos y clientes, crea productos y cupones y contesta reseñas.

- **Servidor MCP:** `https://public-api.wordpress.com/wpcom/v2/mcp/v1` (beta)
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/wordpress-com). Inicio de sesión: con tu cuenta.
- **Lee:** productos y reseñas, pedidos y reembolsos, clientes, cupones
- **Escribe:** productos, pedidos y reembolsos, cupones, respuestas a reseñas
- **Plan necesario:** Una tienda conectada a WordPress.com
- **Gratis:** El plugin de WooCommerce.
- **Precio:** Plugin gratis. Pagas el alojamiento, las comisiones de pago y las extensiones de pago.
- **Antes de conectar:** WooCommerce lo llama versión preliminar para desarrolladores. Una herramienta puede hacer reembolsos, así que mantén tu aprobación activada.
- **Fuentes:** [documentación](https://developer.woocommerce.com/docs/features/mcp/), [precios](https://woocommerce.com/pricing/)

```bash
claude mcp add --transport http woocommerce https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

## WordPress.com

Escribe y actualiza entradas y páginas, contesta comentarios y muestra qué páginas reciben tráfico.

- **Servidor MCP:** `https://public-api.wordpress.com/wpcom/v2/mcp/v1`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/wordpress-com). Inicio de sesión: con tu cuenta.
- **Lee:** entradas y páginas, tráfico, comentarios, ajustes del sitio
- **Escribe:** entradas y páginas, comentarios, categorías y etiquetas, textos de imágenes
- **Plan necesario:** Todos los sitios de WordPress.com, incluidos los gratuitos
- **Gratis:** Un sitio que muestra anuncios de WordPress.com.
- **Precio:** 9 $ al mes. Personal, sin impuestos
- **Antes de conectar:** Un sitio en tu propio alojamiento necesita el plugin gratuito Jetpack. Las imágenes y categorías borradas no se recuperan.
- **Fuentes:** [documentación](https://wordpress.com/support/mcp/mcp-server/), [precios](https://wordpress.com/pricing/), [guía de WordPress.com de LeverCrew](https://www.levercrew.com/es/herramientas-ia/wordpress/)

```bash
claude mcp add --transport http wordpress https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

## Zapier

Hace acciones en más de 10.000 apps conectadas, como cambios en el CRM y emails, y crea automatizaciones.

- **Servidor MCP:** `https://mcp.zapier.com/api/v1/connect`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/zapier-connector). Inicio de sesión: con tu cuenta.
- **Lee:** datos de apps conectadas, contactos del CRM, emails, historial
- **Escribe:** mensajes y emails, registros del CRM, filas de hojas de cálculo, automatizaciones
- **Plan necesario:** Todos los planes, incluido el gratuito
- **Gratis:** 100 tareas al mes y automatizaciones de dos pasos.
- **Precio:** 29,99 $ al mes. Professional, con 750 tareas
- **Antes de conectar:** Las peticiones desde asistentes de IA son gratis hasta el 5 de enero de 2027. Después, cada petición completada gasta 1 tarea de tu plan.
- **Fuentes:** [documentación](https://docs.zapier.com/mcp/home), [precios](https://zapier.com/pricing), [guía de Zapier de LeverCrew](https://www.levercrew.com/es/herramientas-ia/zapier/)

```bash
claude mcp add --transport http zapier https://mcp.zapier.com/api/v1/connect
```

## Zoho CRM

Busca clientes potenciales y oportunidades, añade notas y etiquetas y cambia campos del CRM. También puede borrar registros.

- **Servidor MCP:** `https://crm.zohomcp.com/mcp/message`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/zohocrm). Inicio de sesión: con tu cuenta.
- **Lee:** clientes potenciales y oportunidades, contactos, campos y diseños de página
- **Escribe:** clientes potenciales y oportunidades, notas y etiquetas, campos personalizados
- **Plan necesario:** Todos los planes, sin coste extra
- **Gratis:** Hasta 3 usuarios.
- **Precio:** 20 $ por usuario al mes. Standard, para un usuario
- **Antes de conectar:** Cada región de datos tiene su propia dirección, como .com o .eu. Usa la de tu cuenta de Zoho.
- **Fuentes:** [documentación](https://www.zoho.com/crm/developer/docs/mcp/overview.html), [precios](https://www.zoho.com/crm/zohocrm-pricing.html)

```bash
claude mcp add --transport http zohocrm https://crm.zohomcp.com/mcp/message
```

## ZoomInfo

Investiga empresas, encuentra y completa registros de contacto y crea listas de audiencia.

- **Servidor MCP:** `https://mcp.zoominfo.com/mcp`
- **Conexión:** [Está en el directorio de Claude](https://claude.com/marketplace/plugins/zoominfo-connector). Inicio de sesión: con tu cuenta.
- **Lee:** contactos, empresas, señales de compra, noticias de empresas
- **Escribe:** listas de audiencia, filas de las listas, tu contexto de ventas
- **Plan necesario:** Pago por uso (el acceso es gratis), Teams o Enterprise
- **Gratis:** Una cuenta nueva recibe 1.000 créditos de ZoomInfo una sola vez.
- **Precio:** 20 $ en un pago. La compra mínima de créditos, para hasta 10 usuarios
- **Antes de conectar:** El pago por uso no incluye móviles. El plan Teams empieza en 3.000 $ al año.
- **Fuentes:** [documentación](https://docs.zoominfo.com/docs/connect-to-zoominfo-mcp), [precios](https://www.zoominfo.com/pricing)

```bash
claude mcp add --transport http zoominfo https://mcp.zoominfo.com/mcp
```
