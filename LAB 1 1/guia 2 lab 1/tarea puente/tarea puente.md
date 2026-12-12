
# L1 · Tarea puente


## Parte A · No me creas: reproducirlo

### Cifras de control
- Unos (README):
- SHA-256 (README):
- Unos (mi copia):
- SHA-256 (mi copia):
- ¿Idénticos? sí 
- Si no cuadró, la diferencia que encontré:

> [!tip] Pista
> Copia las cifras del README de `introduccion_cc` tal cual, sin retocarlas. Si no coinciden, compara longitud, unos y ceros antes de culpar al programa.

### Reflexión (5 líneas)
¿Por qué comparar dos huellas de 64 caracteres es una forma confiable de saber que dos archivos de 1 679 caracteres son idénticos? ¿Qué tendría que pasar para que dos mensajes distintos tuvieran la misma huella?

>

> [!tip] Pista
> Piensa en cuántas huellas posibles hay (64 caracteres hexadecimales = 256 bits) frente a cuántos mensajes tocaría probar. Y recuerda lo que pasa con la huella si cambia un solo bit.

## Parte B · Dos maneras de cambiar de base

### Contratos
| Función               | Recibe | Devuelve | Caso base / idea |
| --------------------- | ------ | -------- | ---------------- |
| `a_base_ciclo(n, b)`  |        |          |                  |
| `a_base_rec(n, b)`    |        |          |                  |
| `de_base(digitos, b)` |        |          |                  |

> [!tip] Pista
> Compara con la recursión de la suma de cifras, M(n) = M(n div 10) + n mod 10. Aquí cambias 10 por `b` y, en vez de sumar, pones los dígitos en fila. Pregúntate: ¿cuál es el caso base y por qué la llamada se achica? ¿Qué pasa con `n = 0`? (el contrato dice que debe devolver `[0]`).

### Tabla de seguimiento de `a_base_rec(1974, 6)`
| llamada | n | n // 6 | n % 6 | devuelve |
|---|---|---|---|---|
| 1 | 1974 | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

**La pila:** ¿qué queda esperando en cada llamada?

> [!tip] Pista
> Hazla en papel y súbele la foto. El resultado final lo conoces porque las pruebas dicen que debe dar `[1, 3, 0, 5, 0]`. Úsalo para verificar tu tabla, no para llenarla.

### ¿Cuál de las dos prefiero y por qué? (3 líneas)

>

### Estado de las pruebas
- [ ] `a_base_ciclo` pasa
- [ ] `a_base_rec` pasa
- [ ] `de_base` pasa
- [ ] Coinciden en los 1000 casos al azar

## Parte C · Nuestra especie

- **Base asignada:** 
- **Nombre de la especie:** 

### Secciones elegidas (3 o 4)
| # | Sección | ¿Qué dice? | ¿Cómo lo vamos a codificar? |
|---|---|---|---|
| 1 | **Contar** (obligatoria) | 1, 2, 3, … en nuestra base | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

> [!tip] Pista
> En el conteo debe verse el momento en que aparece el "10". Cuenta al menos hasta un poco más allá de tu base. Para las otras secciones piensa en lo que ya vimos: ¿quiénes son, dónde viven, qué les importa? Manizales a 2 150 m, el café, el número de estudiantes del curso...

### Contrato de lectura (nuestra predicción para la Sesión 2)
> [!danger] Secreto
> No se lo muestren a nadie. Es lo que luego se compara con lo que la otra especie sí dedujo.

1. 
2. 
3. 
4. 
5. 

> [!tip] Pista
> Escríbelo como los pasos que el receptor tendría que **deducir**, en orden. Ejemplo de arranque: "1. Darse cuenta de que el mensaje es un rectángulo de tantas columnas". Luego pregúntate: ¿cómo descubre la base? ¿cómo sabe qué dice cada sección?

## Cierre
- [ ] Reiniciar y ejecutar todo, sin errores
- [ ] Copia guardada en el repo `intro-cc` (cada integrante)
- [ ] Foto de la tabla de seguimiento subida