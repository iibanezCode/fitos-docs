# FitOS --- Dossier de descubrimiento y definición del producto

**Proyecto:** Dev AI Expert\
**Nombre de trabajo:** FitOS\
**Versión del documento:** 1.0\
**Fecha de consolidación:** 3 de noviembre de 2026\
**Estado:** Descubrimiento consolidado; definición inicial del MVP\
**Naturaleza:** Documento de trabajo. No es todavía una especificación
contractual ni una validación de mercado.

------------------------------------------------------------------------

## 0. Cómo leer este documento

Este documento reúne lo descubierto, debatido y decidido hasta ahora
sobre FitOS. Separa expresamente:

-   **Decisión tomada:** el usuario la ha elegido o confirmado.
-   **Propuesta/recomendación:** opción planteada durante el análisis,
    pero no necesariamente aprobada como decisión definitiva.
-   **Hipótesis:** explicación plausible que todavía necesita
    validación.
-   **Pendiente:** cuestión que requiere investigación, decisión o
    comprobación.
-   **Dato investigado:** información recogida sobre productos, formatos
    o tecnologías. Puede cambiar y debe verificarse antes de
    comprometerse con ella.

La información de competidores, precios, capacidades de exportación y
fuentes de datos es una fotografía de la investigación realizada, no una
garantía de que siga vigente. Los enlaces se conservan para poder volver
a las fuentes.

## 1. La idea en una frase

### Idea para el ejercicio Discovery

> Quiero crear una plataforma personal de fitness y nutrición que
> unifique los datos de distintas aplicaciones y utilice IA para ayudar
> a las personas a comprender y gestionar mejor su bienestar.

### Duda principal que debe resolver la investigación

> ¿Es realmente posible integrar y normalizar de forma fiable los datos
> de distintas aplicaciones de fitness y nutrición para ofrecer una
> experiencia unificada que resulte útil para los usuarios?

Esta formulación se eligió para el primer ejercicio del curso porque
expresa una idea concreta y una incertidumbre investigable. No es un
eslogan comercial.

### Descripción ampliada del concepto

FitOS sería una plataforma personal de fitness y nutrición. Una persona
podría utilizarla por su cuenta o invitar a un entrenador u otro
profesional para compartir una parte de su información. La plataforma
reuniría información que hoy puede estar repartida entre aplicaciones,
la interpretaría, la normalizaría y permitiría consultarla de forma
coherente.

La nutrición no dependería de que el usuario entrene. El entrenamiento y
la nutrición serían módulos separados que podrían conectarse cuando
tuviera sentido.

### Frases de posicionamiento exploradas

-   «Tu bienestar, conectado».
-   «Todo tu bienestar. Conectado e inteligente».

Son propuestas de lema, no decisiones de marca definitivas. Para el
ejercicio de Discovery se debe utilizar la idea descriptiva y la duda
principal de arriba.

------------------------------------------------------------------------

## 2. Problema que se quiere investigar

La hipótesis de partida es que la información personal de fitness y
nutrición suele estar fragmentada entre distintas aplicaciones y
servicios. Esa fragmentación puede dificultar:

-   Tener una visión conjunta de la evolución.
-   Consultar el historial a largo plazo.
-   Cambiar de aplicación sin perder continuidad.
-   Comparar información que procede de fuentes distintas.
-   Compartir datos relevantes con un profesional.
-   Reutilizar los datos en lugar de volver a introducirlos manualmente.

El problema no se limita a que falte otra aplicación para registrar
entrenamientos. La oportunidad que se quiere explorar es crear una capa
personal que reúna y dé sentido a información procedente de diferentes
fuentes.

### Hipótesis de problema

1.  Las personas utilizan varias aplicaciones para distintas partes de
    su bienestar.
2.  Los datos no siempre se comparten entre aplicaciones de una forma
    útil.
3.  Exportar información no garantiza que pueda importarse fácilmente en
    otra plataforma.
4.  La pérdida de historial o de contexto dificulta cambiar de
    herramienta o de profesional.
5.  Los usuarios podrían valorar una plataforma que conserve sus datos y
    los haga reutilizables.

Estas hipótesis tienen señales cualitativas, pero todavía no demuestran
demanda pagadora ni tamaño de mercado.

------------------------------------------------------------------------

## 3. Propuesta de valor y principios del producto

### Propuesta de valor funcional

-   Reunir información de entrenamiento y nutrición.
-   Importar archivos y, progresivamente, conectar servicios.
-   Normalizar formatos diferentes en un modelo común.
-   Conservar los datos originales y su procedencia.
-   Permitir el uso independiente o con profesionales invitados.
-   Utilizar IA para extraer, interpretar, resumir y facilitar acciones
    sobre los datos.

### Principios acordados o defendidos durante el diseño

1.  **El usuario está en el centro.** FitOS no debe ser una herramienta
    cuyo propietario real sea el entrenador.
2.  **Propiedad y portabilidad.** El usuario debe poder conservar y
    exportar su información.
3.  **Importación como pilar central.** No será una funcionalidad
    secundaria.
4.  **Entrenamiento y nutrición independientes.** Se puede utilizar uno
    sin el otro.
5.  **IA con supervisión.** La IA propone y ayuda; las modificaciones
    importantes deben validarse.
6.  **Procedencia preservada.** No se debe perder el origen, el nombre
    original, la unidad o el significado del dato.
7.  **Profesionales por invitación.** No se necesita un marketplace para
    que exista colaboración.
8.  **Permisos explícitos.** El profesional solo accede a la información
    autorizada por el usuario.
9.  **Modelo extensible.** Incorporar una nueva fuente de datos no
    debería obligar a rediseñar el núcleo.
10. **No sustituir profesionales sanitarios.** La IA no diagnostica ni
    reemplaza el criterio profesional.

------------------------------------------------------------------------

## 4. Decisiones tomadas

Esta es la tabla de referencia para evitar reabrir decisiones ya
cerradas sin una razón nueva.

  -----------------------------------------------------------------------
  Área                    Decisión definitiva     Consecuencia
  ----------------------- ----------------------- -----------------------
  Público inicial         **Público general**     No limitar FitOS a
                                                  atletas avanzados ni a
                                                  entrenadores.

  Entrenamiento           **Both: fuerza y        El MVP contempla ambos
                          cardio**                tipos. No significa
                                                  cubrir todas las
                                                  disciplinas deportivas
                                                  imaginables.

  Nutrición               **Tracking**            El foco inicial es
                                                  registrar y consultar
                                                  la ingesta, no
                                                  construir un
                                                  planificador dietético
                                                  completo.

  Importaciones           **Both: importador      Se contempla una vía
                          universal y conectores  genérica y parsers
                          específicos**           adaptados a
                                                  aplicaciones concretas.

  Plataforma inicial      **Web**                 Se comienza con una
                                                  aplicación web
                                                  responsive; móvil
                                                  nativo queda para más
                                                  adelante.

  Rol de usuarios         Particulares y          Ambos perfiles forman
                          profesionales           parte del concepto,
                                                  aunque el usuario
                                                  particular es autónomo.

  Relación con            Invitación del usuario  No se construye un
  profesionales                                   marketplace ni se
                                                  obliga a contratar un
                                                  profesional.

  Independencia de        Nutrición utilizable    El módulo nutricional
  nutrición               sin entrenamiento       puede funcionar por
                                                  separado.

  Importaciones           Funcionalidad central   La interoperabilidad es
                                                  uno de los principales
                                                  diferenciadores que se
                                                  quieren explorar.

  Identidad visual        Dirección Wellness      Verde salvia, fondos
                                                  cálidos, estética
                                                  limpia y
                                                  natural-tecnológica.
  -----------------------------------------------------------------------

### Interpretación precisa de «both» en entrenamiento

En la decisión de alcance, `both` se refiere a **fuerza y cardio**. No
debe interpretarse como soporte inicial para cualquier actividad física,
deporte de equipo, competición o disciplina especializada.

### Interpretación precisa de «both» en importaciones

Se quieren las dos aproximaciones:

-   **Conectores específicos:** importadores diseñados para formatos
    conocidos de aplicaciones concretas.
-   **Importador universal:** una vía flexible para archivos y
    estructuras no cubiertas por un conector dedicado.

Esto no equivale a prometer compatibilidad perfecta con cualquier
aplicación o archivo.

------------------------------------------------------------------------

## 5. Decisiones abiertas y cuestiones todavía no validadas

Aunque el alcance principal está definido, quedan cuestiones relevantes.

  -----------------------------------------------------------------------
  Cuestión                Estado actual           Qué falta
  ----------------------- ----------------------- -----------------------
  Nombre FitOS            Provisional             Comprobar
                                                  disponibilidad, marca y
                                                  dominio antes de
                                                  adoptarlo
                                                  comercialmente.

  Demanda real            No validada             Entrevistas, pruebas y
                                                  señales de disposición
                                                  a pagar.

  Segmento de entrada     Público general         Descubrir qué grupo
                          decidido; primer nicho  tiene el problema más
                          comercial no definido   intenso.

  Formatos del MVP        Hevy y Strong           Probar archivos reales
                          propuestos como         y cerrar
                          primeros conectores     especificaciones.

  MyFitnessPal            Candidato               Verificar exportación
                                                  disponible,
                                                  restricciones y
                                                  muestras reales.

  Cronometer              Candidato               Comprobar exactamente
                                                  los formatos y campos
                                                  exportados.

  Yazio                   Fuente potencial        No se verificó
                                                  exportación completa ni
                                                  API.

  Importación universal   Decidida como dirección Delimitar formatos y
                                                  estructura soportados
                                                  en cada versión.

  API de terceros         No garantizada          Verificar permisos,
                                                  términos, estabilidad y
                                                  coste de cada
                                                  proveedor.

  Base nutricional        Open Food Facts y BEDCA Verificar cobertura,
                          exploradas              licencias, calidad y
                                                  condiciones de uso
                                                  comercial.

  Autenticación           No cerrada              Elegir proveedor o
                                                  implementación propia.

  Hosting y despliegue    No cerrado              Elegir infraestructura
                                                  y estrategia de
                                                  entornos.

  Proveedor de IA         No cerrado              Comparar modelos,
                                                  costes, privacidad y
                                                  capacidades
                                                  multimodales.

  Cola de trabajos        Celery/RQ + Redis       Elegir según
                          propuesto               necesidades reales del
                                                  MVP.

  Almacenamiento de       S3 compatible propuesto Elegir proveedor y
  archivos                                        política de retención.

  Permisos profesionales  Concepto definido;      Definir matriz de
                          granularidad pendiente  permisos y acciones.

  Planificación           Fuera del MVP           Reevaluar tras validar
  nutricional                                     tracking.

  Suscripciones           Modelo orientativo      Entrevistas y pruebas
                          propuesto, no validado  de precio.

  App móvil               Fuera de la primera     Evaluar después de
                          entrega                 validar la web.

  HealthKit/Health        Futuro                  Requiere estudiar
  Connect                                         capacidades y
                                                  componente nativo.

  Micronutrientes         Deseable en el dominio  Decidir alcance inicial
                          nutricional             y disponibilidad fiable
                                                  de datos.

  Recetas por foto/PDF    Caso de IA propuesto    Medir precisión,
                          para MVP                incertidumbre y coste.
  -----------------------------------------------------------------------

### Duda central de Discovery

La duda más importante no es si técnicamente se puede leer un CSV. Es si
se puede conseguir una experiencia suficientemente fiable y útil cuando
los datos vienen de fuentes heterogéneas, incompletas y con significados
distintos.

Preguntas subordinadas:

-   ¿Qué fuentes utilizan realmente las personas entrevistadas?
-   ¿Qué datos pueden exportar?
-   ¿Qué información se pierde al exportar o cambiar de aplicación?
-   ¿Cuánto trabajo requiere limpiar los datos?
-   ¿Qué nivel de error tolerarían?
-   ¿Les resulta valioso conservar un historial unificado?
-   ¿Pagarían por ello?
-   ¿Qué parte del problema es más importante: entrenamiento, nutrición,
    continuidad o colaboración profesional?

------------------------------------------------------------------------

## 6. Usuarios y escenarios de uso

### Usuario particular

Puede utilizar FitOS sin entrenador ni nutricionista.

Necesidades previstas:

-   Registrar entrenamientos de fuerza y cardio.
-   Crear rutinas.
-   Consultar sesiones anteriores.
-   Registrar comidas y alimentos.
-   Crear y guardar recetas.
-   Importar datos de otras aplicaciones.
-   Entender su evolución.
-   Exportar sus datos.
-   Invitar a un profesional cuando lo desee.

### Profesional invitado

El profesional puede recibir acceso a un usuario que lo invita.

Necesidades previstas:

-   Aceptar una invitación.
-   Consultar los datos autorizados.
-   Revisar el progreso.
-   En una evolución posterior, asignar rutinas o planes dentro de los
    permisos concedidos.

El profesional no es propietario de los datos. Si el usuario revoca el
acceso, el profesional deja de poder consultar la información
compartida, mientras el usuario conserva su historial.

### Posibles varios profesionales

Se contempló que un usuario pueda compartir información con diferentes
profesionales, por ejemplo un entrenador y un nutricionista, con
permisos distintos. Es una dirección de diseño futura; no se ha definido
toda su implementación para el MVP.

### Escenarios principales

1.  Persona que solo quiere registrar su alimentación.
2.  Persona que solo quiere registrar sus entrenamientos.
3.  Persona que combina entrenamiento y nutrición.
4.  Persona que migra su historial desde otra aplicación.
5.  Persona que importa una receta desde una imagen o documento.
6.  Persona que invita a un entrenador.
7.  Persona que consulta su progreso con ayuda de IA.

------------------------------------------------------------------------

## 7. Investigación de competidores y alternativas

La investigación identificó competidores directos y aplicaciones que
podrían ser fuentes de datos. La conclusión no fue que FitOS deba
competir como un entrenador virtual más barato, sino que debería
diferenciarse por interoperabilidad, autonomía del usuario y continuidad
de datos.

### 7.1. Competidores directos

#### ABC Trainerize

-   Plataforma de coaching y gestión de clientes.
-   Rutinas, seguimiento, nutrición, hábitos e integraciones.
-   Referencia para comprender el mercado de entrenamiento online.

Web: https://www.trainerize.com/

#### Everfit

-   Plataforma para entrenadores y clientes.
-   Rutinas, seguimiento, comunicación y nutrición.

Web: https://everfit.io/

#### TrueCoach

-   Plataforma centrada en la relación entrenador-cliente y programación
    del entrenamiento.
-   En la investigación se observó un precio publicado desde
    aproximadamente 26,34 USD/mes; debe volver a comprobarse antes de
    cualquier comparación comercial.

Web: https://truecoach.co/

#### Harbiz

-   Competidor relevante en España.
-   Gestión para entrenadores, nutricionistas y centros.
-   Rutinas, nutrición, clientes, negocio, cobros, marca propia y
    funciones de IA.
-   En la página consultada aparecían referencias de Basic con 5
    clientes por 19 €/mes y Pro con 50 clientes por 119 €/mes, sin IVA,
    con condiciones y complementos que pueden afectar al precio.
-   Los precios pueden cambiar y no deben tratarse como vigentes sin
    verificación.

Web: https://www.harbiz.io/\
Tarifas: https://www.harbiz.io/tarifas

#### PraxiaFit

-   Competidor español con entrenamiento, nutrición, recetas, gestión de
    alumnos y portal/app.
-   Se identificaron funciones de IA para altas desde Excel, generación
    y asignación de planes y rutinas, consultas sobre cartera y flujos
    con confirmación humana.
-   La información consultada mostraba precios orientativos publicados
    desde noviembre de 2026: Solo Nutricionista 19 €/mes, Solo
    Entrenador 19 €, Pro 39 € y Clínica 69 €. Es necesario comprobar
    vigencia, impuestos y condiciones.

Web: https://www.praxiafit.com/\
Funcionalidades: https://praxiafit.com/funcionalidades

#### Trainera

-   Relevante por su posicionamiento en migración desde plataformas como
    Trainerize, TrueCoach y My PT Hub.
-   Refuerza la importancia potencial del problema de portabilidad.

Web: https://trainera.fit/

### 7.2. Aplicaciones fuente y alternativas indirectas

#### Hevy

-   Aplicación de registro de entrenamientos.
-   Documentación oficial localizada para exportar datos.
-   Se considera uno de los primeros formatos candidatos para el
    importador.

Documentación:
https://help.hevyapp.com/hc/es/articles/43708290987415-Exportar-tus-datos-desde-Hevy

#### Strong

-   Permite exportar datos de entrenamiento a CSV, con ciertas
    limitaciones.
-   Candidato para un parser específico.

Documentación: https://help.strongapp.io/article/235-export-workout-data

#### MyFitnessPal

-   La documentación consultada indica que usuarios Premium/Premium+
    pueden exportar archivos CSV de nutrición, progreso y ejercicio
    dentro de un ZIP.
-   No debe prometerse exportación completa para cuentas gratuitas sin
    comprobar las condiciones vigentes.

Documentación:
https://support.myfitnesspal.com/hc/en-us/articles/360032273352-Export-your-nutrition-progress-and-exercise-data

#### Cronometer

-   Se identificó como posible fuente de datos nutricionales, ejercicio
    y biometría mediante CSV.
-   Queda pendiente comprobar documentación, campos y muestras actuales.

#### Yazio

-   Se consideró una fuente potencial.
-   No se confirmó exportación completa ni API en la investigación
    realizada.

#### Apple HealthKit

-   Puede actuar como repositorio central de datos de salud y actividad.
-   La integración requiere permisos y una aplicación compatible con el
    ecosistema Apple; no basta con una web responsive.
-   Se pospone para una fase posterior.

Documentación: https://developer.apple.com/documentation/healthkit

#### Android Health Connect

-   Proporciona tipos de datos para entrenamientos, medidas, nutrición,
    hidratación y otros registros.
-   Su integración deberá estudiarse como parte de una estrategia móvil
    futura.

Documentación:
https://developer.android.com/health-and-fitness/health-connect/data-types

### 7.3. Lectura competitiva

Los productos existentes ya ofrecen muchas funciones comunes: rutinas,
seguimiento, planes, comunicación y herramientas para entrenadores. Por
eso, competir únicamente por tener más funciones o un precio menor sería
una estrategia débil.

La oportunidad hipotética de FitOS está en combinar:

1.  Usuario particular autónomo.
2.  Importación y normalización de información externa.
3.  Historial personal portable.
4.  Entrenamiento y nutrición independientes pero conectables.
5.  Colaboración profesional voluntaria.
6.  IA contextual apoyada en datos reales.

No se ha demostrado que ningún competidor carezca por completo de estas
funciones. La diferenciación debe validarse comparando flujos concretos,
no solo mensajes comerciales.

------------------------------------------------------------------------

## 8. Señales de demanda y validación

Se localizaron conversaciones de usuarios que expresan frustración por
la fragmentación de aplicaciones.

### Conversaciones localizadas

-   Debate sobre la frustración de que aplicaciones como MyFitnessPal,
    Strava y Whoop no compartan datos de forma útil:\
    https://www.reddit.com/r/FitnessTrackers/comments/1t13jd8/anyone_else_frustrated_that_none_of_these/

-   Conversación sobre el cansancio de utilizar muchas aplicaciones
    distintas para entrenamiento, nutrición y running:\
    https://www.reddit.com/r/workout/comments/1jfmix8/am_i_the_only_one_tired_of_having_a_lot_of/

-   Reseñas de Trainerize en Capterra, con comentarios sobre curva de
    aprendizaje y experiencia de uso:\
    https://www.capterra.com/p/140262/Trainerize/reviews/

-   Comparativa de Trainerize y Everfit en Capterra:\
    https://www.capterra.com/compare/140262-202837/Trainerize-vs-Everfit

### Qué permiten concluir estas señales

Permiten afirmar que hay usuarios que expresan problemas relacionados
con fragmentación e integración. No permiten concluir:

-   Cuántas personas tienen el problema.
-   Cuántas pagarían por resolverlo.
-   Qué precio aceptarían.
-   Qué segmento es más atractivo.
-   Que FitOS tenga product-market fit.

### Plan de validación propuesto

Entrevistas sugeridas:

  Perfil                                    Número propuesto
  --------------------------------------- ------------------
  Personas que entrenan por su cuenta                     15
  Personas que entrenan con profesional                   10
  Entrenadores                                            10
  Nutricionistas                                           5
  **Total**                                           **40**

No es una muestra estadísticamente representativa. Es una primera
exploración cualitativa.

### Temas para las entrevistas

-   Qué aplicaciones utilizan hoy.
-   Qué datos registran en cada una.
-   Cómo consultan su historial.
-   Si han cambiado de aplicación.
-   Qué han perdido o tenido que reconstruir.
-   Si han intentado exportar datos.
-   Qué problemas encontraron al importar.
-   Cómo comparten información con profesionales.
-   Qué información les gustaría tener reunida.
-   Qué solución utilizan actualmente.
-   Qué han pagado por resolver problemas similares.
-   Qué les haría cambiar de herramienta.

Es preferible preguntar por comportamientos pasados y problemas reales
antes que preguntar si les gusta la idea.

### Landing page sugerida

Se propuso probar tres mensajes:

1.  Importar y unificar datos de entrenamiento y alimentación.
2.  Gestionar recetas y seguimiento nutricional.
3.  Compartir evolución con un profesional sin perder el control de los
    datos.

Medir registros e interés concreto, no solo likes o comentarios
positivos.

------------------------------------------------------------------------

## 9. Importador universal: investigación y diseño

### 9.1. Por qué es central

El importador puede convertir datos aislados en un historial útil. La
complejidad no está solo en leer archivos, sino en preservar su
significado.

Ejemplos de diferencias semánticas:

-   Entrenamiento planificado no es una sesión realizada.
-   Una receta no es una comida consumida.
-   Un objetivo nutricional no es una ingesta real.
-   El mismo ejercicio puede tener nombres distintos.
-   Las unidades pueden variar.
-   Un dato puede estar incompleto o ser una estimación.

### 9.2. Flujo de importación propuesto

1.  Recepción del archivo.
2.  Identificación del origen y formato.
3.  Extracción mediante parser específico o IA/OCR.
4.  Conversión a un modelo intermedio.
5.  Normalización.
6.  Correspondencia con ejercicios, alimentos, ingredientes o recetas.
7.  Validación de campos, duplicados y valores anómalos.
8.  Vista previa.
9.  Confirmación explícita.
10. Persistencia.
11. Registro de procedencia y auditoría.
12. Posibilidad de revertir el lote.

### 9.3. Modelo intermedio

Los parsers no deben escribir directamente en las tablas finales. Todos
deben generar una representación intermedia común.

Ejemplo ilustrativo:

``` json
{
  "record_type": "workout_session",
  "source": "hevy",
  "source_id": "external-123",
  "started_at": "2026-10-30T18:30:00",
  "exercises": [
    {
      "original_name": "Bench Press",
      "sets": [
        {
          "repetitions": 10,
          "weight_kg": 60
        }
      ]
    }
  ]
}
```

El ejemplo representa la idea del contrato, no un esquema final cerrado.

### 9.4. Conservación de procedencia

Cada registro importado debería conservar:

-   Aplicación de origen.
-   Identificador externo, si existe.
-   Nombre original.
-   Valores originales.
-   Unidades originales.
-   Fecha y zona horaria cuando se conozcan.
-   Lote de importación.
-   Correspondencia canónica aplicada.
-   Confianza de una extracción asistida por IA.
-   Resultado de validación.
-   Referencia al archivo original, según política de retención.

### 9.5. Idempotencia y reversibilidad

-   Si existen identificadores externos fiables, utilizarlos para evitar
    duplicados.
-   Si no existen, detectar posibles duplicados y pedir revisión cuando
    haya ambigüedad.
-   No descartar registros desconocidos silenciosamente.
-   No convertir una correspondencia sugerida por IA en verdad
    definitiva sin validación.
-   Una importación confirmada debe poder revertirse sin borrar datos
    creados manualmente.
-   Mantener auditoría de lo importado, modificado y revertido.

### 9.6. Papel de la IA

La IA puede: - Leer documentos e imágenes. - Extraer campos de formatos
no conocidos. - Proponer correspondencias. - Explicar anomalías. -
Ayudar a mapear nombres.

La IA no debe: - Inventar valores que falten. - Calcular por sí sola los
nutrientes definitivos. - Cambiar silenciosamente el significado de un
registro. - Ejecutar escrituras sin validación y autorización.

Los parsers deterministas y las reglas deben tener prioridad para
formatos conocidos.

------------------------------------------------------------------------

## 10. Nutrición: alcance y fuentes de datos

### 10.1. Decisión de alcance

La elección definitiva para el alcance inicial es **tracking**.

Por tanto, el MVP se centra en:

-   Alimentos.
-   Ingredientes.
-   Recetas.
-   Registro de comidas.
-   Cantidades y unidades.
-   Calorías y macronutrientes.
-   Consulta del historial de ingesta.

La planificación de menús, la generación de dietas y la planificación
automática quedan fuera del MVP.

### 10.2. Recetas

Se planteó permitir que el usuario introduzca recetas mediante:

-   Texto.
-   Entrada manual.
-   Foto.
-   PDF.
-   Enlace web, como posible evolución.
-   Voz, como posible evolución.

La IA puede extraer ingredientes, cantidades e instrucciones. El usuario
debe revisar el resultado.

### 10.3. Precisión nutricional

Una foto no permite conocer con certeza las cantidades, el aceite, la
sal o todos los ingredientes. FitOS debe distinguir entre:

-   Datos exactos procedentes de ingredientes y cantidades conocidas.
-   Valores calculados a partir de una base nutricional.
-   Estimaciones derivadas de una imagen o descripción.

La incertidumbre debe mostrarse. No se debe presentar una estimación
visual como una medición exacta.

### 10.4. Bases de datos exploradas

**Open Food Facts** - API y base de datos de productos alimentarios. -
Se identificó documentación de API v3. - La base utiliza licencias
diferenciadas: contenidos de base de datos bajo ODbL y fotografías bajo
CC BY-SA. - Los datos son colaborativos y pueden estar incompletos o ser
incorrectos. - Revisar condiciones y obligaciones antes de uso
comercial.

Documentación:
https://github.com/openfoodfacts/openfoodfacts-server/blob/main/docs/api/index.md

**BEDCA** - Se mencionó como base española de composición de
alimentos. - No se confirmó una API ni su licencia para el uso
previsto. - No debe asumirse que se puede integrar comercialmente sin
investigar.

------------------------------------------------------------------------

## 11. Privacidad, seguridad y regulación

FitOS podría tratar información relacionada con la salud y el bienestar.
Es una cuestión transversal, no una tarea para el final del desarrollo.

### Cuestiones identificadas

-   Los datos de salud pueden ser categorías especiales de datos bajo el
    RGPD.
-   El artículo 9 requiere una condición válida para tratar esas
    categorías; el consentimiento explícito puede ser una de las vías
    aplicables, según el caso.
-   Hay que definir finalidad, base jurídica, minimización, retención,
    derechos, seguridad y gestión de proveedores.
-   La información compartida con profesionales necesita permisos claros
    y revocables.
-   Los datos procedentes de HealthKit tienen restricciones específicas
    de uso; no deben utilizarse para publicidad o marketing de formas
    prohibidas por las políticas de Apple.
-   Los archivos subidos requieren controles de acceso, validación y
    almacenamiento privado.

Referencia AEPD:\
https://www.aepd.es/areas-de-actuacion/salud/tus-derechos-en-relacion-con-tus-datos-de-salud

Directrices Apple:\
https://developer.apple.com/app-store/review/guidelines/es/

### Principios técnicos de seguridad propuestos

-   Separación estricta de datos por usuario.
-   Autorización en backend para cada recurso y operación.
-   Cifrado en tránsito.
-   Gestión segura de credenciales.
-   Archivos privados y enlaces temporales.
-   Límites de tamaño y validación de archivos.
-   Registro de accesos y cambios relevantes.
-   Exportación y eliminación de datos.
-   Consentimiento y revocación para el acceso profesional.
-   Protección frente a instrucciones maliciosas incluidas en documentos
    importados.
-   Copias de seguridad y procedimientos de recuperación.

El diseño técnico no equivale por sí mismo a cumplimiento legal. Antes
de comercializar el producto se necesita una revisión jurídica y de
privacidad específica.

------------------------------------------------------------------------

## 12. Modelo de negocio explorado

No se ha validado el modelo de negocio ni la disposición a pagar. Se
planteó una posible combinación de suscripción particular y profesional.

### 12.1. Precios particulares propuestos

  ------------------------------------------------------------------------
  Plan                           Precio exploratorio Idea
  --------------------- ---------------------------- ---------------------
  Free                                       0 €/mes Registro básico,
                                                     biblioteca limitada,
                                                     nutrición básica,
                                                     importaciones
                                                     limitadas e historial
                                                     reciente.

  Premium                                 6,99 €/mes Historial ampliado,
                                                     funciones avanzadas e
                                                     importaciones
                                                     mayores.

  Premium Plus                           10,99 €/mes IA más avanzada,
                                                     análisis nutricional
                                                     ampliado y mayor
                                                     volumen de
                                                     importación.
  ------------------------------------------------------------------------

### 12.2. Precios profesionales propuestos

  Plan                 Precio exploratorio Idea
  ------------------ --------------------- ------------------------------
  Coach                        19,99 €/mes Hasta 10 alumnos.
  Coach Pro                    34,99 €/mes Hasta 20 alumnos.
  Bloque adicional             +9,99 €/mes Cada 10 alumnos adicionales.

Estos importes son hipótesis de pricing, no precios aprobados ni
validados.

### 12.3. Principio para evitar doble cobro

Se propuso que cada plaza premium de un alumno tenga un único pagador:
el propio usuario o el profesional. Evitar cobrar dos veces por la misma
capacidad.

### 12.4. Restricciones del plan gratuito

Se debatió limitar el acceso al historial antiguo, pero no destruirlo.
Una posible propuesta era permitir consultar los últimos siete días en
Free y recuperar el acceso ampliado al suscribirse.

Este planteamiento no está validado y necesita una revisión cuidadosa:
la propiedad y exportabilidad de los datos deben mantenerse incluso si
el usuario deja de pagar.

### 12.5. Pendiente de validar

-   Si los usuarios particulares pagarían.
-   Si los profesionales pagarían por gestionar alumnos.
-   Qué funciones justifican cada nivel.
-   Si conviene cobrar al particular, al profesional o permitir ambos
    modelos.
-   Coste real de IA, almacenamiento y procesamiento.
-   Cómo evitar que los límites de uso destruyan la propuesta de
    portabilidad.

------------------------------------------------------------------------

## 13. MVP propuesto para Dev AI Expert

El MVP debe demostrar una aplicación real y los principales aprendizajes
del curso. No debe intentar construir desde el primer día todo el
producto comercial.

### 13.1. Funcionalidades propuestas

-   Registro, autenticación y perfil.
-   Biblioteca de ejercicios.
-   Creación de rutinas.
-   Registro de sesiones de fuerza y cardio.
-   Historial y estadísticas básicas.
-   Alimentos, ingredientes y recetas.
-   Registro de comidas.
-   Cálculos nutricionales deterministas.
-   Importación CSV/JSON genérica.
-   Importadores específicos para Hevy y Strong.
-   MyFitnessPal si se valida el formato y se dispone de muestras.
-   Extracción de receta desde PDF o imagen.
-   Asistente que consulta datos reales del usuario.
-   Exportación CSV/JSON.
-   Invitación y permisos profesionales básicos, si el calendario lo
    permite.

### 13.2. Fuera de la primera entrega

-   App nativa.
-   Integración directa HealthKit y Health Connect.
-   Sincronización automática con wearables.
-   Marketplace.
-   Chat y videollamadas.
-   Pagos y facturación.
-   Planificación automática de menús.
-   Generación completa de dietas.
-   Diagnóstico o recomendaciones clínicas.
-   Cobertura universal de deportes.
-   Sincronización bidireccional con todos los proveedores.
-   Suscripciones comerciales.

### 13.3. Tres demostraciones principales

**Demo 1 --- Importar entrenamiento** 1. Subir un CSV de Hevy. 2.
Reconocer la estructura. 3. Interpretar sesiones y ejercicios. 4. Mapear
nombres a ejercicios canónicos. 5. Mostrar vista previa. 6. Confirmar.
7. Consultar el historial importado.

**Demo 2 --- Receta con IA** 1. Subir una foto o PDF. 2. Extraer
ingredientes y cantidades. 3. Mostrar incertidumbre y campos
incompletos. 4. Revisar y confirmar. 5. Calcular nutrientes usando datos
estructurados.

**Demo 3 --- Asistente contextual** 1. Consultar al asistente sobre el
historial. 2. Recuperar datos reales mediante herramientas del backend.
3. Responder con un resumen verificable. 4. Proponer una acción sin
ejecutarla unilateralmente.

La colaboración profesional es un escenario de producto importante, pero
puede quedar como fase posterior si amenaza el alcance del proyecto
académico.

------------------------------------------------------------------------

## 14. Arquitectura técnica propuesta

### 14.1. Stack recomendado

  -----------------------------------------------------------------------
  Capa                    Tecnología propuesta    Motivo
  ----------------------- ----------------------- -----------------------
  Frontend                Next.js + React         Aplicación web
                                                  responsive.

  Lenguaje frontend       TypeScript              Tipado y
                                                  mantenibilidad.

  Estilos                 Tailwind CSS            Sistema visual
                                                  consistente.

  Componentes             shadcn/ui               Componentes
                                                  reutilizables.

  Backend                 Python + FastAPI        API y lógica de
                                                  dominio.

  Validación              Pydantic                Validación de entradas
                                                  y contratos.

  ORM                     SQLAlchemy              Persistencia
                                                  relacional.

  Base de datos           PostgreSQL              Relaciones y
                                                  transacciones.

  Migraciones             Alembic                 Evolución del esquema.

  Procesamiento tabular   Pandas o Polars         CSV y transformaciones.

  Trabajos asíncronos     Celery o RQ             Procesamiento de
                                                  archivos.

  Cola/caché              Redis                   Coordinación de
                                                  trabajos.

  IA                      API de modelos LLM      Extracción multimodal y
                                                  asistente.

  Vectorial               pgvector                Recuperación semántica
                                                  cuando aporte valor.

  Archivos                Almacenamiento S3       Archivos privados y
                          compatible              escalables.

  Tests                   Pytest y Playwright     Pruebas backend y
                                                  end-to-end.
  -----------------------------------------------------------------------

La elección concreta de proveedor de autenticación, hosting,
almacenamiento y modelo LLM sigue abierta.

### 14.2. Estilo arquitectónico

Se recomienda un **monolito modular**, no microservicios.

Ventajas: - Menos complejidad operativa. - Transacciones más
sencillas. - Desarrollo más rápido. - Límites de dominio claros. -
Posibilidad de extraer workers o servicios más adelante si existe una
necesidad real.

### 14.3. Motores de dominio

**Training Engine** - Ejercicios. - Rutinas. - Sesiones. - Series. -
Estadísticas.

**Nutrition Engine** - Alimentos. - Nutrientes. - Ingredientes. -
Recetas. - Comidas. - Cálculos deterministas.

**Import Engine** - Detección de formato. - Parsers. - Modelo
intermedio. - Normalización. - Correspondencias. - Validación. -
Reversión y auditoría.

**AI Engine** - Extracción multimodal. - Asistente contextual. -
Herramientas/function calling. - Recuperación de contexto. - Propuestas
de acciones.

### 14.4. Estructura de backend propuesta

``` text
backend/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── permissions.py
│   │   └── database.py
│   ├── modules/
│   │   ├── users/
│   │   ├── training/
│   │   ├── nutrition/
│   │   ├── imports/
│   │   │   ├── parsers/
│   │   │   ├── normalizers/
│   │   │   ├── validators/
│   │   │   └── providers/
│   │   ├── ai/
│   │   │   ├── tools/
│   │   │   ├── prompts/
│   │   │   └── retrieval/
│   │   ├── professionals/
│   │   └── audit/
│   ├── shared/
│   └── workers/
├── migrations/
└── tests/
```

### 14.5. RAG y consultas estructuradas

No todo debe resolverse con embeddings.

-   Para buscar recetas parecidas o ejercicios por similitud, la
    recuperación semántica puede ayudar.
-   Para contar sesiones, sumar calorías o consultar progresos, se deben
    utilizar consultas estructuradas en SQL.
-   El modelo no debe ejecutar SQL arbitrario.
-   Las herramientas del asistente deben aplicar permisos y validaciones
    del backend.

### 14.6. Arquitectura del importador

Los parsers no escribirán directamente en las tablas de negocio. Todos
producirán un modelo intermedio común. El flujo será:

Archivo → identificación → parser/OCR/IA → modelo intermedio →
normalización → validación → vista previa → confirmación → persistencia
→ auditoría.

------------------------------------------------------------------------

## 15. Modelo de datos conceptual

El modelo relacional propuesto incluye estas entidades.

### Usuarios

-   `users`
-   `user_profiles`

### Entrenamiento

-   `exercises`
-   `exercise_aliases`
-   `workout_templates`
-   `workout_template_items`
-   `workout_sessions`
-   `workout_exercises`
-   `workout_sets`

### Nutrición

-   `foods`
-   `food_nutrients`
-   `recipes`
-   `recipe_ingredients`
-   `meals`
-   `meal_items`

### Importaciones

-   `import_batches`
-   `imported_records`

### Colaboración profesional

-   `professional_relationships`
-   `permissions`

### Auditoría

-   `audit_logs`

### Relaciones importantes

-   Un usuario tiene un perfil.
-   Un usuario puede crear muchas rutinas y sesiones.
-   Una rutina contiene ejercicios planificados.
-   Una sesión contiene ejercicios realizados y series.
-   Un ejercicio puede tener varios alias de diferentes proveedores.
-   Una receta contiene ingredientes.
-   Una comida contiene alimentos o recetas.
-   Un lote de importación contiene registros originales.
-   Una relación profesional vincula a un usuario con un profesional.
-   Los permisos pertenecen a una relación y delimitan los recursos
    accesibles.

### Campos y reglas importantes

**`exercise_aliases`** - `exercise_id` - `source_name` -
`source_provider` - `external_id`

Permite mapear nombres como `Bench Press`, `Barbell Bench Press` y
`Press banca` al mismo ejercicio canónico, conservando la etiqueta de
origen.

**`workout_sessions`** - `user_id` - `template_id` opcional -
`started_at` - `ended_at` - `source_type`

Distingue sesiones realizadas de rutinas planificadas.

**`meal_items`** - Referencia a alimento o receta. - Cantidad y
unidad. - Instantánea de calorías y macronutrientes utilizados al
registrar.

La instantánea evita que una actualización futura de la base de
alimentos cambie retrospectivamente lo que el usuario registró.

**`food_nutrients`** - `food_id` - `nutrient_code` - `amount` - `unit` -
`basis_quantity`

Modelo extensible para diferentes nutrientes.

**`import_batches`** - Usuario. - Proveedor/origen. - Archivo y tipo. -
Estado. - Número de registros detectados, importados y rechazados. -
Fechas de inicio y finalización.

**`imported_records`** - Lote. - Tipo de registro. - Identificador
externo. - `original_payload` JSONB. - Entidad normalizada y su ID. -
Confianza. - Estado de validación. - Error, si existe.

**`professional_relationships` y `permissions`** - Estado de invitación
y aceptación. - Fecha de revocación. - Recurso. - Nivel de permiso. -
Fechas de concesión y revocación.

Los permisos deben verificarse en cada operación de backend.

------------------------------------------------------------------------

## 16. Identidad visual

### Dirección elegida

Se eligió la dirección **Wellness** como orientación visual.

Características propuestas:

-   Verde salvia como color principal.
-   Blanco cálido y crema.
-   Arena y terracota suave como acentos.
-   Tipografía Inter o Manrope.
-   Iconografía sencilla y redondeada.
-   Interfaz limpia, amable y moderna.
-   Sensación natural y tecnológica.
-   Evitar estética de gimnasio hardcore, neón o excesivamente agresiva.

Se propuso una identidad común para particulares y profesionales, con
disposiciones diferentes según el rol.

La dirección general está elegida; los tokens, componentes y diseño
final todavía no están cerrados.

------------------------------------------------------------------------

## 17. Roadmap consolidado

  -----------------------------------------------------------------------
  Fase                    Objetivo                Resultado
  ----------------------- ----------------------- -----------------------
  0\. Discovery           Validar problema,       Hipótesis y alcance
                          fuentes y formatos      

  1\. Fundamentos         Repo, entorno,          Aplicación ejecutable
                          autenticación y base de 
                          datos                   

  2\. Entrenamiento       Biblioteca, rutinas,    Módulo de entrenamiento
                          sesiones e historial    

  3\. Nutrición           Alimentos, recetas y    Tracking nutricional
                          comidas                 

  4\. Importaciones       Parsers, normalización  Import Engine
                          y revisión              

  5\. IA                  Extracción y asistente  Funciones inteligentes
                          contextual              

  6\. Profesionales       Invitaciones y permisos Colaboración básica

  7\. Comercialización    Validación de precio,   Producto comercial
                          pagos y planes          inicial

  8\. Evolución           App móvil, HealthKit,   Ecosistema ampliado
                          Health Connect y más    
                          fuentes                 
  -----------------------------------------------------------------------

Para el proyecto académico, la prioridad es demostrar fundamentos,
entrenamiento, nutrición, importaciones e IA. Las fases profesionales y
comerciales pueden evolucionar después si el tiempo es limitado.

------------------------------------------------------------------------

## 18. Riesgos identificados

  -----------------------------------------------------------------------
  Riesgo                  Por qué importa         Mitigación propuesta
  ----------------------- ----------------------- -----------------------
  Formatos de exportación Los parsers pueden      Fixtures de prueba y
  cambiantes              romperse                versionado por
                                                  proveedor.

  Datos incompletos       Importaciones engañosas Validación y vista
                                                  previa.

  Nombres distintos para  Estadísticas            Alias y catálogo
  el mismo ejercicio      fragmentadas            canónico.

  Unidades incompatibles  Cálculos erróneos       Normalización explícita
                                                  de unidades.

  Duplicados              Historial incorrecto    Idempotencia y
                                                  detección de
                                                  duplicados.

  IA inventa campos       Datos falsos            Structured Outputs,
                                                  validación y
                                                  confirmación.

  Estimaciones            Confianza del usuario   Mostrar fuente e
  nutricionales                                   incertidumbre.
  imprecisas                                      

  Dependencia de APIs     Cambios de acceso o     Priorizar importación
  externas                precio                  de archivos y
                                                  desacoplar proveedores.

  Coste de IA             Puede erosionar el      Medir coste por
                          modelo de negocio       operación y limitar
                                                  tareas innecesarias.

  Datos sensibles         Riesgo legal y          Privacidad desde el
                          reputacional            diseño y revisión
                                                  legal.

  Alcance excesivo        No terminar el proyecto MVP cerrado y fases
                                                  verticales.

  Competidores            Dificultad de           Validar el valor de
  consolidados            diferenciación          interoperabilidad y
                                                  autonomía.

  Falta de disposición a  No hay negocio          Entrevistas y pruebas
  pagar                   demostrado              de precio.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 19. Criterios de aceptación del MVP

El MVP estará demostrado cuando se puedan realizar estos recorridos:

### Entrenamiento

1.  Crear cuenta.
2.  Crear una rutina de fuerza.
3.  Registrar una sesión.
4.  Consultar el historial.
5.  Ver evolución de un ejercicio.

### Importación

1.  Subir un archivo Hevy compatible.
2.  Reconocer el formato.
3.  Interpretar sesiones y ejercicios.
4.  Proponer correspondencias.
5.  Revisar y confirmar.
6.  Ver los datos importados.
7.  Revertir el lote sin afectar a registros manuales.

### Nutrición

1.  Crear o seleccionar alimentos.
2.  Registrar una comida.
3.  Consultar calorías y macros.
4.  Crear una receta.
5.  Registrar una receta como consumida.

### IA

1.  Subir una receta en PDF o imagen.
2.  Extraer ingredientes y cantidades.
3.  Mostrar campos dudosos o estimados.
4.  Confirmar la información.
5.  Calcular nutrientes mediante el motor determinista.

### Portabilidad

1.  Exportar datos a CSV o JSON.
2.  Comprobar que se conserva la estructura esencial y procedencia.

### Seguridad

1.  Un usuario no puede acceder a datos de otro.
2.  Los archivos no son públicos.
3.  Las operaciones del asistente pasan por autorización.
4.  La revocación de permisos elimina el acceso del profesional.

------------------------------------------------------------------------

## 20. Próximas acciones recomendadas

Orden de trabajo propuesto:

1.  **Consolidar el Discovery:** conservar este documento como fuente de
    decisiones.
2.  **Validar el problema:** realizar entrevistas centradas en
    comportamientos y problemas reales.
3.  **Conseguir archivos reales:** obtener exportaciones de Hevy y
    Strong, y muestras de MyFitnessPal/Cronometer cuando sea posible.
4.  **Probar el riesgo técnico principal:** construir un pequeño
    prototipo que lea dos formatos y los transforme al modelo
    intermedio.
5.  **Definir el contrato de importación:** especificar campos,
    unidades, procedencia, duplicados y errores.
6.  **Cerrar el stack operativo:** autenticación, hosting,
    almacenamiento, modelo LLM y tareas asíncronas.
7.  **Crear el repositorio y el entorno reproducible.**
8.  **Implementar una primera funcionalidad vertical:** registro de una
    sesión y consulta de historial.
9.  **Añadir nutrición y después el importador.**
10. **Incorporar IA cuando existan datos y herramientas reales que pueda
    utilizar.**

### Primer experimento técnico recomendado

Antes de construir toda la aplicación, hacer una prueba pequeña:

-   Obtener una exportación real de Hevy.
-   Leerla con un parser.
-   Transformar una sesión a un esquema canónico.
-   Mapear nombres de ejercicios.
-   Detectar duplicados.
-   Mostrar una vista previa.
-   Guardar el lote y poder revertirlo.

Este experimento ataca directamente la duda central del Discovery y
reduce el riesgo más diferenciador del proyecto.

------------------------------------------------------------------------

## 21. Registro resumido de decisiones

### Decisiones confirmadas por el usuario

-   Público general.
-   Entrenamiento de fuerza y cardio.
-   Nutrición centrada en tracking.
-   Importador universal y conectores específicos.
-   Plataforma inicial web.
-   Particulares y profesionales como perfiles contemplados.
-   Usuario particular autónomo.
-   Profesionales incorporados por invitación del usuario.
-   Nutrición independiente del entrenamiento.
-   Importaciones como pilar central.
-   Dirección visual Wellness.

### Propuestas aceptadas como base de trabajo, pero que no equivalen a decisiones irreversibles

-   FitOS como nombre provisional.
-   PostgreSQL, FastAPI, Next.js y TypeScript.
-   Monolito modular.
-   pgvector para recuperación semántica cuando sea útil.
-   Redis y worker para tareas de importación.
-   Almacenamiento S3 compatible.
-   Hevy y Strong como primeros conectores.
-   Extracción de recetas desde PDF o imagen.
-   Tres demostraciones principales del proyecto.

### Propuestas no validadas

-   Precios y planes Free/Premium/Premium Plus/Coach.
-   Límites de historial por suscripción.
-   Cantidad de clientes por plan profesional.
-   Disposición a pagar.
-   Demanda suficiente.
-   Ventaja competitiva defendible.
-   Integración directa con proveedores externos.
-   Compatibilidad amplia del importador universal.

------------------------------------------------------------------------

## 22. Conclusión

FitOS parte de una idea clara: ofrecer a las personas un lugar propio
donde reunir y comprender sus datos de entrenamiento y nutrición, aunque
procedan de aplicaciones diferentes, y permitir que compartan parte de
esa información con profesionales si lo desean.

La decisión estratégica más importante es que FitOS no será simplemente
otra aplicación de rutinas o un software de gestión de entrenadores. Su
apuesta es la **continuidad, interoperabilidad y propiedad de los datos
personales**, con IA como herramienta para convertir información
dispersa en información útil.

La gran incógnita sigue siendo la misma que se planteó en el primer
ejercicio del curso:

> ¿Podemos integrar y normalizar datos heterogéneos con suficiente
> fiabilidad y aportar tanto valor al usuario que quiera utilizar FitOS
> como su plataforma personal?

Esa es la pregunta que debe guiar la investigación y el primer
prototipo.
