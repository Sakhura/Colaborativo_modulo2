# Análisis de negocio: "Uber de los servicios del hogar" (Chile)

> Plataforma que conecta a clientes con gasfíteres, cerrajeros, electricistas, pintores, etc., y cobra por intermediar.
> Fecha: diciembre 2026. Mercado asumido: **Chile** (no se confirmó; ajustar si es otro país).

**Cómo leer este documento:**
- ✅ **DATO**: viene de una fuente (los links están al final).
- ⚠️ **SUPUESTO**: un número que puse yo para hacer cálculos. Hay que reemplazarlo con datos reales.

---

## 0. MODELO DEFINIDO (reemplaza las secciones 4 y 5 donde no coincidan)

**El negocio NO es hacer el servicio. El negocio es el MATCH**, como Uber o LinkedIn:

1. El maestro arma su perfil en la app: oficio, fotos de trabajos, zona y calificación.
2. La clienta pide un servicio. La app manda la solicitud a los maestros cercanos (como Uber) y el que acepta tiene que ir.
3. **La clienta paga la visita (el "llamado") en la app.** Ejemplo: $15.000.
4. La plataforma le paga al maestro su fijo (ejemplo: $10.000) y se queda con su comisión (ejemplo: $5.000).
5. El trabajo en sí lo acuerdan la clienta y el maestro directamente. La plataforma no responde por él.
6. Después de la visita, la clienta califica al maestro. **Las calificaciones son el producto:** con el tiempo, la gente elige maestro según la experiencia de otros usuarios.

**Ventajas reales de este modelo:**
- Cobras **antes** de que exista la fuga: la comisión va en la visita, que se paga sí o sí por la app.
- No cargas con cotizar, supervisar ni responder por el trabajo.
- Te diferencia de la competencia que funciona por cotización (Cronoshare y otras): **llamado inmediato con precio fijo de visita**, igual que pedir un Uber.

### Números del modelo (⚠️ supuestos)

| Concepto | Valor |
|---|---|
| Precio de la visita que paga la clienta | ⚠️ $15.000 |
| Pago fijo al maestro | ⚠️ $10.000 |
| Comisión de la plataforma | ⚠️ $5.000 |
| Costo de cobro con tarjeta (~3% de $15.000) | ⚠️ −$450 |
| **Te queda por cada visita** | **≈ $4.550** |

Con los mismos costos fijos de la sección 5 (≈ $1.500.000 al mes):

| Escenario | Visitas al mes | Resultado mensual (⚠️) |
|---|---|---|
| Inicio | 100 | −$1.045.000 |
| **Equilibrio** | **≈ 330 (≈ 11 al día)** | **≈ $0** |
| Bueno | 600 | +$1.230.000 |
| Muy bueno | 1.000 | +$3.050.000 |

### Lo que hay que resolver en este modelo (sin endulzar)

1. **La segunda vez.** Después de la primera visita, la clienta tiene el número de ese gasfíter. La próxima vez que necesite un gasfíter, probablemente lo llamará directo. **Tú cobras por cada cliente nueva y por cada oficio nuevo que pida** (hoy gasfíter, mañana cerrajero, después pintor). Por eso conviene tener muchos oficios: cada oficio distinto es otra visita cobrada.
   - Que la clienta tenga motivos para volver a la app: maestro disponible YA, calificaciones, pago seguro, historial.
2. **Costo de conseguir clientas.** Si conseguir una clienta cuesta más de $4.550 en publicidad, pierdes con la primera visita. Se gana cuando esa clienta vuelve a pedir otro oficio. Por eso sirven los canales baratos: grupos de vecinos, administradores de edificios y boca a boca.
3. **Que el maestro acepte.** El maestro deja $5.000 de su visita. Lo acepta si le llegan clientes que no tendría de otra forma. Al comienzo necesitas suficientes pedidos para que no se aburra.
4. **Las calificaciones al inicio.** Al principio nadie tiene calificaciones, así que la app no muestra nada útil. Hay que partir con maestros verificados (carnet, antecedentes y SEC si trabajan con gas o electricidad).
5. **Aunque no hagas el servicio, la marca es tuya.** Si un maestro que mandaste roba o hace un desastre, la clienta culpa a la app. La verificación y la opción de bloquear maestros mal calificados son obligatorias.
6. **Ley 21.431:** este modelo (la plataforma coordina el contacto entre clienta y trabajador independiente y cobra) es justamente lo que regula esa ley. Hay que hacer un contrato con cada maestro que fije condiciones y tarifas. Revísalo con un abogado.

### Ingresos extra posibles (opcionales, más adelante)
- El maestro paga por aparecer destacado o primero en la lista.
- Suscripción mensual del maestro para recibir más solicitudes.
- Comisión pequeña si el trabajo completo también se paga por la app (opcional, con garantía como incentivo).

### 0.1 Por qué la clienta vuelve: COMODIDAD (definido por Julio)

**"Nosotros buscamos al gasfíter por usted."** Igual que Uber: no buscas el auto, el auto te busca a ti.

**Flujo:**
1. La señora publica en la app: "tengo una fuga en el baño" (con foto opcional).
2. A los gasfíteres del sector les llega una notificación, como una carrera de Uber.
3. El primero que acepta queda asignado, y a la señora le llega un aviso con su perfil, calificación y hora de llegada.
4. La señora paga la visita en la app. La plataforma se queda con su parte (el "delta").
5. Después de la visita, la señora lo califica.

**Por qué el argumento de la comodidad es sólido:** mucha gente tiene el número de un taxista y aun así pide Uber. La comodidad de no buscar, no llamar a tres maestros y no negociar se paga. Que la señora tenga el teléfono del gasfíter no significa que lo vaya a usar: la app es más fácil.

**Requisitos para el perfil del maestro:**
- Certificado de antecedentes.
- Cursos o títulos (y credencial SEC si trabaja con gas o electricidad).
- Fotos de trabajos, zona de cobertura y calificaciones.

### 0.2 Cómo conseguir clientas: carteles en condominios

- Un cartel en cada condominio que diga: "¿Problema en la casa? Descarga la app, nosotros buscamos al maestro por ti", con un código QR.
- Costo casi cero: solo la impresión. Hay que pedir permiso a la administración de cada condominio.
- **Un plus:** los administradores también necesitan maestros para las áreas comunes. Si la app les sirve a ellos, el administrador se vuelve tu aliado y te deja poner el cartel.

### 0.3 Lo que decide si esto funciona (sin endulzar)

1. **Que alguien acepte rápido.** Es la regla número uno. Si la señora publica su pana y en 15 minutos nadie acepta, no vuelve más. Por eso, **antes de poner carteles en un sector hay que tener maestros inscritos en ese sector**: primero la oferta, después la demanda. Uber hizo lo mismo, ciudad por ciudad.
2. **El maestro tiene incentivo para saltarse la app.** Puede decirle a la señora: "la próxima vez llámeme directo y le cobro $5.000 menos". Algunas lo harán. Otras no, por comodidad (tu argumento). Hay que medir qué porcentaje vuelve a pedir por la app.
3. **"Cero barreras" corre para los dos lados.** Para ti es barato partir, pero también es barato copiarte. La protección es llegar primero a cada condominio y acumular calificaciones y maestros. Eso no se copia de un día para otro.
4. **Partir chico:** un grupo de condominios en una o dos comunas, con 2 o 3 oficios, y crecer cuando el tiempo de respuesta sea bueno.

### 0.4 Métricas clave de este modelo

| Métrica | Meta sugerida (⚠️) |
|---|---|
| Tiempo hasta que un maestro acepta | < 10 minutos |
| Solicitudes que quedan sin maestro | < 10% |
| Clientas que piden una segunda vez por la app (en 90 días) | ≥ 30% |
| Calificación promedio de los maestros | ≥ 4,5 / 5 |
| Descargas por cartel o condominio | Medir con un QR distinto por condominio |

---

## 1. Veredicto directo (escrito antes de definir el modelo de la sección 0)

1. **La idea no es nueva.** En Chile ya hay varias plataformas haciendo esto (ver sección 3). Afuera, Urban Company (India) cotiza en bolsa y Homejoy (EE.UU.) quebró. Que 10 personas digan que es buen negocio es lógico: el problema es real y todos han sufrido buscando un gasfíter. Pero eso valida el **problema**, no **tu empresa**.
2. **El negocio puede funcionar, pero no por la idea, sino por la ejecución.** Para ganar no basta con "una app que conecte". Tienes que resolver tres cosas que matan a este modelo:
   - **Fuga (leakage):** el cliente y el maestro se pasan el WhatsApp y la segunda vez no te pagan comisión.
   - **Confianza:** meter a un desconocido en tu casa. Si un maestro roba o hace mal el trabajo, se cae la marca.
   - **Oferta:** conseguir maestros buenos, disponibles y que respondan rápido. Los buenos ya tienen trabajo de sobra.
3. **La comparación con Uber es engañosa.** Uber funciona porque el viaje es igual siempre, el precio se calcula solo, se repite muchas veces al mes y el chofer no te vuelve a ver. En servicios del hogar el trabajo varía (no sabes el precio hasta que el maestro lo ve), la compra es poco frecuente y la relación con el maestro es personal. Por eso hay fuga.
4. **Recomendación:** **no construyas la app primero.** Valida con WhatsApp + un formulario en **una comuna y 2 o 3 oficios urgentes** (cerrajería, gasfitería de emergencia, electricidad). Si en 60 días logras pedidos pagados que se repiten, recién ahí inviertes en la app (plan en la sección 8).

---

## 2. El problema y el cliente

| | Cliente (hogar) | Maestro (proveedor) |
|---|---|---|
| Dolor | No sabe a quién llamar, miedo a que lo estafen, no llega, cobra lo que quiere | Trabajo irregular, pierde tiempo en visitas que no se concretan, clientes que no pagan |
| Qué valora | Rapidez, precio claro antes, garantía, seguridad | Pedidos constantes, pago asegurado, cero papeleo |

**Dos tipos de trabajo, dos negocios distintos:**

| Tipo | Ejemplos | Se parece a Uber | Riesgo de fuga |
|---|---|---|---|
| **Urgencia** | Cerrajero (quedé afuera), fuga de agua, corte de luz | **Sí**: el cliente quiere a alguien YA y no compara mucho | Medio |
| **Proyecto** | Pintar la casa, remodelar baño, instalar piso | **No**: el cliente cotiza, compara y demora semanas | **Alto** |

👉 **La parte "tipo Uber" de tu idea es la urgencia.** Recomiendo partir por ahí: el diferencial es "llega en menos de X minutos, con precio de visita fijo y garantía".

---

## 3. Competencia en Chile (✅ encontrada en la web; no verifiqué cuánto vende cada una)

| Plataforma | Qué hace |
|---|---|
| **Cronoshare** | Pides cotizaciones y los profesionales te contactan. Publica precios de referencia por comuna. |
| **2x3.cl** | Directorio y servicios de profesionales con precios publicados. |
| **Easy (Cencosud)** | Vende "visita presupuesto gasfitería" en su tienda online. **Competidor grande con marca y confianza.** |
| **Ayudita.cl** | Marketplace en todo Chile: cotizar, agendar y pagar en la app. |
| **LiLi** | Gasfitería, electricidad, cerrajería y limpieza, con pago en la plataforma y reclamos hasta 14 días después. |
| **Listopapi** | Más de 250 servicios, con cotización gratis y pago protegido. |
| **Expertask** | Marketplace en el Gran Concepción, verifica identidad y certificaciones. |
| **ServiHogar** | Hasta 4 propuestas por solicitud, **sin comisión**. |
| **InstAid** | Entrando a Santiago (gasfíteres y electricistas). |
| **Handify** | Startup chilena de reparaciones del hogar (noticia de febrero 2025). |
| **Yapo / Facebook / WhatsApp / boca a boca** | **El competidor real.** Gratis y es lo que la gente usa hoy. |

**Conclusión:** el mercado está **lleno pero fragmentado**: nadie lo domina. Eso es bueno (hay espacio) y malo (si nadie ganó, es porque es difícil). Que existan tesis de la Universidad de Chile sobre esta misma idea (TUYU 2020, factibilidad 2023) confirma que es una idea muy repetida.

**Lección internacional (✅):**
- **Homejoy (EE.UU.) quebró en 2015.** Causas reportadas: demandas por clasificar a los trabajadores como independientes, cada servicio perdía plata, fuga de los mejores trabajadores a acuerdos directos con clientes, crecimiento y expansión internacional demasiado rápidos, y mal control de calidad.
- **Urban Company (India) sí funciona.** Su comisión estándar a los profesionales es cercana al **28%**, y tuvo su primer año completo con utilidades en FY25. **No es un simple conector:** capacita a los profesionales, estandariza los servicios y precios, controla la calidad y vende sus propios productos. Ese es el modelo que gana.

---

## 4. Modelo de ingresos (opciones)

| Modelo | Cómo cobras | Pro | Contra |
|---|---|---|---|
| A. Comisión por trabajo | 10–25% de cada servicio | Fácil de entender | Fuga: el maestro evita pagarla |
| B. Precio fijo publicado (tipo Uber) | Tú pones el precio ("apertura de puerta $X") y le pagas al maestro | Cliente feliz, controlas el margen | Solo funciona en trabajos estandarizables |
| C. Suscripción del maestro | El maestro paga una mensualidad por recibir pedidos | Ingreso fijo, sin incentivo a fugarse | Difícil vender al comienzo, cuando todavía hay pocos pedidos |
| D. Pago por contacto o lead | El maestro paga por cada solicitud que ve | Simple | El maestro se frustra si no cierra |
| E. Membresía del hogar | El cliente paga mensual por visitas con prioridad y descuento | Recurrencia, combate la fuga | Hay que tener mucha confianza ganada |

**Recomendación:** **B (precio fijo) para urgencias** + **A (comisión) para proyectos**, con pago **obligatorio dentro de la plataforma** y una **garantía que solo vale si pagas por ahí**. La garantía es la razón para no fugarse.

---

## 5. Números (unit economics)

### Precios de mercado (✅)
- Visita técnica de gasfíter en Santiago: entre **$15.000 y $25.000** según perfiles publicados; un maestro cobra $20.000 fijos.
- Cronoshare: precio medio de gasfíter en Santiago de **$28.000 por hora** (rango $16.000–$45.000).
- Las emergencias y los fines de semana pueden subir hasta **$60.000 por hora** (texto genérico, tomar con cautela).
- **Cerrajería: no encontré precios verificados.** Hay que averiguarlos llamando a cerrajeros.

### Cálculo por trabajo (⚠️ supuestos)

| Concepto | Valor |
|---|---|
| Ticket promedio por trabajo | ⚠️ $45.000 |
| Comisión de la plataforma | ⚠️ 15% → **$6.750** |
| Costo de cobro con tarjeta | ⚠️ ~3% del ticket → −$1.350 |
| **Margen bruto por trabajo** | **≈ $5.400** |
| Costo de conseguir un cliente nuevo (publicidad) | ⚠️ $8.000–$20.000 |

👉 **Con un solo trabajo por cliente, pierdes plata.** Para recuperar el costo de captarlo, cada cliente tiene que volver a pedir **entre 2 y 4 veces** y pagarte cada vez (no fugarse). **Esta es la variable que decide si el negocio funciona.**

### Punto de equilibrio (⚠️ supuestos)

| Costo fijo mensual | Valor |
|---|---|
| Tu sueldo mínimo o una persona operando | ⚠️ $900.000 |
| Publicidad | ⚠️ $400.000 |
| Herramientas (web, WhatsApp Business, dominio, software) | ⚠️ $100.000 |
| Contador, seguro y otros | ⚠️ $100.000 |
| **Total** | **≈ $1.500.000/mes** |

**Trabajos necesarios para no perder:** $1.500.000 / $5.400 ≈ **280 trabajos al mes** (≈ 9 al día).

| Escenario | Trabajos al mes | Resultado mensual (⚠️) |
|---|---|---|
| Pesimista | 60 | −$1.176.000 |
| Medio | 180 | −$528.000 |
| Equilibrio | 280 | ≈ $0 |
| Optimista | 500 | +$1.200.000 |

**Para mejorar los números:**
- **Subir el ticket:** proyectos como pintura o remodelación (tickets de $200.000 o más).
- **Subir la comisión** en urgencias con precio fijo (20–30% es lo que cobra Urban Company).
- **Bajar el costo de captar clientes:** alianzas con administradores de edificios, inmobiliarias, corredoras de propiedades y aseguradoras de hogar. **Ese es el canal B2B que recomiendo atacar:** un administrador de edificios trae cientos de departamentos.

---

## 6. Riesgos principales

| Riesgo | Gravedad | Cómo mitigarlo |
|---|---|---|
| Fuga (el cliente le paga directo al maestro) | 🔴 Alta | Garantía y seguro solo pagando en la plataforma, no mostrar el teléfono antes del pago, beneficios al maestro (pago rápido, más pedidos), membresía |
| Mala experiencia, robo o daño | 🔴 Alta | Verificar carnet, certificado de antecedentes y certificación SEC (gas y electricidad); seguro; reseñas; empezar con pocos maestros conocidos |
| Legal y laboral | 🟠 Media | La **Ley 21.431** (vigente desde 2022) regula a las empresas de plataformas digitales de servicios: contrato con condiciones y tarifas, y obligaciones de seguridad. La Dirección del Trabajo empezó a fiscalizar en 2025. **Homejoy quebró justamente por la clasificación de sus trabajadores.** Asesórate con un abogado laboral antes de escalar. |
| Gas y electricidad | 🟠 Media | Los trabajos de gas los debe hacer un instalador autorizado por la SEC. Si un maestro no autorizado causa un accidente, el problema es tuyo. |
| Competidores grandes (Easy, Sodimac) | 🟠 Media | No competir de frente: nicho de urgencia, rapidez o B2B con edificios |
| Faltan maestros en horas punta | 🟠 Media | Partir en una sola comuna, pocos oficios y horario acotado |
| Gastar en la app antes de validar | 🔴 Alta | Ver el plan de la sección 8 |

---

## 7. Cómo diferenciarte (el "por qué tú")

Sin diferencial, eres el décimo directorio. Opciones concretas:
1. **Velocidad garantizada en urgencias:** "Cerrajero en menos de 45 minutos en Ñuñoa o no pagas la visita."
2. **Precio cerrado antes de que llegue el maestro** (catálogo de trabajos comunes con precio fijo).
3. **Garantía de 30 a 90 días** sobre el trabajo, respaldada por la plataforma.
4. **B2B:** ser el proveedor de mantención de edificios y condominios (un solo contrato trae muchos trabajos recurrentes).
5. **Maestros propios y certificados por ti** (estilo Urban Company): menos cantidad, más calidad.

---

## 8. Plan de validación real (antes de invertir en la app)

**Objetivo:** demostrar con **plata real**, no con opiniones.

**Semanas 1–2: preparar (costo cercano a $0)**
- Elegir **1 comuna** y **2 o 3 oficios** (sugerencia: cerrajería, gasfitería y electricidad).
- Reclutar **5 a 10 maestros** (verificados en persona). Acordar la comisión por escrito.
- Crear un WhatsApp Business, una landing simple y un link de pago (Mercado Pago, Flow o similar).
- Definir un precio fijo de visita y de 5 trabajos típicos.

**Semanas 3–8: operar a mano ("concierge")**
- Conseguir pedidos: grupos de vecinos, administradores de edificios, publicidad local de $100.000 a $200.000.
- Tú coordinas todo por WhatsApp (tú eres la "app").
- Medir todo en una planilla.

**Métricas para decidir (⚠️ metas sugeridas):**

| Métrica | Meta para seguir |
|---|---|
| Pedidos pagados en 60 días | ≥ 50 |
| % de clientes que repiten por la plataforma | ≥ 25% |
| Tiempo de llegada en urgencias | < 60 min |
| Nota promedio del servicio | ≥ 4,5 / 5 |
| Costo de conseguir un cliente | < margen de 2 trabajos |
| Edificios o administradores interesados con carta de intención | ≥ 2 |

- **Si se cumplen:** construir una app mínima (o usar una plataforma de marketplace ya hecha) y abrir otra comuna.
- **Si no se cumplen:** cambiar el nicho (por ejemplo, solo B2B de edificios) o descartar, habiendo perdido poco.

**Sobre las 10 personas:** vuelve a hablar con ellas, pero no les preguntes "¿es buen negocio?". Pregunta:
- "¿Cuándo fue la última vez que necesitaste un gasfíter o cerrajero? ¿Cómo lo encontraste? ¿Cuánto pagaste?"
- "Si mañana te pasa, ¿me escribes a mí? Guarda este número." → Mide **cuántos te escriben de verdad.**

---

## 9. Inversión estimada (⚠️)

| Etapa | Monto aproximado |
|---|---|
| Validación manual (2 meses) | $300.000 – $800.000 (publicidad, landing, trámites) |
| App mínima con freelancer o no-code | $3.000.000 – $10.000.000 |
| App propia profesional (cliente + maestro + panel) | $15.000.000 – $40.000.000 o más |
| Capital para operar sin ganar (6–12 meses) | Según los costos fijos: ≈ $1.500.000/mes en el escenario base |

---

## 10. Datos que me faltan de ti (para afinar los números)

1. ¿Ciudad y comuna donde partirías?
2. ¿Cuánta plata tienes para invertir y cuánto tiempo puedes dedicarle?
3. ¿Conoces maestros que se sumarían desde el día 1?
4. ¿Tienes contactos con administradores de edificios o inmobiliarias?
5. ¿Qué tenían en común las 10 personas (amigos, familia, posibles clientes)? ¿Alguna ofreció pagar?

---

## Fuentes

- Plataformas en Chile: [Expertask](https://www.expertask.cl/), [LiLi](https://liliapp.cl/), [Ayudita.cl](https://ayudita.cl/), [Listopapi](https://listopapi.com/), [InstAid](https://instaid.co/es-cl/), [ServiHogar](https://servihogarapp.cl/), [Aloservicios](https://www.aloservicios.cl/), [Handify (Descubre.vc)](https://www.descubre.vc/noticia/nueva-startup-chilena-handify-revoluciona-reparaciones-del-hogar-2025-02-24), [Easy, visita presupuesto gasfitería](https://www.easy.cl/visita-presupuesto-gasfiteria-7019/p)
- Precios: [Cronoshare, gasfíter en Santiago](https://www.cronoshare.cl/servicios/gasfiter/region-metropolitana/santiago), [Cronoshare, cuánto cuesta](https://www.cronoshare.cl/cuanto-cuesta/servicio-gasfiteria), [2x3, visita técnica de gasfitería](https://www.2x3.cl/servicios/articulo/ST5YyXM-visita-tecnica-gasfiteria-emergencias), [2x3, perfil profesional](https://www.2x3.cl/profesional/serviciosdjpacl)
- Homejoy: [TechCrunch](https://techcrunch.com/2015/07/31/why-homejoy-failed-and-the-future-of-the-on-demand-economy), [Fortune](https://fortune.com/2015/07/17/homejoy-closing-cleaning-google/), [Time](https://time.com/3963565/homejoy-cleaning-shuts-down/), [Wikipedia](https://en.wikipedia.org/wiki/Homejoy)
- Urban Company: [Inc42](https://inc42.com/features/inside-urban-companys-marketplace-model-what-it-keeps-from-every-booking/), [YourStory](https://yourstory.com/2025/06/urban-company-first-full-year-profit-revenue-jumps-38-ipo), [S&P Global](https://www.spglobal.com/market-intelligence/en/news-insights/research/2026/04/urban-company-revenue-to-triple-by-2030-as-take-rates-and-platform-monetization-rise)
- Ley 21.431: [BCN](https://www.bcn.cl/leychile/navegar?idLey=21431), [Dirección del Trabajo](https://dt.gob.cl/portal/1627/w3-article-122872.html), [BID](https://blogs.iadb.org/trabajo/es/la-regulacion-del-trabajo-en-plataformas-en-chile-nuevo-paradigma-para-la-region)
- Tesis U. de Chile: [TUYU](https://repositorio.uchile.cl/handle/2250/184487), [Factibilidad de una plataforma de servicios para el hogar](https://repositorio.uchile.cl/handle/2250/199885)
