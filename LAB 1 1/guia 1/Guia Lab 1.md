
---

## curso: Introducción a las Ciencias de la Computación sesion: L1 · Sesión 1 · Recibir fecha: 2026-11-19 equipo: primiparos

# L1 · Primer contacto — Mensaje de Arecibo

## Momento 1 — Predicciones (hechas en papel)

- **P1** 

![[Pasted image 20261122161707.png]]

- **P2** (¿cómo mandar un dibujo con bits? ¿qué adivina el receptor?):
    
    Representaría el dibujo mediante una cuadrícula de ceros y unos. Cada bit representaría un color, y la persona que lo reciba tendría que descubrir las filas, las columnas y el significado de cada bit.
    
- **P3** (¿de cuántas maneras acomodar 1679 cuadritos?):
    
    1×1679 y 23×73. Hay dos formas posibles; en total 4 contando sus respectivas rotaciones.
    

## Conocer el dato

- ¿Cuántos caracteres tiene `bits`? 1679
    
- ¿Qué caracteres distintos aparecen? `"0"` y `"1"`
    
- Unos / ceros: 397 y 1282
    
- ¿Patrón a simple vista? No, a simple vista no existe ningún patrón.
    
- Diferencia entre el carácter `'1'` y el bit 1:
    
    El bit 1 es la unidad mínima de información. El carácter "1" es un símbolo de texto que el computador guarda con la convención ASCII (49 = 00110001, 8 bits); por eso 1679 bits ocupan 13 432 bits en el disco (1679 × 8 = 13 432).
    

## La pregunta de fondo

¿Por qué 1679 es el producto de dos primos?

Porque con un producto de dos primos es más fácil concluir el ancho del mensaje: solo se puede descomponer de dos formas, más la división por 1, que no tendría sentido (una sola fila gigante).

¿Qué pasaría con 1680?

Como se puede acomodar de 40 maneras, sería mucho más difícil de descifrar: habría que probar muchas formas y no sabríamos cuál es la correcta.

## Lo que descifré

- **Primera sección** (filas 0 a 3): números del 1 al 10, dirección de lectura de arriba hacia abajo, porque al invertir con `[::-1]` los números dejan de seguir el conteo 1, 2, 3… La fila 3 es una marca que dice "aquí hay un número". El 8, el 9 y el 10 ocupan dos columnas porque con 3 bits solo se llega hasta 7.
- **Segunda sección** (filas 5 a 8, columnas 9 a 13): números 1, 6, 7, 8 y 15, que corresponden a H, C, N, O y P (hidrógeno, carbono, nitrógeno, oxígeno y fósforo). Son los elementos del **ADN**, la molécula de la vida.

## Inventario

|Filas|Qué creemos que dice|¿Código o adivinado?|¿Cómo lo comprobaríamos?|
|---|---|---|---|
|0–3|Números del 1 al 10|Código|Que `leer_numero` dé 1, 2, …, 10 en orden|
|4–9|Números atómicos 1, 6, 7, 8, 15|Código|Buscarlos en `TABLA_PERIODICA`|
|10–30|Fórmulas de las piezas del ADN|Adivinado|Leer cada caja como conteo de átomos de H, C, N, O, P|
|25–46|Doble hélice del ADN|Adivinado|Ver la forma; la barra central sería un número binario|
|45–55|Ser humano, estatura y población|Adivinado|Leer la línea y el número como binario|
|55–60|Sistema solar|Adivinado|Contar el Sol y 9 cuerpos|
|60–73|Radiotelescopio de Arecibo|Adivinado|La fila de abajo trae su diámetro en binario|

## Momento 3 — Convenciones

|Convención del emisor|¿Deducir o adivinar?|¿Por qué?|
|---|---|---|
|Los bits forman un rectángulo|Deducir|1679 = 23 × 73: solo hay dos formas razonables y una se ve como ruido|
|Orden de lectura (izquierda a derecha, arriba a abajo)|Adivinar|Es una costumbre cultural|
|1 = punto lleno, 0 = vacío|Adivinar|Podría ser al revés|
|Los números están en base 2|Deducir|El conteo 1, 2, 3… se enseña solo al inicio|
|Una marca indica "aquí hay un número"|Deducir|El mismo patrón se repite bajo cada número|
|Un dibujo representa un objeto|Adivinar|Exige asociar formas con cosas|
|Números atómicos = elementos|Adivinar|Requiere saber química|
|Plutón es planeta (1974)|Adivinar|Es una convención de una época|
|Unidades de medida (estatura, diámetro)|Adivinar|El mensaje no dice qué unidad usa|

**Confrontación (P1, P2, P3 vs. lo encontrado):**

En P2 predije que el dibujo sería una cuadrícula de ceros y unos y que el receptor tendría que descubrir filas, columnas y el significado de cada bit; coincidió, pero subestimé cuánto se adivina: el significado casi nunca se deduce. En P3 predije dos formas posibles (23×73 y 1×1679), 4 contando rotaciones; al dibujar vi que 23 columnas da la imagen y 73 columnas es ruido, así que el producto de dos primos sí ayudó. En P1 ⚠️ completar con tus 3 ideas y decir si funcionaron. La diferencia la atribuyo a que yo pensaba en el dato como números y no como convenciones.

**Representar es...**

Representar es elegir una convención para que unos símbolos signifiquen algo; esa convención hay que conocerla o adivinarla, y por eso el mismo mensaje puede ser ruido o un dibujo.

## Después de la revelación

1. ¿Qué podría descifrarse sin química? ¿Y sin saber lo de Plutón?
    
    Sin química se puede descifrar el rectángulo, los números del 1 al 10 y el dibujo del humano. Sin saber lo de Plutón se contarían mal los cuerpos del sistema solar.
    
2. La cabeza (1 bit) y la barra del ADN: ¿casualidad o mensaje? ¿Cómo lo sabrías?
    
    Con un solo mensaje no se puede saber si es casualidad o mensaje; se sabría si otros mensajes del mismo emisor repitieran la idea de unir cosas con una barra.
    
3. ¿Qué cambiarías si tú lo diseñaras?
    
    Pondría al inicio una cabecera que enseñe las convenciones (conteo, marca, base 2), repetiría el mensaje para detectar errores y separaría mejor las secciones.



