# DS-SaludTec

Sistema de diseño para la aplicación de reserva de citas de la clínica SaludTec. Desarrollado en Figma mediante variables, estilos y componentes reutilizables, considerando criterios de consistencia visual y accesibilidad.

## Archivo de Figma

[Ver sistema de diseño DS-SaludTec](https://www.figma.com/design/VEj7OBPEs3Dk2j38kLEXir/DS-Calderon-Eval04?node-id=1-3&t=uCNSLpDngx4FXk4T-1)

## Repositorio

[GitHub — evaluacion04-design-system](https://github.com/cuentaparaestudios453-ops/evaluacion04-design-system)

## Tecnologías y criterios

![Figma](https://img.shields.io/badge/Figma-Design%20System-purple?logo=figma&logoColor=white)
![WCAG](https://img.shields.io/badge/WCAG-2.2%20AA-blue)
![DTCG](https://img.shields.io/badge/DTCG-2025.10-orange)
![Estado](https://img.shields.io/badge/Estado-Completado-success)

- Figma: diseño de interfaces, componentes y variables.
- Design Tokens Format Module 2025.10: organización y exportación de tokens.
- GitHub: control de versiones y documentación.
- WCAG: criterios de accesibilidad para la interfaz.

## Tabla de contenidos

- [Pregunta 1 — Fundamentos](#pregunta-1--fundamentos)
- [Pregunta 2 — Tipografía y Button](#pregunta-2--tipografía-y-button)
- [Pregunta 3 — Input, Card y pantalla](#pregunta-3--input-card-y-pantalla)
- [Pregunta 4 — Documentación y tokens](#pregunta-4--documentación-y-tokens)
- [Jerarquía del sistema](#jerarquía-del-sistema)
- [Bitácora de IA](#bitácora-de-ia)
- [Checklist de verificación](#checklist-de-verificación)
- [Conclusión](#conclusión)

---

## Pregunta 1 — Fundamentos

Se realizó un inventario visual de los elementos de la interfaz y una auditoría de contraste para identificar oportunidades de mejora en la paleta de colores.

Se organizaron los colores en primitivos y tokens semánticos, diferenciando los valores base de su función dentro del sistema.

### Evidencias

Las capturas de esta pregunta se encuentran en la carpeta [`img/p1/`](img/p1/).

---

## Pregunta 2 — Tipografía y Button

Se definió una escala tipográfica y se organizaron los estilos de texto, variables de espaciado y radios.

Se desarrolló el componente Button mediante un component set con tres tipos y cuatro estados, obteniendo doce variantes. También se incorporó la propiedad booleana `Show icon` para controlar la visibilidad del icono sin aumentar el número de variantes.

Se realizó una prueba de comportamiento entre Fixed y Hug contents para comprobar la adaptación del botón a su contenido.

### Evidencias

**Button antes**

![Button antes](img/p2/P2_05_Button_Antes.png)

**Button después**

![Button después](img/p2/P2_05_Button_Despues.png)

Las demás evidencias de la pregunta 2 se encuentran en `img/p2/`.

---

## Pregunta 3 — Input, Card y pantalla

Se desarrolló el componente Input con cinco estados: Default, Focus, Filled, Error y Disabled. Sus propiedades permiten modificar la etiqueta, el placeholder, el texto de ayuda y la visibilidad de elementos opcionales.

El componente Card cuenta con dos distribuciones: Vertical y Horizontal. También permite controlar la visibilidad de la imagen y las acciones mediante propiedades booleanas.

Finalmente, se construyó la pantalla **Reservar cita** para un dispositivo iPhone de 390 × 844 px, utilizando instancias de los componentes del sistema, estilos tipográficos y variables.

Se realizó una prueba de anidación comparando una tarjeta normal con otra desvinculada. La instancia normal recibió el cambio realizado en el componente Button principal, mientras que la tarjeta desvinculada conservó el radio anterior.

### Evidencias

**Estados de Input**

![Input Estados](img/p3/P3_01_Input_Estados.png)

**Propiedades de Input**

![Input Propiedades](img/p3/P3_02_Input_Propiedades.png)

**Variantes de Card**

![Card Layouts](img/p3/P3_03_Card_Layouts.png)

**Propiedades de Card**

![Card Propiedades](img/p3/P3_04_Card_Propiedades.png)

**Pantalla Reservar cita**

![Pantalla Reservar cita](img/p3/P3_05_Pantalla.png)

**Selection colors**

![Selection Colors](img/p3/P3_06_Selection_Colors.png)

**Tabla de documentación de la pantalla**

![Tabla de documentación](img/p3/P3_07_Tabla.png)

**Prueba de anidación**

![Prueba de anidación](img/p3/P3_08_Anidacion.png)

---

## Pregunta 4 — Documentación y tokens

Se documentó el sistema de diseño en las páginas Cover y Componentes de Figma, incluyendo descripciones de uso y descripciones de los componentes principales.

Se organizó la exportación de las colecciones Primitives, Tokens, Spacing y Radius en el archivo `tokens/tokens.json`, siguiendo la especificación Design Tokens Format Module 2025.10.

### Especificación DTCG 2025.10

Se consultó la [especificación oficial Design Tokens Format Module 2025.10](https://www.designtokens.org/TR/2025.10/format/).

| Concepto | Cómo lo define la especificación | Ejemplo del proyecto |
|---|---|---|
| Grupo | Objeto que organiza tokens relacionados y permite estructurarlos jerárquicamente. | `Primitives`, `Tokens`, `Spacing`, `Radius`. |
| `$value` | Propiedad obligatoria que contiene el valor de un token. | Valor hexadecimal estructurado de un color o dimensión. |
| `$type` | Indica el tipo de dato del token. | `color`, `dimension`. |
| `$description` | Propiedad opcional que describe el propósito del token. | `"Color principal de la marca."` |
| Alias | Referencia al valor de otro token mediante una ruta entre llaves. | `{Primitives.color.navy}` |

### Archivo de tokens

El archivo exportado se encuentra en:

[`tokens/tokens.json`](tokens/tokens.json)

Las referencias semánticas conservan la relación con los valores primitivos mediante aliases, evitando duplicar valores.

### Evidencias

Las capturas de documentación y exportación de tokens se encuentran en `img/p4/`.

---

## Jerarquía del sistema

El sistema se organiza desde los valores primitivos hasta la pantalla final. Los componentes utilizan los tokens semánticos y pueden combinarse para construir la interfaz.

```mermaid
flowchart LR
    A["Primitives"] --> B["Tokens semánticos"]
    B --> C["Componentes"]
    C --> D["Pantalla Reservar cita"]
    C --> E["Button"]
    C --> F["Input"]
    C --> G["Card"]
    G --> E
```

La relación Card → Button representa el uso de instancias de Button dentro de las acciones de Card.

---

## Bitácora de IA

| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
|---|---|---|---|---|---|
| 1 | P1 | ChatGPT | Revisar combinaciones de color y proponer mejoras de contraste. | Corrigió | Se verificaron las combinaciones mediante WebAIM y las mediciones realizadas. |
| 2 | P1 | ChatGPT | Organizar los colores en primitivos y tokens semánticos. | Aceptó | Se comprobó en el panel de variables de Figma la separación y relación entre ambos. |
| 3 | P2 | ChatGPT | Utilizar el icono como una variante adicional del Button. | Rechazó | Se comparó el número de combinaciones: 24 con el icono como variante frente a 12 usando Boolean. |
| 4 | P2 | ChatGPT | Configurar Fill container y Hug contents según el comportamiento esperado de los elementos. | Aceptó | Se comprobó el comportamiento modificando los tamaños de los frames y revisando Auto Layout en Figma. |
| 5 | P3 | ChatGPT | Crear estados diferenciados para Input y comunicar el error mediante un mensaje visible. | Aceptó | Se comprobó en Figma que el estado Error mostrara un mensaje y no dependiera únicamente del color. |
| 6 | P3 | ChatGPT | Usar variantes para los layouts de Card y propiedades Boolean para elementos opcionales. | Aceptó | Se verificó en Figma que las variantes cambiaran la distribución y que las propiedades controlaran la visibilidad. |

---

## Checklist de verificación

- [ ] Organizar los colores primitivos y los tokens semánticos.
- [ ] Comprobar las combinaciones de contraste mediante WebAIM.
- [ ] Construir Button con sus tipos, estados y propiedades.
- [ ] Configurar estilos tipográficos, Spacing, Radius y Elevation.
- [ ] Construir Input con sus cinco estados y propiedades.
- [ ] Construir Card con sus dos layouts y propiedades Boolean.
- [ ] Construir la pantalla Reservar cita utilizando instancias, estilos y variables.
- [ ] Documentar el sistema y validar `tokens/tokens.json` según DTCG 2025.10.

---

## Conclusión

Durante el desarrollo de DS-SaludTec tomé decisiones sobre la organización de los valores, la estructura de los componentes y su comportamiento para mantener la consistencia del sistema. Separé los colores primitivos de los tokens semánticos porque cumplen funciones distintas: los primitivos representan valores base y los semánticos indican cómo se utilizan dentro de la interfaz.

También decidí utilizar una propiedad Boolean para mostrar u ocultar el icono del Button, en lugar de crear más variantes. En cambio, utilicé variantes para Card porque las distribuciones vertical y horizontal modifican la estructura del componente. Al configurar Auto Layout, revisé cuándo convenía utilizar Fixed, Fill container o Hug contents y comprobé su comportamiento directamente en Figma.

En Input, trabajé con cinco estados y procuré que el error del DNI se comunicara mediante un mensaje visible, sin depender únicamente del color. Además, realicé una prueba de anidación para comprobar la diferencia entre mantener una instancia vinculada y desvincularla.

La IA fue útil para organizar ideas, proponer estructuras y explicar conceptos, pero no todas sus sugerencias fueron aceptadas. Algunas configuraciones necesitaron correcciones después de comprobar su comportamiento en Figma. Por eso contrasté las recomendaciones con el panel de propiedades, las mediciones de WebAIM y la especificación oficial DTCG. La IA funcionó como apoyo durante el proceso, pero las decisiones finales, las pruebas y la organización del sistema fueron realizadas por mí.
