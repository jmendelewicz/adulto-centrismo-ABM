# Simular la Opresión, Visualizar la Agencia

**Un dispositivo de experimentación algorítmica sobre el adultocentrismo y las tensiones de poder intergeneracionales**

Modelo basado en agentes (ABM) desarrollado en **NetLogo 7** para visualizar y manipular las dinámicas del sistema adultocéntrico, sus prácticas adultistas y la agencia política de las niñeces.

---

## Tabla de contenidos

- [Acerca del proyecto](#acerca-del-proyecto)
- [Marco teórico](#marco-teórico)
- [Arquitectura del modelo](#arquitectura-del-modelo)
- [Visualización](#visualización)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos](#requisitos)
- [Cómo ejecutarlo](#cómo-ejecutarlo)
- [Controles de la interfaz](#controles-de-la-interfaz)
- [Escenarios predefinidos](#escenarios-predefinidos)
- [Versionado](#versionado)
- [Referencias bibliográficas](#referencias-bibliográficas)
- [Autoría](#autoría)

---

## Acerca del proyecto

Este dispositivo inscribe su relevancia en la intersección entre la **sociología crítica de la infancia** y los sistemas de modelado de sociedades artificiales. Bajo los principios de complejidad, integra funciones lúdicas e ilustrativas en una **traducción epistémica** que permite visualizar y manipular una teoría social compleja: el adultocentrismo.

Entendemos por adultocentrismo no una sumatoria de prácticas individuales aisladas, sino un **sistema de dominio estructural** y un régimen socio-político-cultural que organiza las relaciones sociales, imponiendo la adultez como única etapa de la vida considerada plena y válida, y subalternizando a las niñeces y juventudes (Morales y Magistris, 2018; Morales, 2024).

El dispositivo aborda la invisibilidad de las violencias contra las niñeces mediante la simulación de un ecosistema social dinámico. Permite que niñes, jóvenes y adultes manipulen las variables de su propia opresión o emancipación en un entorno virtual seguro, trascendiendo la mera transmisión de información para habilitar una **experiencia sociológica interactiva**.

> El modelo demuestra que el adultocentrismo es un fenómeno complejo y atravesado por múltiples dimensiones sociales, invitando a los participantes a ensayar escenarios contrafácticos donde la escucha, el reconocimiento y la alteridad permitan imaginar horizontes de convivencia intergeneracional más justos y democráticos.

---

## Marco teórico

La arquitectura del código operacionaliza tres dimensiones teóricas:

### 1. Matriz de dominación y "Sujeto Uno"

Siguiendo a **Segato (2018)** y **Maffía (2016)**, los atributos de poder de los sujetos adultos se asignan según una lógica interseccional. La rigidez y la alineación institucional reflejan cómo el modelo hegemónico de humanidad (blanco, varón, adulto, propietario) ejerce una presión diferencial y agravada sobre las niñeces subalternizadas. El **adultismo** aparece como la praxis que sostiene la estructura adultocéntrica (Morales, 2024).

### 2. Niñofobia y dimensión espacial

Siguiendo los planteos sobre el **"apartheid infantil"** y la segregación de las niñeces en espacios de encierro (la familia y la escuela), el modelo incorpora variables de diseño institucional con las cuales el usuario puede interactuar. La arquitectura urbana y las normativas de convivencia actúan como **barreras físicas y simbólicas** que expulsan a los agentes infantiles de la esfera pública. El algoritmo visualiza la lógica de las *"formas de violencia adultista de intensidad media y baja"* (Morales, 2024) — negación de la palabra, restricción del movimiento — generando patrones emergentes de exclusión y silenciamiento en tiempo real.

### 3. Homeostasis del poder y agencia política

Lejos de victimizar pasivamente a las infancias, la simulación incorpora la capacidad de agencia, resistencia y organización colectiva (*"Niñez en movimiento"*). Sin embargo, ante el empoderamiento juvenil, el sistema adulto reacciona defensivamente — aumentando su control y rigidez para restablecer el orden jerárquico amenazado. Esto permite experimentar virtualmente la dificultad de los procesos de transformación cultural y la necesidad de una **Ternura Revelde**[^1] que dispute el sentido político de la educación y la crianza.

[^1]: Concepto acuñado por el colectivo *La Ternura Revelde* (con "v" de "revelar" y "b" de "rebelarse"). Refiere a una ética política del afecto que busca no solo oponerse a la crueldad del sistema (rebelión), sino también quitar el velo (revelación) a las violencias naturalizadas en los vínculos intergeneracionales.

---

## Arquitectura del modelo

### Población de agentes

| Agente | Cantidad | Atributos clave |
|---|---|---|
| **Adults** (adultos) | 30 | `rigidity`, `gender`, `social-class`, `race`, `niñofobia`, `cultural-bias`, `fear-response`, `protective-control`, `institutional-alignment`, `is-ally`, `apertura-ternura` |
| **Youths** (jóvenes) | 50 | `participation`, `voice`, `marginalized`, `race`, `gender`, `age-group` (niñez/adolescencia), `collective-power`, `voice-suppression`, `design-exclusion`, `autonomy-limitation` |

Aproximadamente el **15%** de los adultos son **aliados antiadultistas** (Ternura Revelde) — comienzan con baja rigidez y alta apertura.

### Zonas espaciales

El mundo (101 × 65 patches) se divide en tres zonas a lo largo del eje horizontal:

| Zona | Coordenadas | Color base |
|---|---|---|
| **Familia** | `pxcor < -20` | Verde profundo |
| **Escuela** | `-20 ≤ pxcor < 20` | Verde medio |
| **Sociedad** | `pxcor ≥ 20` | Verde claro |

Cada zona aplica un multiplicador de exclusión por diseño institucional (escuela 1.30, familia 1.25, sociedad 1.20), reflejando que la familia y la escuela son los principales espacios de adultismo cotidiano (Morales y Martínez Muñoz, 2024).

### Mecánicas principales

- **Interacciones adultistas**: probabilísticas según rigidez, niñofobia, control protector, alineación institucional y diseño excluyente. Penalizan la voz y participación de los jóvenes.
- **Alumnización**: los adultos extremadamente rígidos (rigidez > 0.85) **ignoran** a los jóvenes con voz alta, tratándolos como ruido. Refleja la lógica del *"proyecto de adulto"* y la negación de la agencia presente.
- **Homeostasis del poder**: cuando los jóvenes ganan poder colectivo, los adultos no aliados aumentan su rigidez, niñofobia y miedo. El sistema reacciona para preservarse.
- **Movimientos emancipatorios**: 4 o más jóvenes empoderados cercanos generan eventos colectivos que reducen la rigidez de los adultos en el área.
- **Contagio de Ternura Revelde**: adultos con `apertura-ternura > 0.6` transmiten apertura a sus pares cercanos.
- **Contagio de rigidez**: adultos rígidos no aliados socializan rigidez con otros adultos no aliados — el sistema se reproduce a sí mismo en los vínculos cotidianos.
- **Niñofobia espacial**: cuando supera el 40%, los jóvenes son progresivamente expulsados de la zona "Sociedad" (apartheid infantil).
- **Frases dinámicas**: el dispositivo enuncia frases adultistas (*"Cuando seas grande vas a entender"*) o empoderadoras (*"Tu perspectiva es valiosa"*) según el estado global del sistema.

### Calibración interseccional

Los pesos están calibrados desde la perspectiva decolonial del marco teórico:

| Atributo | Peso | Fuente |
|---|---|---|
| Adulto varón | +0.10 rigidez base | Sujeto Uno (Segato/Maffía) |
| Adulto blanco | +0.10 rigidez base | Sujeto Uno (perspectiva decolonial) |
| Adulto clase alta | +0.10 rigidez base | Sujeto Uno (propietario) |
| Joven mujer | +0.10 prob. adultismo | Morales y Martínez Muñoz (2024) |
| Niñez (5–12 años) | +0.15 prob. adultismo | Vera Manzanares: "<14 los más invisibilizados" |
| Joven marginalizado | +0.20 prob. adultismo | Interseccionalidad |
| Choque racial (joven no blanco / adulto blanco) | +0.15 prob. adultismo | Lógica colonial-racial |
| Marginalización adicional indigenous/afro | 40% prob. extra | Imbricación raza/clase |

---

## Visualización

La paleta está diseñada para **alto contraste sobre fondo verde**, sin overlay opaco que tape a los agentes:

| Agente | Color base |
|---|---|
| Adulto rígido | Rojo carmín saturado, oscurece con alineación institucional |
| Adulto flexible | Grafito azul oscuro |
| Aliado (Ternura Revelde) | Cian eléctrico, intensidad según apertura-ternura |
| Joven (no marginalizado) | Naranja vivo |
| Joven con poder colectivo | Naranja con tinte magenta progresivo |
| Joven marginalizado | Coral oscurecido |

### Halos por evento

Los agentes emiten un flash de color por evento, con **tamaño fijo** (sin agrandar/achicar):

| Evento | Halo |
|---|---|
| Represión (adulto) | Rojo puro |
| Ternura activa (adulto) | Cian eléctrico |
| Empoderamiento (joven) | Dorado |
| Aprendizaje (joven) | Lima brillante |
| Silenciamiento (joven) | Rojo apagado |

### Cuadrícula institucional curvilínea

La cuadrícula que representa el diseño institucional **conserva su estructura en todos los estados**, pero sus líneas se ondulan continuamente según el slider, modulando el brillo del verde de zona (translúcido, no opaco):

| `diseño-institucional-adultocentrico` | Aspecto |
|---|---|
| `1.0` (rígido) | Cuadrícula recta perfecta + frontera dura entre zonas |
| `0.5` (medio) | Mismas líneas, suavemente onduladas |
| `0.0` (flexible) | Cuadrícula muy curvilínea + "plazas amigables" (espacios de encuentro intergeneracional) |

La progresión visual comunica el argumento teórico: el adultocentrismo no "desaparece" cuando cede, se vuelve más blando, más permeable, más curvo.

---

## Estructura del repositorio

```
.
├── README.md                                            Este documento
├── Modelo_Adultocentrismo_V3.4.nlogox                   Versión actual (recomendada)
├── Modelo_Adultocentrismo_V3.3.nlogox                   Versión previa (respaldo)
├── Modelo_Adultocentrismo_V3.2.nlogox                   Versión previa (respaldo)
├── SimularLaOpresion.md                                 Documento conceptual del dispositivo
└── AdultocentrismoQuepiensanchicasychicos_Sintesis.md   Síntesis del libro de referencia
```

---

## Requisitos

- **NetLogo 7.0.0-beta2** o superior — disponible en [https://ccl.northwestern.edu/netlogo/](https://ccl.northwestern.edu/netlogo/).

---

## Cómo ejecutarlo

1. Clonar el repositorio o descargar los archivos.
2. Abrir `Modelo_Adultocentrismo_V3.4.nlogox` en NetLogo 7.
3. Pulsar **Crear el mundo** para inicializar la población.
4. Pulsar **Iniciar** para correr la simulación.
5. Manipular los sliders y observar los cambios en tiempo real.
6. Probar los **escenarios predefinidos** (botones superiores) para reproducir configuraciones canónicas.

---

## Controles de la interfaz

### Sliders

| Slider | Rango | Significado |
|---|---|---|
| `cuanto-nos-controlan` | 0–100 | Nivel de control adultocéntrico de base |
| `nivel-de-problemas-sociales` | 0–50 | Marginalización inicial (interseccional) |
| `nivel-de-cambio-cultural` | 0–1 | Apertura cultural / dinámica decolonial |
| `cantidad-de-problemas` | 0–1 | Intensidad de la crisis social |
| `escuchan-lo-que-pensamos` | 0–1 | Diálogo intergeneracional |
| `diseño-institucional-adultocentrico` | 0–1 | Rigidez del diseño institucional (cuadrícula curva) |

### Monitores

- **% Adultocentrismo** — promedio de rigidez (estructura).
- **% Cuánto nos escuchan** — voz juvenil promedio.
- **Prejuicios culturales** — bias cultural promedio.
- **Movimientos colectivos de lxs chicxs** — contador acumulado.
- **Frases** — enunciados adultistas o empoderadores según el estado del sistema.

### Plots

- **Protagonismo de lxs chicxs** — participación promedio en el tiempo.
- **Empoderamiento** — poder colectivo agregado.
- **Adultismo!** — eventos adultistas por tick.
- **Niñofobia** — nivel global de aversión a niñeces.

---

## Escenarios predefinidos

| Botón | Configuración | Observar |
|---|---|---|
| **Autoritarismo** | Control 85%, diálogo 5%, diseño 80% | Adultos rojizos, jóvenes dispersos, cuadrícula marcada, invasiones de fronteras |
| **Educ. Tradicional** | Diseño institucional 100%, control 70%, marginación 50% | Cuadrícula muy marcada, exclusión por diseño en zona escolar |
| **Crisis Social** | Crisis 80%, diálogo 10%, sin cambio cultural | Escalada de rigidez, niñofobia, reacciones homeostáticas |
| **Transformación** | Diálogo 60%, cambio cultural 80%, diseño 20% | Aliados celestes activos, Ternura Revelde se contagia, cuadrícula curva |
| **Interseccionalidad** | Problemas 50%, control 75%, diseño 90% | Diferencias por raza/clase/género, jóvenes marginalizados más rojizos |

---

## Versionado

| Versión | Cambios principales |
|---|---|
| **V3.2** | Línea base de widgets y composición de la consola. |
| **V3.3** | Niñofobia espacial activa, Ternura Revelde contagiosa, diferenciación niñez/adolescencia, adultos aliados, separación adultismo/adultocentrismo. |
| **V3.4** | Paleta de alto contraste, halos por evento (sin cambio de tamaño), cuadrícula curvilínea translúcida, world reescalado a 4× resolución, pesos teóricos calibrados, contagio de rigidez como reproducción del sistema, género incorporado en jóvenes. |

---

## Referencias bibliográficas

- Maffía, D. (2016). *Contra las dicotomías: feminismo y epistemología crítica*. En C. Korol (Comp.), *Feminismos populares. Pedagogías y políticas*. Buenos Aires: El Colectivo.
- Morales, S. (2024). *Adultocentrismo, adultismo y violencias contra niños y niñas: Una mirada crítica sobre las relaciones de poder entre clases de edad*. Taboo: The Journal of Culture and Education.
- Morales, S. y Martínez Muñoz, M. (2024). *Adultocentrismo: ¿Qué piensan chicas y chicos?* Colección Rosa Sensat, Octaedro.
- Morales, S. y Magistris, G. (2018). *Niñez en movimiento. Del adultocentrismo a la emancipación*. Buenos Aires: Chirimbote.
- Segato, R. (2018). *Contra-pedagogías de la crueldad*. Buenos Aires: Prometeo Libros.
- Vera Manzanares, F. J. (2024). *Prólogo*. En Morales, S. y Martínez Muñoz, M., *Adultocentrismo: ¿Qué piensan chicas y chicos?* Octaedro.
- Wilensky, U. (1999). *NetLogo*. Center for Connected Learning and Computer-Based Modeling, Northwestern University. Evanston, IL.

---

## Autoría

**Mendelewicz Julián**
Equipo de Investigación **"Niñez Plural"** (UBA / CONICET)

Eje temático: *Lenguajes, formatos y dispositivos de experimentación en la Comunicación Pública de la Ciencia.*

---

## Licencia

Este proyecto se distribuye con fines académicos y de divulgación científica. Para usos derivados, contactar al autor.
