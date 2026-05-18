Examen Parcial Versión A - CC232: Algoritmos y Estructura de Datos


### RESPUESTAS PREGUNTA 1

a) [0.5 pts] Separe qué parte de la descripción pertenece al ADT y qué parte pertenece a la implementación. Justifique con al menos dos ejemplos.

**ADT (especificación observable):**
- La firma de las operaciones: size(), get(i), set(i,x), add(i,x), remove(i)
- El comportamiento semántico: acceso indexado, inserción y eliminación posicional
- Las precondiciones sobre rangos válidos (0 ≤ i < size(), 0 ≤ i ≤ size())
- La forma en que una secuencia se comporta lógicamente

**IMPLEMENTACIÓN (detalles internos):**
- "arreglo dinámico contiguo" vs "lista doblemente enlazada"
- "capacidad, redimensionamiento y desplazamientos"
- "nodo centinela dummy"
- "búsqueda desde el extremo más cercano"

**Ejemplos:**
1. El usuario no sabe si hay nodos centinelas. Solo sabe que get(0) devuelve el primer elemento (ADT).
2. El hecho de que add(i,x) necesite desplazar elementos O(n) es un detalle de costo, no afecta el comportamiento observable: la secuencia sigue siendo [x] + [valores_anteriores_de_i_en_adelante] + [resto].



b) [0.8 pts] Complete una tabla de costos asintóticos para get, set, add(i, x) y remove(i) en I y II. Debe distinguir peor caso y, cuando aplique, costo amortizado.

| Operación | Implementación I (Arreglo Dinámico) | Implementación II (Lista Doblemente Enlazada) |
|-----------|--------------------------------------|-----------------------------------------------|
| **get(i)** | O(1) | O(1 + min(i, n-i)) |
| **set(i,x)** | O(1) | O(1 + min(i, n-i)) |
| **add(i,x)** | O(n) peor caso; O(1) amortizado si es pushBack | O(1 + min(i, n-i)) para localizar + O(1) inserción |
| **remove(i)** | O(n) peor caso | O(1 + min(i, n-i)) para localizar + O(1) eliminación |



c) [0.7 pts] Indique un invariante de representación para cada implementación y explique cómo una operación podría romperlo.

**Arreglo Dinámico:**
- **Invariante:** `0 ≤ _size ≤ _capacity` y todos los elementos en posiciones [0, _size) son válidos; posiciones [_size, _capacity) son no inicializadas.
- **Rotura:** Si en `add(i,x)` olvidamos incrementar _size después de insertar, el invariante se rompe: el nuevo elemento no se cuenta.

**Lista Doblemente Enlazada:**
- **Invariante:** El nodo dummy es accesible desde head y tail; toda la secuencia lógica se encuentra en nodos entre dummy.next y dummy (circularmente); cada nodo no-dummy tiene prev y next válidos.
- **Rotura:** Si en `remove(i)` olvidamos actualizar los punteros prev/next del nodo anterior/siguiente, la lista se desconecta parcialmente.



d) [0.6 pts] Para una carga de trabajo con 90 % de get/set aleatorios y 10 % de inserciones al inicio, elija una implementación y justifique técnicamente.

**Lista Doblemente Enlazada**

- El 90% de operaciones (get/set) tiene costo O(n/2) amortizado en promedio (acceso aleatorio), que es tolerable frente a beneficios en inserción.
- El 10% de inserciones al inicio son críticas: con Implementación I costarían O(n) (desplazar todos los elementos), mientras que con Implementación II cuestan O(n/2) por búsqueda desde head + O(1) inserción = O(n/2).
- Costo total promedio por operación:
  - Implementación I: 0.9 × O(1) + 0.1 × O(n) = O(0.1n)
  - Implementación II: 0.9 × O(n/2) + 0.1 × O(n/2) = O(n/2)
  
  Aunque Implementación II tiene peor costo asintótico, en práctica n/2 < 0.1n cuando n es pequeño o moderado. Pero si n es muy grande, Implementación I podría ser mejor. **La respuesta técnicamente correcta depende del tamaño típico n; si n es pequeño, Implementación II; si n es muy grande, Implementación I.**


e) [0.4 pts] Explique por qué "usar una lista enlazada" no garantiza automáticamente que add(i, x) sea O(1).

Porque add(i,x) tiene dos fases:
1. **Localizar la posición i:** O(i) en el mejor caso (si i = 0, acceso inmediato desde head), pero O(n) en peor caso (si i está en el medio o final y se busca linealmente).
2. **Insertar el nodo:** O(1) una vez localizado.

Sin optimizaciones como nodo dummy o búsqueda desde ambos extremos, la fase de localización domina. Incluso con optimizaciones, add(n/2, x) sigue siendo O(n) en peor caso.


---

### RESPUESTAS PREGUNTA 2

a) [0.6 pts] Trace la ejecución para fastPower(3, 13). Muestre los valores de ans, p y n al inicio de cada iteración.

13 en binario: 1101₂

| Iteración | ans (inicio) | p (inicio) | n (inicio) | n%2==1 | Acción |
|-----------|-------------|-----------|-----------|---------|--------|
| Inicial | 1 | 3 | 13 | - | - |
| 1 | 1 | 3 | 13 | Sí | ans = 1×3 = 3; p = 9; n = 6 |
| 2 | 3 | 9 | 6 | No | p = 81; n = 3 |
| 3 | 3 | 81 | 3 | Sí | ans = 3×81 = 243; p = 6561; n = 1 |
| 4 | 243 | 6561 | 1 | Sí | ans = 243×6561 = 1594323; p = 43046721; n = 0 |
| Salida | 1594323 | - | 0 | - | return 1594323 |

*Verificación: 3¹³ = 1594323 *



b) [0.7 pts] Proponga una invariante de ciclo suficientemente fuerte para probar correctitud. No basta decir "ans guarda la respuesta parcial".

**Invariante de ciclo:**

ans * p^n = a^(n_orig) y n >= 0

**Explicación:**
- **Precondición :** ans = 1, p = a, n = n_orig → 1 · a^n_orig = a^n_orig 
- **Invariancia (cada iteración preserva la relación):**
  - Caso n impar (n = 2k+1): 
    - ans' = ans * p, n' = k
    - ans' * p'^n' = (ans*p) * p^(2k) = ans * p^(2k+1) = ans * p^n 
  - Caso n par (n = 2k):
    - ans' = ans, n' = k, p' = p²
    - ans' * p'^n' = ans * (p²)^k = ans * p^(2k) = ans * p^n 
- **Postcondición (cuando n = 0):** ans * p^0 = ans * 1 = ans = a^n_orig 



c) [0.5 pts] Justifique terminación usando una función variante.

**Función variante:** $\Phi(n) = n$

**Justificación:**
- Cada iteración: n_nuevo = n_antiguo / 2 < n_antiguo (división entera por 2 siempre decrece estrictamente).
- $\Phi$ es un entero no negativo y decrece en cada iteración.
- Cuando n = 0, el bucle termina.
- Por inducción, como máximo log_2(n_orig) + 1 iteraciones se alcanza n = 0 y se ejecuta return. 



d) [0.5 pts] Determine la complejidad temporal en función de n, explicando qué magnitud disminuye en cada iteración.

**Complejidad: O(log n)**

**Explicación:**
- En cada iteración, $n$ se divide entre 2: $n \to \lfloor n/2 \rfloor$.
- El número de iteraciones es $\lfloor log_2(n) \rfloor + 1 = O(log n)$.
- Cada iteración realiza un número constante de operaciones: multiplicación, asignación, módulo y división.
- **Magnitud que disminuye:** El exponente $n$ en la expresión $a^n$. Al dividir $n$ entre 2, la "magnitud del problema" se reduce exponencialmente en cada paso.

*Comparación: Versus la implementación ingenua que hace n multiplicaciones, este algoritmo reduce el trabajo de O(n) a O(log n).*



e) [0.7 pts] Compare con una implementación ingenua que multiplica $a$ exactamente $n$ veces. Indique un caso concreto donde ambas tienen la misma salida pero distinto costo asintótico.

**Implementación ingenua:**
```cpp
long long naivePower(long long a, int n) {
    long long result = 1;
    for (int i = 0; i < n; i++) {
        result = result * a;
    }
    return result;
}
```

**Comparación:**
- **fastPower:** O(log n) multiplicaciones
- **naivePower:** O(n) multiplicaciones

**Caso concreto: fastPower(2, 1000000)**
- **Salida:** 2^1000000 (mismo valor en ambas)
- **Costo de fastPower:** O(log 1000000) ≈ 20 multiplicaciones
- **Costo de naivePower:** 1000000 multiplicaciones
- **Diferencia:** 50000× más rápido con fastPower


---
### RESPUESTAS PREGUNTA 3

a) [0.7 pts] Para 8 llamadas consecutivas a pushBack, indique las capacidades que aparecen y el número total de elementos copiados por redimensionamiento.

| pushBack | _size antes | _capacity | ¿Redimensiona? | Costo redim. | Costo inserción | Total |
|----------|-------------|-----------|----------------|-------------|-----------------|-------|
| 1 | 0 | 1 | No | 0 | 1 | 1 |
| 2 | 1 | 1 | Sí (1→2) | Copia 1 elem | 1 | 2 |
| 3 | 2 | 2 | Sí (2→4) | Copia 2 elem | 1 | 3 |
| 4 | 3 | 4 | No | 0 | 1 | 1 |
| 5 | 4 | 4 | Sí (4→8) | Copia 4 elem | 1 | 5 |
| 6 | 5 | 8 | No | 0 | 1 | 1 |
| 7 | 6 | 8 | No | 0 | 1 | 1 |
| 8 | 7 | 8 | No | 0 | 1 | 1 |

**Capacidades que aparecen:** 1 → 2 → 4 → 8

**Total de elementos copiados:** 1 + 2 + 4 = **7 copias**



b) [0.7 pts] Generalice una cota superior para el número total de copias después de insertar $n$ elementos. Justifique con una suma geométrica.

**Fórmula de redimensionamientos:**
Las capacidades sucesivas son: 1, 2, 4, 8, ..., 2^k donde 2^k ≥ n.

El i-ésimo redimensionamiento ocurre después de insertar 2^(i-1) elementos, y copia 2^(i-1) elementos.

**Justificación con suma geométrica:**
La serie geométrica $\sum_{i=0}^{k} 2^i = 2^(k+1) - 1$.
Como n pertenece a [2^k, 2^{k+1}), tenemos $\lfloor \log_2 n \rfloor = k$, así:
T(n) < 2^{k+1} <= 2 * 2^k <=2n$$

**Conclusión:** El número total de copias es O(n).



c) [0.6 pts] Explique formalmente por qué el costo amortizado de pushBack es O(1), aunque algunas llamadas sean O(n).

**Análisis amortizado por potencial:**

Sea $\Phi_i$ = capacidad no utilizada después de la i-ésima inserción.

- Después de redimensionar a capacidad 2c: hay c espacios libres, $\Phi = c$.
- Cada inserción sin redimensionamiento: usa 1 espacio, $\Phi$ decrece en 1.
- Cuando $\Phi = 0$, la próxima inserción redimensiona y repone el potencial.

**Costo amortizado:**
$$Costo amortizado = Costo real + \Delta\Phi$$

- **Inserción normal (costo real = 1):** $\Delta\Phi = -1$, así amortizado = 1 - 1 = 0 (O(1))
- **Inserción con redimensionamiento (costo real = n + 1):** Se copia n elementos y se inserta 1. Después, $\Phi = n/2$ (nueva capacidad = 2n, ocupados = n+1). Amortizado = (n+1) + (n/2 - 0) = O(n). **Pero esto se distribuye entre n operaciones previas sin redimensionamiento.**

**Suma telescópica:** El costo total de n inserciones es:
$$\sum_{i=1}^{n} amortizado_i = 0 + 0 + ... + (pequeñas cantidades) = O(n)$$

Por tanto, **costo amortizado = O(n)/n = O(1) por operación**.



d) [0.5 pts] Ahora se permite removeLast() y se reduce la capacidad a la mitad cuando _size < _capacity/4. Explique por qué usar el umbral 1/4 evita alternancias inmediatas de crecer y encoger.

**Problema de un umbral inadecuado (ej: _capacity/2):**
- Cuando _size = _capacity/2 + 1, no se encoge.
- Cuando se remueve 1 elemento, _size = _capacity/2, se encoge a _capacity/4.
- Insertar 1 elemento: _size = _capacity/2 + 1, se crece a _capacity/2.
- **Alternancia infinita:** crecimiento y encogimiento con cada operación.

**Por qué _capacity/4 es correcto:**
- Crecer: cuando _size = _capacity, capacidad se duplica a 2·_capacity. Ahora _size/_capacity = 1/2.
- Encoger: solo cuando _size < _capacity/4, es decir _size/_capacity < 1/4.
- **Intervalo sin Oscilaciones:** Entre 1/4 y 1/2, no hay transiciones.
- **Sin alternancia:** Después de crecer, _size/_capacity = 1/2 > 1/4, así no se encoge inmediatamente. Después de encoger, _capacity se divide entre 2, así _size < _capacity/4 se mantiene hasta que se insertan suficientes elementos.



e) [0.5 pts] Dé un ejemplo de una política de shrink mala que cause oscilación y justifique el problema.

**Política mala: "Encoger cuando _size < _capacity/2"**

**Ejemplo secuencial:**
- Insertar 100 elementos: _capacity = 128, _size = 100.
- Removerlast 50 veces: _size = 50, se cumple _size < 128/2 = 64.
- **Encoge a _capacity = 64:** Ahora _size = 50.
- **Insertar 15 elementos:** _size = 65, se cumple _size ≥ _capacity = 64.
- **Crece a _capacity = 128:** _size = 65.
- **Remover 15 elementos:** _size = 50, se cumple _size < 64.
- **Encoge a _capacity = 64:** Se repite el ciclo.

**Justificación :**
- La banda entre 1/2 y 1/0 es muy estrecha (solo entre 50% y 100% ocupados).
- Operaciones alrededor del punto 50% causan alternancias constantes.
- Cada alternancia cuesta O(n), haciendo que operaciones simples sean muy caras.
- La capacidad oscila entre 64 y 128, con costo O(n) cada vez.

---


### RESPUESTAS PREGUNTA 4

a) [0.6 pts] Dibuje el arreglo físico inicial indicando índices 0 a 7, posiciones vacías y ubicación de A, B, C, D.

**Arreglo físico inicial (m=8, j=5, n=4):**

- a[0] = vacío
- a[1] = vacío
- a[2] = vacío
- a[3] = vacío
- a[4] = vacío
- a[5] = A (lógico 0, físico (5+0)%8=5)
- a[6] = B (lógico 1, físico (5+1)%8=6)
- a[7] = C (lógico 2, físico (5+2)%8=7)
- a[(5+3)%8] = a[0] = D (lógico 3, físico (5+3)%8=0)

**Diagrama:**
```
Índice:  0    1    2    3    4    5    6    7
      [D]  [ ]  [ ]  [ ]  [ ]  [A]  [B]  [C]
       ↑                         ↑
      lógico[3]            lógico[0]
```



b) [0.8 pts] Ejecute la secuencia add(0, X), add(3, Y), remove(5), add(2, Z). Muestre el estado lógico y un estado físico válido después de cada operación.

**Estado inicial:** Lógico = [A, B, C, D]; m=8, j=5, n=4



**Operación 1: add(0, X)** (insertar X en posición lógica 0)
- Costo de desplazar izquierda (0 elementos desde inicio): 0
- Costo de desplazar derecha (3 elementos desde pos 0 al final): 3
- **Desplazamos izquierda:** decrementamos j.
- j = (5 - 1) % 8 = 4; X entra en a[4].
- **Estado lógico:** [X, A, B, C, D]; n=5
- **Estado físico:** j=4, a[4]=X, a[5]=A, a[6]=B, a[7]=C, a[0]=D

```
Índice:  0    1    2    3    4    5    6    7
      [D]  [ ]  [ ]  [ ]  [X]  [A]  [B]  [C]
       ↑                   ↑
      lóg[4]          lóg[0]
```



**Operación 2: add(3, Y)** (insertar Y en posición lógica 3)
- Costo izquierda (3 elementos): 3
- Costo derecha (2 elementos): 2
- **Desplazamos derecha:** incrementamos j (mantiene igual) y movemos C, D.
- Lógico actual: [X, A, B, C, D]
- Insertar Y en lógico[3]: [X, A, B, Y, C, D]
- Movemos C y D a la derecha en el arreglo circular.
- j=4 (sin cambio), a[4]=X, a[5]=A, a[6]=B, a[7]=Y, a[0]=C, a[1]=D
- **Estado lógico:** [X, A, B, Y, C, D]; n=6

```
Índice:  0    1    2    3    4    5    6    7
      [C]  [D]  [ ]  [ ]  [X]  [A]  [B]  [Y]
       ↑    ↑                   ↑
      lóg[4][5]            lóg[0]
```



**Operación 3: remove(5)** (remover elemento en posición lógica 5)
- Lógico actual: [X, A, B, Y, C, D]
- Remover D (lógico[5]).
- Costo izquierda (5 elementos): 5
- Costo derecha (1 elemento): 1
- **Desplazamos derecha:** C se mueve a la posición de D.
- Físicamente: j=4, a[4]=X, a[5]=A, a[6]=B, a[7]=Y, a[0]=C; n=5
- **Estado lógico:** [X, A, B, Y, C]; n=5

```
Índice:  0    1    2    3    4    5    6    7
      [C]  [ ]  [ ]  [ ]  [X]  [A]  [B]  [Y]
       ↑                   ↑
      lóg[4]          lóg[0]
```



**Operación 4: add(2, Z)** (insertar Z en posición lógica 2)
- Lógico actual: [X, A, B, Y, C]
- Insertar Z en lógico[2]: [X, A, Z, B, Y, C]
- Costo izquierda (2 elementos): 2
- Costo derecha (3 elementos): 3
- **Desplazamos izquierda:** j decrementa, X y A se mueven.
- j = (4 - 2) % 8 = 2
- a[2]=X, a[3]=A, a[4]=Z, a[5]=B, a[6]=Y, a[7]=C; n=6
- **Estado lógico:** [X, A, Z, B, Y, C]; n=6

```
Índice:  0    1    2    3    4    5    6    7
      [ ]  [ ]  [X]  [A]  [Z]  [B]  [Y]  [C]
            ↑              ↑
         lóg[0]       lóg[2]
```



c) [0.5 pts] Explique por qué en un ArrayDeque conviene desplazar el lado más corto al insertar o borrar.

**Objetivo:** Minimizar el número de movimientos.

**Argumento:**
- Al insertar en posición i, podemos:
  - Desplazar elementos [0, i) hacia la izquierda (costo: i)
  - Desplazar elementos [i, n) hacia la derecha (costo: n - i)
- **Mover el lado más corto:** min(i, n-i) movimientos.
- El costo total es el mínimo de ambas opciones.
- Si desplazamos siempre el lado más largo, gastamos O(n) movimientos. Si desplazamos el más corto, gastamos O(n/2) en promedio.

**Ejemplo:** Insertar en posición 1 de una deque con 100 elementos.
- Mover izquierda (1 elemento): 1 movimiento
- Mover derecha (99 elementos): 99 movimientos
- **Conviene izquierda.**



d) [0.5 pts] Justifique la cota {O}(1 + min{i, n - i}) para add(i, x) sin redimensionamiento.

**Desglose del costo:**
1. **Localizar la posición i en el arreglo circular:** O(1) (cálculo directo: (j+i) mod m)
2. **Desplazar el lado más corto:** min(i, n-i) movimientos = O(min(i, n-i))
3. **Insertar en la posición localizada:** O(1)

**Total:** O(1) + O(min(i, n-i)) + O(1) = **O(min(i, n-i))**




e) [0.6 pts] Compare esta estructura con ArrayStack: ¿qué se gana, qué se pierde y qué invariante adicional aparece?

| Aspecto | ArrayStack | ArrayDeque |
|---------|-----------|-----------|
| **addFirst** | - | O(1) amortizado |
| **addLast / pushBack** | O(1) amortizado | O(1) amortizado |
| **removeFirst / popFront** | - | O(1) amortizado |
| **removeLast / pop** | O(1) amortizado | O(1) amortizado |
| **add(i,x) en medio** | O(n) | O(min(i, n-i)) |
| **Complejidad espacial** | O(n) | O(n) |

**¿Qué se gana?**
- Flexibilidad bidireccional: inserciones/eliminaciones eficientes en ambos extremos.
- Mejor costo en operaciones intermedias: O(min(i, n-i)) es mejor que O(n) cuando i cerca de 0 o n.
- Soporte natural para colas y deques simultáneamente.

**¿Qué se pierde?**
- Complejidad de implementación: gestión de índice circular j, aritmética modular.
- Menos caché-amigable (accesos circulares).
- Código más propenso a errores (off-by-one con módulos).

**Invariante adicional de ArrayDeque:**
Elemento lógico i está en posición física a[(j + i) \mod m], para 0 <= i < n

Este invariante **no existe en ArrayStack** (donde los elementos siempre están en posiciones [0, n) contiguamente desde el inicio).



---

### RESPUESTAS PREGUNTA 5

a) [0.8 pts] Escriba pseudocódigo o C++ claro para reverse().

**Pseudocódigo:**
```
reverse():
    if n <= 1:
        return  // Lista vacía o un solo nodo ya está invertida
    
    prev = null
    current = head
    
    while current != null:
        next = current.next        // Guardar siguiente nodo
        current.next = prev        // Invertir enlace
        prev = current             // Avanzar prev
        current = next             // Avanzar current
    
    tail = head                    // tail apunta al primer nodo (ahora último)
    head = prev                    // head apunta al último nodo (ahora primero)
```




b) [0.5 pts] Indique qué ocurre con head y tail; incluya los casos n = 0 y n = 1.

| Caso | Estado inicial | Estado final | Explicación |
|------|---|---|---|
| **n = 0** | head = null, tail = null | head = null, tail = null | Lista vacía, no cambia (early return) |
| **n = 1** | head = tail = A | head = tail = A | Un solo nodo, es su propio inverso (early return) |
| **n ≥ 2** | head = A, tail = Z | head = Z, tail = A | head y tail se intercambian |

**Ejemplo concreto (n = 3):**
- Inicial: head -> A -> B -> C -> null, tail = C
- Final: head -> C -> B -> A -> null, tail = A

**Invariante al final:**
- El nodo en `head` es lo que era `tail` antes.
- El nodo en `tail` es lo que era `head` antes.
- Todos los enlaces next apuntan en dirección inversa.



c) [0.6 pts] Dé una invariante del ciclo que explique qué parte de la lista ya fue invertida y qué parte falta procesar.

**Invariante de ciclo:**

Los nodos entre `head_original` y `prev` tienen sus enlaces invertidos.
Los nodos entre `current` y `null` aún tienen enlaces sin invertir.

De manera formal:
- **Antes del loop:** prev = null, current = head. Sublista invertida = vacía. Sublista sin procesar = toda la lista.
- **Después de cada iteración:** current avanza un nodo, prev retrocede lógicamente en la sublista invertida creciente.
- **Al salir (current = null):** prev apunta al inicio de la sublista completamente invertida (nuevo head), y la sublista sin procesar es vacía.

**Visualización (lista [A, B, C, D]):**

```
Iter 0 (prev=null, current=A):
    Invertida: []
    Sin procesar: [A→B→C→D]

Iter 1 (prev=A, current=B):
    Invertida: [A]  (A→null)
    Sin procesar: [B→C→D]

Iter 2 (prev=B, current=C):
    Invertida: [B→A]
    Sin procesar: [C→D]

Iter 3 (prev=C, current=D):
    Invertida: [C→B→A]
    Sin procesar: [D]

Iter 4 (prev=D, current=null):
    Invertida: [D→C→B→A]  (completa)
    Sin procesar: []
```



d) [0.4 pts] Justifique tiempo y espacio extra.

**Tiempo:**
- El algoritmo realiza un pase único sobre los n nodos.
- En cada iteración: acceso a next (O(1)), asignación de next (O(1)), tres asignaciones de variables (O(1)).
- **Total: O(n)** una iteración por cada nodo.

**Espacio extra:**
- Solo tres variables: prev, current, next. Todas de tamaño O(1) (punteros).
- No se crean nodos nuevos, ni se usan arreglos.
- **Total: O(1)** espacio extra.



e) [0.7 pts] Explique por qué SLList implementa naturalmente una pila y una cola, pero no un deque completo con todas las operaciones en O(1).

**¿Por qué es pila (Stack)?**
- push(x) = addFirst(x): O(1), acceso inmediato a head.
- pop() = removeFirst(): O(1), acceso inmediato a head.
- top() = first(): O(1), acceso inmediato a head.
- Conclusión: SLList es naturalmente una pila eficiente.

**¿Por qué es cola (Queue)?**
- enqueue(x) = addLast(x): O(1), acceso inmediato a tail (si mantenemos puntero).
- dequeue() = removeFirst(): O(1), acceso inmediato a head.
- front() = first(): O(1), acceso inmediato a head.
- Conclusión: SLList es naturalmente una cola eficiente.

**¿Por qué NO es deque (Double-Ended Queue) completo?**
- addFirst(x), removeFirst(): O(1) 
- addLast(x), removeLast(): Problema con removeLast()
  - Para remover el último nodo, necesitamos acceder al penúltimo nodo.
  - Con solo tail, no podemos acceder al anterior en O(1): necesitamos recorrer desde head. O(n)
  - **removeLast() es O(n), no O(1).**

**Comparación:**
| Operación | Stack | Queue | Deque (con SLList) |
|-----------|-------|-------|------------------|
| addFirst | O(1)  | - | O(1)  |
| removeFirst | O(1)  | O(1)  | O(1)  |
| addLast | O(1) | O(1)  | O(1)  |
| removeLast | - | - | O(n)  |




---

Pregunta 6 (2 pts)
Una función shiftLeftByK(int A[], int n, int k) debe rotar el arreglo $k$ posiciones a la izquierda. Por ejemplo, [1, 2, 3, 4, 5] con k = 2 produce [3, 4, 5, 1, 2].

### RESPUESTAS PREGUNTA 6

a) [1.0 pts] Proponga casos de prueba, incluyendo al menos cuatro casos borde. Para cada caso indique entrada y salida esperada.

| ID | Descripción | Entrada: A, n, k | Salida esperada | Motivo |
|----|----|----|----|---|
| **T1** | Arreglo vacío | A=[], n=0, k=0 | [] | No hay elementos, no importa k |
| **T2** | Un solo elemento | A=[5], n=1, k=0 | [5] | k=0, no rota |
| **T3** | Un solo elemento con k>0 | A=[5], n=1, k=3 | [5] | Rotar 3 posiciones con 1 elemento = no cambia (k mod 1 = 0) |
| **T4** | k=0 (sin rotación) | A=[1,2,3,4], n=4, k=0 | [1,2,3,4] | Sin rotación, el arreglo permanece igual |
| **T5** | k >= n (equivalente a k mod n) | A=[1,2,3,4,5], n=5, k=7 | [3,4,5,1,2] | 7 mod 5 = 2, como si k=2 |
| **T6** | k = n (rotación completa) | A=[1,2,3,4,5], n=5, k=5 | [1,2,3,4,5] | Rotación completa = identidad |
| **T7** | k=1 (una posición) | A=[10,20,30,40], n=4, k=1 | [20,30,40,10] | Rotación mínima |
| **T8** | k<0 (rotación negativa) | A=[1,2,3,4,5], n=5, k=-2 | ¿Comportamiento indefinido o rotación derecha? | **Importante:** el enunciado NO restringe k≥0 |
| **T9** | Arreglo grande | A=[1,2,...,100], n=100, k=33 | [34,35,...,100,1,2,...,33] | Prueba con n grande |



b) [0.5 pts] Explique qué error detecta cada caso propuesto. No se aceptan casos sin justificación.

| ID | Error que detecta |
|----|---|
| **T1** | Manejo de arreglos vacíos y crashes por acceso fuera de límites |
| **T2** | Caso trivial; verifica que la función no corrompa datos |
| **T3** | **Detecta si NO se normalizó k con k mod n** (error común) |
| **T4** | Verifica que k=0 deje el arreglo intacto (boundary) |
| **T5** | **Detecta si la función NO normaliza k mod n** antes de rotar |
| **T6** | Verifica que rotación completa preserva el arreglo (identidad) |
| **T7** | Detecta off-by-one errors en el desplazamiento (rotar 0 vs rotar 1) |
| **T8** | **Detecta si la función maneja k negativo.** Requiere especificar comportamiento: error, rotación derecha, o abs(k) |
| **T9** | Detecta buffer overflows, errores en loops con n grande, o ineficiencias |



**Análisis de T8 (k<0):**

El enunciado NO restringe que k ≥ 0. Hay tres opciones:

1. **Opción A: Error/Undefined Behavior**
   - Si k<0, la función debería lanzar excepción o retornar error.
   - T8 con k=-2 debería causar comportamiento indefinido.

2. **Opción B: Normalización con módulo**
   - Si se aplica k = k % n en C/C++, números negativos tienen comportamiento específico.
   - En C++11: (-2) % 5 = -2 (no es lo mismo que 3)
   - Esto causaría comportamiento inesperado sin ajuste adicional.

3. **Opción C: Rotación derecha (interpretación inteligente)**
   - k=-2 podría interpretarse como "rotar 2 posiciones a la derecha"
   - [1,2,3,4,5] con k=-2 → [4,5,1,2,3] (mismo que rotar izquierda 3 posiciones)
   - Requeriría: `k = ((k % n) + n) % n` para normalizar correctamente.

**Recomendación:** La solución correcta depende de la especificación:
- Si el enunciado dice "k ≥ 0", rechazar k<0
- Si permite k<0, usar `k = ((k % n) + n) % n` para rotación correcta
- **T8 detecta si el implementador consideró este caso borde importante**



c) [0.3 pts] Indique qué prueba detectaría que k no fue normalizado con k mod n.

**Respuesta: T5 (k = 7, n = 5)**

**Razonamiento:**
- Si k NO se normaliza: la función intentaría rotar 7 posiciones, quizás causando acceso a índices inválidos (fuera del rango [0, n)).
- Si k SÍ se normaliza: k mod n = 7 mod 5 = 2, resultado correcto [3,4,5,1,2].
- Alternativa equivalente: T6 (k = n) también lo detecta, porque sin normalización podría intentar rotar n posiciones innecesariamente.



d) [0.2 pts] Explique qué precaución debe tomarse cuando n = 0.

**Precaución:**
1. **División por cero:** Si se calcula `k mod n`, y n = 0, se produce undefined behavior / división por cero.
   - **Solución:** Verificar `if (n == 0) return;` al inicio de la función.

2. **Acceso a memoria:** Un arreglo vacío no tiene elementos, así que no hay nada que rotar.
   - **Solución:** El early return en el punto anterior lo maneja.

3. **División por cero en normalización:**
   ```cpp
   // MALO:
   k = k % n;  // Si n = 0, crash
   
   // BUENO:
   if (n > 0) {
       k = k % n;
   } else {
       return;  // Arreglo vacío, nada que rotar
   }
   ```

**Precaución concreta:** Normalizar `k mod n` solo si $n > 0$.

---


Pregunta 7 (3 pts)
Diseñe una estructura MinDeque<T> que soporte:
addFirst(x), addLast(x), removeFirst(), removeLast(), first(), last(), min(), size().

### RESPUESTAS PREGUNTA 7

a) [0.5 pts] Defina el ADT: comportamiento observable, precondiciones y salida de cada operación.

**Comportamiento observable:**
MinDeque es una cola doble (deque) que mantiene una secuencia ordenada de elementos y permite consultar el mínimo en O(1).

**Operaciones:**

| Operación | Precondición | Comportamiento | Salida |
|-----------|---|---|---|
| **addFirst(x)** | - | Inserta x al inicio de la secuencia | void |
| **addLast(x)** | - | Inserta x al final de la secuencia | void |
| **removeFirst()** | size() > 0 | Elimina el primer elemento | T (elemento removido) |
| **removeLast()** | size() > 0 | Elimina el último elemento | T (elemento removido) |
| **first()** | size() > 0 | Accede al primer elemento sin remover | T |
| **last()** | size() > 0 | Accede al último elemento sin remover | T |
| **min()** | size() > 0 | Retorna el elemento mínimo en la deque | T |
| **size()** | - | Retorna la cantidad de elementos | int |

*Comparación: T tiene definida operator<.*



b) [0.6 pts] Proponga una representación usando estructuras estudiadas. Puede usar arreglos dinámicos, deques, listas enlazadas o estructuras auxiliares, pero debe especificarlas.

**Representación propuesta:**

```cpp
template<class T>
class MinDeque {
private:
    Deque<T> elements;           // Almacena los elementos reales
    Deque<T> minStack;           // Deque auxiliar de mínimos
                                  // Almacena solo valores ≤ anterior
                                  // minStack.first() siempre = mín global
    
    // Invariante: minStack nunca está vacía si elements no está vacía
};
```

**Explicación:**
- **elements:** Deque estándar que almacena la secuencia observable.
- **minStack:** Deque auxiliar que mantiene una cadena decreciente de mínimos.
  - Solo almacena valores en orden decreciente.
  - El frente de minStack siempre contiene el mínimo global.
  - Al remover un elemento de elements, se verifica si era el mínimo actual y se remueve de minStack si aplica.



c) [0.6 pts] Indique invariantes suficientes para justificar que min() responde correctamente.

**Invariantes:**

1. **Invariante 1 (Deque auxiliar decreciente):**
   $$\text{minStack es una deque decreciente: minStack}[i] \geq \text{minStack}[i+1] \text{ para todo } i$$

2. **Invariante 2 (Frente contiene el mínimo):**
   $$\text{minStack.first()} = \min(\text{elements.first()}, \text{elements.second()}, \ldots, \text{elements.last()})$$
   
   O más débilmente:
   $$\text{minStack.first()} = \min_{x \in \text{elements}} x$$

3. **Invariante 3 (Correspondencia con elementos):**
   - Cada elemento en minStack estuvo en algún momento en elements.
   - Si un elemento fue removido de elements, se considera para remover de minStack.

4. **Invariante 4 (No duplicados innecesarios en minStack):**
   - Si ya hay un valor v en minStack, un nuevo valor >= v no se agrega.
   - Esto mantiene minStack compacto y en orden decreciente.

**Justificación de min():**
Por el Invariante 2, min() = minStack.first(), que es O(1).



d) [0.6 pts] Analice la complejidad de cada operación. Si alguna operación no es O(1), justifique por qué.

| Operación | Complejidad | Justificación |
|-----------|---|---|
| **addFirst(x)** | O(1) amortizado | 1. Deque standard: O(1) amortizado 2. Actualizar minStack: si x < minStack.first(), agregar x al frente: O(1) |
| **addLast(x)** | O(1) amortizado | Análogo a addFirst |
| **removeFirst()** | O(1) amortizado | 1. Obtener elemento a remover: O(1) 2. Remover de elements: O(1) amortizado 3. Si elemento == minStack.first(), remover de minStack: O(1) 4. Si no, no hacer nada: O(1) |
| **removeLast()** | O(1) amortizado | Análogo a removeFirst |
| **first()** | O(1) | Acceso directo al deque: O(1) |
| **last()** | O(1) | Acceso directo al deque: O(1) |
| **min()** | O(1) | Acceso directo a minStack.first(): O(1) |
| **size()** | O(1) | Query al deque: O(1) |

*Nota: El término "amortizado" aplica solo si se usa Deque con arreglo dinámico como base. La razón de O(1) amortizado es que cada elemento se agrega y remueve de minStack como máximo una vez a lo largo de toda la secuencia de operaciones.*

---

e) [0.4 pts] Proponga pruebas para secuencias con valores repetidos, eliminaciones por ambos extremos y estructura vacía.

**Casos de prueba:**

| ID | Descripción | Secuencia de operaciones | Verificaciones |
|----|---|---|---|
| **T1** | Vacía | Crear MinDeque | size() == 0, min() precondición falla |
| **T2** | Un elemento | addFirst(5); | size()==1, first()==5, last()==5, min()==5 |
| **T3** | Valores repetidos | addLast(3); addLast(3); addLast(3); | size()==3, min()==3, first()==3, last()==3 |
| **T4** | Repetidos mixtos | addLast(5); addLast(2); addLast(2); addLast(5); | min()==2, size()==4 |
| **T5** | Remover ambos extremos | addLast(1); addLast(2); addLast(3); removeFirst(); removeLast(); | size()==1, first()==last()==2, min()==2 |
| **T6** | Remover todo (ambos extremos) | addFirst(10); removeFirst(); | size()==0 |
| **T7** | Remover no-mínimo | addLast(5); addLast(2); addLast(8); removeLast(); | min()==2, size()==2 |
| **T8** | Remover mínimo | addLast(5); addLast(2); addLast(8); removeFirst(); | Verificar que min() actualiza correctamente |
| **T9** | Alternar extremos | addFirst(1); addLast(10); removeFirst(); addFirst(0); | Verifica que minStack se mantiene consistente |
| **T10** | Números negativos | addLast(-5); addLast(3); addLast(-10); | min()==-10, order preserved |

---

f) [0.3 pts] Compare su diseño con uno ingenuo que calcula el mínimo recorriendo toda la estructura en cada consulta.

| Aspecto | Diseño con MinDeque auxiliar | Ingenuo (búsqueda lineal) |
|---------|---|---|
| **min()** | O(1) | O(n) |
| **addFirst(x)** | O(1) amortizado | O(1) |
| **addLast(x)** | O(1) amortizado | O(1) |
| **removeFirst()** | O(1) amortizado | O(1) |
| **removeLast()** | O(1) amortizado | O(1) |
| **first(), last()** | O(1) | O(1) |
| **size()** | O(1) | O(1) |
| **Espacio** | O(n) + O(n) = O(n) | O(n) |

**Ventaja del diseño propuesto:**
- Consultas de mínimo en O(1) vs O(n).
- En aplicaciones con muchas consultas min(), la mejora es dramática.
- Ejemplo: Con n=10⁶ elementos y 10⁶ consultas min(): diseño propuesto ≈ 10⁶ ops, ingenuo ≈ 10¹² ops.

**Desventaja del diseño propuesto:**
- Complejidad de implementación (mantener minStack consistente).
- Mayor consumo de memoria (2 deques).
- Más propenso a errores (invariantes delicadas).

**Conclusión:**
El diseño propuesto es **fuertemente preferible** si min() se consulta frecuentemente. Si min() se consulta raramente, el diseño ingenuo es más simple y eficiente en espacio.


