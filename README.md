# DS-SaludTec

Sistema de diseño para una plataforma de reserva de citas médicas. El proyecto organiza los fundamentos visuales, tokens, componentes reutilizables y una pantalla de prueba para mantener una interfaz consistente y accesible.

## Enlaces

- **Archivo de Figma:** [DS-Calderon-Eval04](https://www.figma.com/design/VEj7OBPEs3Dk2j38kLEXir/DS-Calderon-Eval04?node-id=1-3)
- **Repositorio:** [evaluacion04-design-system](https://github.com/cuentaparaestudios453-ops/evaluacion04-design-system)
- **Especificación DTCG 2025.10:** [Design Tokens Format Module](https://www.designtokens.org/TR/2025.10/format/)

![Figma](https://img.shields.io/badge/Figma-Design%20System-F24E1E?logo=figma&logoColor=white)
![DTCG](https://img.shields.io/badge/DTCG-2025.10-blue)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-yellow)

## Tabla de contenidos

- [Pregunta 1: Fundamentos y accesibilidad](#pregunta-1-fundamentos-y-accesibilidad)
- [Pregunta 2: Componentes y variantes](#pregunta-2-componentes-y-variantes)
- [Pregunta 3: Input, Card y pantalla de prueba](#pregunta-3-input-card-y-pantalla-de-prueba)
- [Pregunta 4: Documentación, tokens y bitácora de IA](#pregunta-4-documentación-tokens-y-bitácora-de-ia)
- [Conclusión](#conclusión)

---

## Pregunta 1: Fundamentos y accesibilidad

En esta parte se definieron los fundamentos del sistema de diseño: paleta de colores, variables primitivas y semánticas, organización de tokens y revisión de contraste. También se realizaron pruebas de escalabilidad para comprobar cómo afectan los cambios de color a los elementos de la interfaz.

### 1.1. Revisión de contraste

Se revisaron combinaciones de colores utilizadas en elementos de la interfaz, como botones, enlaces, títulos, bordes y estados. Las capturas muestran las comprobaciones realizadas.

**Evidencias de contraste**

![Contraste: reservar](img/p1/contraste-01-reservar.PNG)

![Contraste: confirmar](img/p1/contraste-02-confirmar.PNG)

![Contraste: cancelar](img/p1/contraste-03-cancelar.PNG)

![Contraste: disponible](img/p1/contraste-04-disponible.PNG)

![Contraste: ayuda](img/p1/contraste-05-ayuda.PNG)

![Contraste: enlace](img/p1/contraste-06-enlace.PNG)

![Contraste: títulos](img/p1/contraste-07-titulos.PNG)

![Contraste: bordes](img/p1/contraste-08-bordes.PNG)

### 1.2. Paleta y revisión con IA

Se evaluaron propuestas de color y se revisaron antes de incorporarlas al sistema. Las decisiones finales se contrastaron con las pruebas de accesibilidad.

![Propuesta de paleta 1](img/p1/p1-ia-paleta-01.PNG)

![Propuesta de paleta 2](img/p1/p1-ia-paleta-02.PNG)

![Propuesta de paleta 3](img/p1/p1-ia-paleta-03.PNG)

![Propuesta de paleta 4](img/p1/p1-ia-paleta-04.PNG)

![Propuesta de paleta 5](img/p1/p1-ia-paleta-05.PNG)

![Propuesta de paleta 6](img/p1/p1-ia-paleta-06.PNG)

![Propuesta de paleta 7](img/p1/p1-ia-paleta-07.PNG)

![Propuesta de paleta 8](img/p1/p1-ia-paleta-08.PNG)

### 1.3. Primitivas y tokens

Se organizaron los colores en variables primitivas y tokens semánticos para separar los valores base de su función dentro de la interfaz.

![Primitives 1](img/p1/p1-primitives1.PNG)

![Primitives 2](img/p1/p1-primitives2.PNG)

![Primitives 3](img/p1/p1-primitives3.PNG)

![Tokens 1](img/p1/p1-tokens1.PNG)

![Tokens 2](img/p1/p1-tokens2.PNG)

![Mapa de alias](img/p1/p1-mapa-alias.PNG)

![Inventario de elementos](img/p1/p1-inventario.png)

### 1.4. Ajustes de accesibilidad y escalabilidad

Se registraron los ajustes realizados a la paleta y las pruebas de cambio y restauración para revisar cómo se comportan los elementos cuando se modifican los valores.

![Paleta accesible 1](img/p1/p1-paleta-accesible-01.PNG)

![Paleta accesible 2](img/p1/p1-paleta-accesible-02.PNG)

![Paleta accesible 3](img/p1/p1-paleta-accesible-03.PNG)

![Paleta accesible 4](img/p1/p1-paleta-accesible-04.PNG)

![Paleta accesible 5](img/p1/p1-paleta-accesible-05.PNG)

![Escalabilidad: cambio 1](img/p1/p1-escalabilidad-cambio1.PNG)

![Escalabilidad: cambio 2](img/p1/p1-escalabilidad-cambio2.PNG)

![Escalabilidad: contraste](img/p1/p1-escalabilidad-contraste.PNG)

![Escalabilidad: restauración 1](img/p1/p1-escalabilidad-restaurado1.PNG)

![Escalabilidad: restauración 2](img/p1/p1-escalabilidad-restaurado2.PNG)

---

## Pregunta 2: Componentes y variantes

Se trabajó el componente Button mediante propiedades y variantes para reutilizarlo en diferentes situaciones de la interfaz. Se revisaron sus estados y la organización de sus propiedades.

Se decidió manejar la presencia del ícono mediante una propiedad booleana, ya que su aparición u ocultamiento no necesita crear otra variante de tipo y estado.

### Evidencia: Button antes y después

![Button antes](img/p2/P2_05_Button_Antes.PNG)

![Button después](img/p2/P2_05_Button_Despues.PNG)

---

## Pregunta 3: Input, Card y pantalla de prueba

Se desarrollaron los componentes Input y Card, y se utilizaron sus instancias en la pantalla **Reservar cita**, diseñada para un tamaño de iPhone de 390 × 844 px.

### 3.1. Componente Input

El componente Input contempla cinco estados: Default, Focus, Filled, Error y Disabled. También incluye propiedades para configurar textos y mostrar u ocultar elementos opcionales.

En el estado Error se muestra un mensaje que explica el problema, de modo que la validación no dependa únicamente del color.

![Estados del Input](img/p3/P3_01_Input_Estados.PNG)

![Propiedades del Input](img/p3/P3_02_Input_Propiedades.PNG)

### 3.2. Componente Card

Se configuraron dos distribuciones para Card: Vertical y Horizontal. Las propiedades booleanas permiten controlar la visibilidad de elementos opcionales, como la imagen y las acciones.

![Layouts y propiedades de Card](img/p3/P3_03_Card%20Layouts%20yPropiedades.PNG)

### 3.3. Pantalla Reservar cita

La pantalla integra instancias de Input, Card y Button. Se utilizaron estilos de texto, variables y propiedades de Auto Layout para organizar el contenido y mantener una distribución adaptable.

![Pantalla Reservar cita](img/p3/P3_04_Pantalla.PNG)

### 3.4. Tabla de componentes y tokens

La tabla documenta los componentes utilizados en la pantalla y los tokens aplicados.

![Tabla de componentes](img/p3/P3_05_Tabla.PNG)

### 3.5. Selection colors

Se revisaron los colores utilizados en la selección de elementos de la pantalla para comprobar su relación con las variables del sistema.

![Selection colors](img/p3/P3_06_Selection_Colors.PNG)

### 3.6. Prueba de anidación y vinculación

Se realizó una prueba para observar cómo se propagan los cambios del componente principal hacia las instancias anidadas. Se comparó una instancia vinculada con otra desvinculada.

En la instancia vinculada, el cambio del componente principal se refleja en el elemento anidado. En la instancia desvinculada, el elemento conserva su configuración independiente.

**Instancia desvinculada**

![Prueba de anidación desvinculada](img/p3/P3_08_Anidacion-12-estadesvinculada.PNG)

**Instancia vinculada**

![Prueba de anidación vinculada](img/p3/P3_08_Anidacion-12-estavinculada.PNG)

---

## Pregunta 4: Documentación, tokens y bitácora de IA

### 4.1. Documentación del sistema

La documentación del sistema se organiza en las páginas `Cover` y `Componentes` de Figma. Incluye la identificación del sistema, la descripción de los componentes y sus indicaciones de uso.

### 4.2. Especificación Design Tokens Format Module 2025.10

La especificación del Design Tokens Community Group define un formato para intercambiar tokens entre herramientas. Estos son los conceptos utilizados en el archivo de tokens:

| Concepto | Cómo lo define la especificación | Ejemplo del sistema |
|---|---|---|
| Group | Agrupa tokens relacionados y organiza su estructura jerárquica. No determina por sí solo el tipo o propósito del token. | `Primitives`, `Tokens`, `Spacing` y `Radius`. |
| `$value` | Propiedad que contiene el valor del token. Un objeto que contiene `$value` se identifica como un token. | El valor hexadecimal de un color o el valor numérico de un espaciado. |
| `$type` | Indica el tipo de dato del token, como `color` o `dimension`. También puede heredarse de un grupo. | `color` para colores y `dimension` para medidas. |
| `$description` | Propiedad opcional que contiene una descripción en texto del propósito del token. | Descripción de un color semántico o de un espaciado. |
| Alias | Referencia al valor de otro token, evitando repetir valores y permitiendo expresar relaciones semánticas. | `color/action/primary` como referencia al color primitivo correspondiente. |

**Fuente consultada:** [Design Tokens Format Module 2025.10 — especificación oficial](https://www.designtokens.org/TR/2025.10/format/).

### 4.3. Archivo JSON

El archivo de tokens se encuentra en:

`tokens/tokens.json`

Debe contener las colecciones exportadas de Figma: `Primitives`, `Tokens`, `Spacing` y `Radius`, utilizando la estructura DTCG. Los tokens semánticos deben conservar sus referencias a los tokens primitivos mediante alias, en lugar de duplicar sus valores.

### 4.4. Jerarquía del sistema

El flujo muestra cómo los valores primitivos se utilizan para construir tokens semánticos, que luego se aplican a los componentes y finalmente a la pantalla.

```mermaid
flowchart LR
    A[Primitives] --> B[Tokens semánticos]
    B --> C[Components]
    C --> D[Reservar cita]
    C --> E[Button]
    C --> F[Input]
    C --> G[Card]
    G --> E
    E --> D
    F --> D
    G --> D
```

### 4.5. Bitácora de uso de IA

| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
|---|---|---|---|---|---|
| 1 | P1 | ChatGPT | Revisar las combinaciones de colores y su contraste. | Corrigió | Se contrastaron las combinaciones con las mediciones realizadas en la herramienta de accesibilidad. |
| 2 | P1 | ChatGPT | Separar los colores base de los tokens semánticos. | Aceptó | Se verificó la organización de las variables en el panel de Figma. |
| 3 | P2 | ChatGPT | Crear variantes adicionales para controlar la presencia del ícono del Button. | Rechazó | Se comparó la cantidad de combinaciones y se comprobó que una propiedad booleana resolvía esa necesidad sin multiplicar variantes. |
| 4 | P2 | ChatGPT | Utilizar Fill container y Hug contents según el espacio que necesita cada elemento. | Aceptó | Se verificó el comportamiento del Auto Layout en el panel de Figma. |
| 5 | P3 | ChatGPT | Diferenciar los estados del Input y mostrar un mensaje visible para el error. | Aceptó | Se comprobó en Figma que el estado Error presenta un mensaje y no depende solamente del color. |
| 6 | P3 | ChatGPT | Utilizar variantes para las distribuciones de Card y propiedades booleanas para elementos opcionales. | Aceptó | Se revisaron las variantes y propiedades del componente en Figma y se comprobó su comportamiento en las instancias. |

### 4.6. Lista de verificación

- [ ] Documentación de las páginas Cover y Componentes.
- [ ] Descripciones de uso para los componentes.
- [ ] Tabla de conceptos de la especificación DTCG 2025.10.
- [ ] Archivo `tokens/tokens.json` con las cuatro colecciones.
- [ ] Aliases semánticos conservados en el JSON.
- [ ] README con capturas, enlaces, tabla de contenidos y diagrama Mermaid.
- [ ] Bitácora de IA con al menos seis entradas.
- [ ] Historial de al menos seis commits descriptivos.

---

## Conclusión

Durante el desarrollo de DS-SaludTec se organizaron los fundamentos del sistema de diseño y se construyeron componentes reutilizables para una pantalla de reserva de citas médicas. Una de las decisiones principales fue separar los colores primitivos de los tokens semánticos, porque así los valores base pueden mantenerse organizados y los elementos de la interfaz pueden utilizar nombres relacionados con su función. También se decidió manejar la presencia del ícono del Button mediante una propiedad booleana, mientras que las distribuciones de Card se trabajaron como variantes porque modifican la estructura del componente.

En los componentes se utilizaron propiedades para controlar textos y elementos opcionales, evitando crear variantes innecesarias. Además, se mantuvieron las instancias vinculadas al componente principal para aprovechar los cambios globales. La prueba de anidación permitió comparar este comportamiento con una instancia desvinculada y observar la diferencia.

La IA sirvió como apoyo para revisar propuestas, organizar ideas y resolver dudas sobre las propiedades y el Auto Layout. Sin embargo, sus sugerencias no se aplicaron automáticamente: algunas se corrigieron o rechazaron después de revisar el comportamiento en Figma y contrastar la información con herramientas y documentación. Finalmente, el sistema reúne fundamentos visuales, componentes y una pantalla de prueba que pueden seguir ampliándose sin perder consistencia.
