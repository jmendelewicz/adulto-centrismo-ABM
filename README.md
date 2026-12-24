<div align="center">

# Simular la opresión, visualizar la agencia

**Un modelo basado en agentes sobre el adultocentrismo y las tensiones de poder entre generaciones**

<img src="preview.jpg" alt="Interfaz del modelo en NetLogo: tres zonas (familia, escuela, sociedad) con agentes adultos y jóvenes, sliders a la izquierda y gráficos de protagonismo, adultismo, niñofobia y empoderamiento a la derecha" width="900">

<br>

<a href="https://www.uba.ar"><img src="docs/assets/uba.png" alt="Universidad de Buenos Aires" width="84"></a>

[![Equipo Niñez Plural](https://img.shields.io/badge/Equipo_Ni%C3%B1ez_Plural-ICA_·_FFyL_·_UBA-1B4F72?style=for-the-badge)](https://antropologia.filo.uba.ar)

![NetLogo](https://img.shields.io/badge/NetLogo-7-6A1B9A?style=flat-square)
![ABM](https://img.shields.io/badge/modelo-basado_en_agentes-2E7D32?style=flat-square)
![Ciencias sociales](https://img.shields.io/badge/sociolog%C3%ADa_de_la_infancia-niñeces-E65100?style=flat-square)

[**Abrir el modelo**](Modelo_Adultocentrismo_V3.4.nlogox) · [**Documento conceptual**](SimularLaOpresion.md) · [**Síntesis del libro de referencia**](AdultocentrismoQuepiensanchicasychicos_Sintesis.md)

</div>

---

## La pregunta

El adultocentrismo no es una suma de malos tratos sueltos. Es un sistema que pone a la adultez como la única etapa plena de la vida y deja a niñas, niños y jóvenes en un lugar subordinado (Morales y Magistris, 2018; Morales, 2024). El problema es que un sistema así cuesta verlo, porque se reparte en miles de gestos cotidianos que nadie registra como violencia.

Este dispositivo intenta hacerlo visible. Es un laboratorio virtual en NetLogo donde chicos, jóvenes y adultos pueden mover las perillas de su propia opresión o emancipación y ver qué pasa. La idea no es transmitir información sino habilitar una experiencia sociológica que se pueda tocar.

## Qué muestra

El modelo traduce tres ideas de la teoría a reglas que siguen los agentes.

1. **El adultocentrismo se cruza con otras jerarquías.** La rigidez de cada adulto depende de su género, su clase y su raza, siguiendo la figura del "Sujeto Uno" (Segato, 2018; Maffía, 2016). Las niñeces marginalizadas reciben una presión mayor.
2. **El espacio también excluye.** El mundo se divide en familia, escuela y sociedad. Cuando la niñofobia pasa del 40 %, los jóvenes empiezan a ser expulsados de la zona pública, una versión simulada del "apartheid infantil".
3. **El poder se defiende.** Los jóvenes se organizan y ganan voz, pero cuando eso pasa los adultos que no son aliados se vuelven más rígidos para restablecer el orden. Cambiar la cultura cuesta, y el modelo deja sentir esa resistencia.

Lo que aparece en pantalla no está programado de antemano. Surge de muchas interacciones chicas entre agentes con reglas simples.

## Cómo usarlo

1. Instalar [NetLogo 7](https://ccl.northwestern.edu/netlogo/) (7.0.0-beta2 o superior).
2. Abrir `Modelo_Adultocentrismo_V3.4.nlogox`.
3. Tocar **Crear el mundo** y después **Iniciar**.
4. Mover los sliders y mirar cómo cambia el sistema en tiempo real, o probar uno de los escenarios armados.

| Escenario | Qué configura | Qué mirar |
|---|---|---|
| Autoritarismo | Control 85 %, diálogo 5 %, diseño 80 % | Adultos rojizos, jóvenes dispersos, cuadrícula marcada |
| Educación tradicional | Diseño institucional 100 %, control 70 %, marginación 50 % | Exclusión por diseño en la zona escolar |
| Crisis social | Crisis 80 %, diálogo 10 %, sin cambio cultural | La rigidez y la niñofobia escalan |
| Transformación | Diálogo 60 %, cambio cultural 80 %, diseño 20 % | Los aliados contagian apertura y la cuadrícula se curva |
| Interseccionalidad | Problemas 50 %, control 75 %, diseño 90 % | Diferencias por raza, clase y género |

## Cómo funciona por dentro

<details>
<summary><b>Agentes y zonas</b></summary>

<br>

| Agente | Cantidad | Atributos principales |
|---|---|---|
| Adultos | 30 | rigidez, género, clase, raza, niñofobia, sesgo cultural, control protector, alineación institucional, aliado, apertura |
| Jóvenes | 50 | participación, voz, marginalización, raza, género, grupo de edad, poder colectivo |

Cerca del 15 % de los adultos son aliados antiadultistas. Empiezan con poca rigidez y mucha apertura.

El mundo (101 × 65 parcelas) se divide en tres zonas. Cada una aplica un multiplicador de exclusión por diseño institucional, porque la familia y la escuela son los lugares donde más ocurre el adultismo cotidiano (Morales y Martínez Muñoz, 2024).

| Zona | Dónde | Multiplicador |
|---|---|---|
| Familia | `pxcor < -20` | 1,25 |
| Escuela | `-20 ≤ pxcor < 20` | 1,30 |
| Sociedad | `pxcor ≥ 20` | 1,20 |

</details>

<details>
<summary><b>Mecánicas</b></summary>

<br>

- **Interacciones adultistas.** Dependen de la rigidez, la niñofobia, el control y el diseño excluyente, y le quitan voz y participación a los jóvenes.
- **Alumnización.** Los adultos muy rígidos (rigidez mayor a 0,85) ignoran a los jóvenes que más hablan, como si fueran ruido.
- **Homeostasis del poder.** Cuando los jóvenes ganan poder colectivo, los adultos no aliados suben su rigidez, su niñofobia y su miedo.
- **Movimientos colectivos.** Cuatro o más jóvenes empoderados juntos bajan la rigidez de los adultos de alrededor.
- **Contagio de la "Ternura Revelde".** Los adultos con apertura mayor a 0,6 la transmiten a sus pares cercanos. El nombre viene del colectivo La Ternura Revelde, con "v" de revelar y "b" de rebelarse.
- **Contagio de rigidez.** Los adultos rígidos se la pasan a otros adultos no aliados. Así el sistema se reproduce en los vínculos de todos los días.
- **Frases.** El modelo muestra frases adultistas ("Cuando seas grande vas a entender") o de reconocimiento ("Tu perspectiva es valiosa") según cómo esté el sistema.

</details>

<details>
<summary><b>Pesos de la calibración</b></summary>

<br>

| Atributo | Efecto | De dónde sale |
|---|---|---|
| Adulto varón, blanco o de clase alta | +0,10 de rigidez base cada uno | "Sujeto Uno" (Segato, Maffía) |
| Joven mujer | +0,10 de probabilidad de adultismo | Morales y Martínez Muñoz (2024) |
| Niñez de 5 a 12 años | +0,15 | Vera Manzanares (2024) |
| Joven marginalizado | +0,20 | Interseccionalidad |
| Joven no blanco frente a adulto blanco | +0,15 | Lógica colonial y racial |
| Joven indígena o afro | 40 % más de probabilidad de marginalización | Imbricación de raza y clase |

</details>

<details>
<summary><b>Controles y gráficos</b></summary>

<br>

| Slider | Rango | Qué controla |
|---|---|---|
| `cuanto-nos-controlan` | 0–100 | Control adultocéntrico de base |
| `nivel-de-problemas-sociales` | 0–50 | Marginalización inicial |
| `nivel-de-cambio-cultural` | 0–1 | Apertura cultural |
| `cantidad-de-problemas` | 0–1 | Intensidad de la crisis social |
| `escuchan-lo-que-pensamos` | 0–1 | Diálogo entre generaciones |
| `diseño-institucional-adultocentrico` | 0–1 | Rigidez del diseño institucional |

Los monitores muestran el porcentaje de adultocentrismo, cuánto se escucha a los jóvenes, los prejuicios culturales y los movimientos colectivos acumulados. Los gráficos siguen en el tiempo el protagonismo de los chicos, el empoderamiento, los eventos adultistas y la niñofobia.

La cuadrícula del fondo representa el diseño institucional. Con el slider en 1 es recta y marca fronteras duras entre zonas. A medida que baja, las líneas se ondulan y aparecen plazas de encuentro. El adultocentrismo no desaparece cuando cede, se vuelve más blando y más permeable.

</details>

## Versiones

| Versión | Qué cambió |
|---|---|
| V3.2 | Primera versión de la interfaz |
| V3.3 | Niñofobia espacial, contagio de la Ternura Revelde, niñez y adolescencia por separado, adultos aliados |
| **V3.4** | Paleta de alto contraste, halos por evento, cuadrícula curva, mundo con 4 veces más resolución, pesos calibrados con la teoría, contagio de rigidez y género en los jóvenes |

## Estructura

```
├── Modelo_Adultocentrismo_V3.4.nlogox                   versión actual
├── Modelo_Adultocentrismo_V3.3.nlogox                   versión anterior
├── Modelo_Adultocentrismo_V3.2.nlogox                   versión anterior
├── SimularLaOpresion.md                                 documento conceptual
├── AdultocentrismoQuepiensanchicasychicos_Sintesis.md   síntesis del libro de referencia
└── preview.jpg                                          captura de la interfaz
```

## Referencias

- Maffía, D. (2016). Contra las dicotomías: feminismo y epistemología crítica. En C. Korol (comp.), *Feminismos populares. Pedagogías y políticas*. El Colectivo.
- Morales, S. (2024). Adultocentrismo, adultismo y violencias contra niños y niñas. *Taboo: The Journal of Culture and Education*.
- Morales, S. y Magistris, G. (2018). *Niñez en movimiento. Del adultocentrismo a la emancipación*. Chirimbote.
- Morales, S. y Martínez Muñoz, M. (2024). *Adultocentrismo: ¿Qué piensan chicas y chicos?* Octaedro.
- Segato, R. (2018). *Contra-pedagogías de la crueldad*. Prometeo.
- Vera Manzanares, F. J. (2024). Prólogo. En Morales y Martínez Muñoz, *Adultocentrismo: ¿Qué piensan chicas y chicos?* Octaedro.
- Wilensky, U. (1999). *NetLogo*. Center for Connected Learning and Computer-Based Modeling, Northwestern University.

## Autoría

Julián Mendelewicz. Desarrollado en el equipo de investigación Niñez Plural (Instituto de Ciencias Antropológicas, Facultad de Filosofía y Letras, UBA / CONICET), en el eje de lenguajes, formatos y dispositivos de experimentación en la comunicación científica.

Se distribuye con fines académicos y de divulgación científica.
