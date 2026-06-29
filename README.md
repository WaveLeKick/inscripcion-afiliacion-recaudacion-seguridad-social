[Inscripcion Afiliacion Recaudacion Seguridad Social](https://apify.com/legaltech/inscripcion-afiliacion-recaudacion-seguridad-social?fpr=data)

# 🧾 Búsqueda de anuncios de Inscripción, Afiliación y Recaudación en la Seguridad Social (BOE – TEU)

Este actor automatiza la búsqueda de notificaciones de la Seguridad Social relacionadas con inscripción, afiliación, altas, bajas, recaudación y reintegros, publicadas en el Tablón Edictal Único (TEU) del Boletín Oficial del Estado (BOE).

Está diseñado para detectar resoluciones administrativas y procedimientos de reintegro de prestaciones indebidas, cuando la notificación personal no ha sido posible.

## 🏛️ ¿Qué hace este actor?

El actor seguridad-social revisa diariamente los anuncios publicados en el TEU del BOE y localiza notificaciones relacionadas con:

Inscripción y afiliación a la Seguridad Social

Altas y bajas de trabajadores

Procedimientos de recaudación

Reintegro de prestaciones indebidas

Resoluciones del INSS y la Tesorería General

Permite comprobar automáticamente si existe alguna notificación publicada en el día actual para los términos indicados.

## 🔍 ¿Qué puedes buscar?

Puedes buscar por cualquier dato habitual en este tipo de anuncios, como:

🆔 DNI / NIE

📄 Número de expediente

🏛️ Órgano emisor (INSS, TGSS)

🧾 Tipo de procedimiento

🏙️ Provincia o Dirección Provincial

## 📌 Tipos de anuncios detectados

Este actor está optimizado para detectar anuncios como:

Resolución de reintegro de prestaciones indebidas

Procedimientos de recaudación

Notificaciones por falta de comparecencia

Comunicaciones de la Dirección Provincial del INSS

Actos administrativos con efectos por comparecencia o transcurso de plazo

Ejemplo de estructura de anuncio (ficticio)

Dirección Provincial

Tipo de resolución

Relación de personas interesadas

DNI / NIE

Número de expediente

## 💡 ¿Por qué usar este actor?

Las notificaciones de la Seguridad Social pueden suponer reclamaciones económicas importantes, pérdida de prestaciones o el inicio de procedimientos de recaudación.

Muchas de estas resoluciones se entienden notificadas por el mero transcurso del plazo, aunque el interesado no haya tenido conocimiento efectivo.

Este actor te permite detectarlas el mismo día de su publicación, ganando margen para actuar.

### Casos de uso habituales

👤 Personas físicas
Comprueba si tienes notificaciones relacionadas con prestaciones, afiliación o reintegros.

🧑‍⚖️ Abogados laboralistas y graduados sociales
Monitoriza expedientes del INSS y TGSS de clientes.

🏢 Asesorías laborales
Control automatizado de notificaciones de trabajadores y empresas.

🤖 Automatización de alertas
Integración con Zapier, Make o n8n para:

Avisos urgentes

Gestión de expedientes

Alertas por email o CRM

## 🚀 ¿Cómo se utiliza?

Buscar anuncios de la Seguridad Social en el BOE es muy sencillo:

Haz clic en Try for free

Introduce los términos de búsqueda en el campo searchTerms

(Opcional) Ajusta la timezone

Haz clic en Run

Consulta los resultados en la pestaña Dataset

## 📝 Parámetros de Entrada

Parámetro	Tipo / Ejemplo	Descripción
searchTerms (Requerido)	["X0000000A", "EXP-2025-001", "reintegro prestaciones", "INSS"]	DNI/NIE ficticio, nº de expediente o texto relevante
timezone (Opcional)	"Europe/Madrid"	Zona horaria usada para filtrar anuncios del día correcto. Por defecto: Europe/Madrid

### 📥 Ejemplo de entrada

{
"searchTerms": [
"X0000000A",
"EXP-2025-001",
"reintegro prestaciones",
"INSS"
],
"timezone": "Europe/Madrid"
}

## 📊 Resultados

El actor devuelve un resultado por cada coincidencia encontrada.

Si un término no aparece en ningún anuncio, no se devuelve ningún objeto.

Los resultados incluyen la información clave de la resolución o procedimiento.

Los datos se entregan en un Dataset, listo para:

Descarga en JSON / CSV

Integración con otros actores

Automatización de procesos laborales y de Seguridad Social

## 💳 Coste y uso gratuito

Apify ofrece créditos gratuitos mensuales en el plan Free.

Puedes probar este actor sin coste y utilizarlo dentro de los límites del plan gratuito.