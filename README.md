# Guía 5 — Ejercicios Java: Arreglos y Vectores

> Colección de 10 ejercicios en Java sobre operaciones con arreglos y vectores, desarrollados como parte del curso de Programación en la Universidad Manuela Beltrán.

---

## Contenido

| Ejercicio | Tema | Descripción |
|-----------|------|-------------|
| Ejercicio41 | Frecuencias | Cuenta cuántas veces aparece cada número en un vector sin usar colecciones |
| Ejercicio42 | Unión ordenada | Une dos vectores ordenados en uno solo también ordenado (merge) |
| Ejercicio43 | Eliminación | Elimina todas las ocurrencias de un número en un vector y devuelve el nuevo tamaño |
| Ejercicio44 | Subconjunto con suma objetivo | Búsqueda recursiva del subconjunto de elementos que sumen un valor dado |
| Ejercicio45 | Permutaciones | Genera todas las permutaciones posibles de un vector usando recursión y `Arrays` |
| Ejercicio46 | Rotación | Rota un vector k posiciones a la derecha usando el algoritmo de inversión (O(n), O(1) espacio) |
| Ejercicio47 | Intersección | Encuentra los elementos comunes entre dos vectores sin duplicados |
| Ejercicio48 | Ordenamiento | Ordena un vector usando el algoritmo de selección (Selection Sort) |
| Ejercicio49 | Elementos únicos | Filtra los elementos que aparecen exactamente una vez en el vector |
| Ejercicio50 | Duplicado por suma de Gauss | Encuentra el número duplicado en un vector de n+1 elementos usando la fórmula n(n+1)/2 |

---

## Técnicas y conceptos aplicados

- Recorrido y manipulación de arreglos sin estructuras auxiliares de la librería estándar
- Recursión (ejercicios 44 y 45)
- Algoritmos de ordenamiento: Selection Sort
- Algoritmo de inversión para rotación eficiente en O(n) con O(1) espacio adicional
- Operaciones de conjuntos: unión, intersección, eliminación
- Fórmula de suma de Gauss para detección de duplicados en O(n)
- Uso de `java.util.Arrays` para operaciones auxiliares

---

## Cómo ejecutar

### Requisitos
- JDK 8 o superior
- Cualquier IDE Java (IntelliJ IDEA, Eclipse, VS Code con extensión Java) o compilar desde terminal

### Desde terminal

```bash
# Clonar el repositorio
git clone https://github.com/danielll4151/guia5.git
cd guia5

# Compilar un ejercicio específico
javac Ejercicio41.java

# Ejecutar
java Ejercicio41
```

### Desde IntelliJ IDEA
1. Abrir la carpeta como proyecto
2. Abrir el archivo del ejercicio que se quiere ejecutar
3. Clic en el botón ▶ junto al método `main`

---

## Ejemplo de salida

```
# Ejercicio41 — Frecuencias
Vector: 1 2 2 3 1 1 4 2 5 3
Resultado (numero, frecuencia):
(1, 3)
(2, 3)
(3, 2)
(4, 1)
(5, 1)

# Ejercicio50 — Duplicado por suma de Gauss
Vector: 1 3 4 2 5 3
Suma esperada (1 a 5): 15
Suma real del vector: 18
Numero duplicado: 3
```

---

## Estructura del repositorio

```
guia5/
├── Ejercicio41.java    # Frecuencias de elementos
├── Ejercicio42.java    # Unión de vectores ordenados
├── Ejercicio43.java    # Eliminación de elemento
├── Ejercicio44.java    # Subconjunto con suma objetivo (recursivo)
├── Ejercicio45.java    # Permutaciones (recursivo)
├── Ejercicio46.java    # Rotación k posiciones
├── Ejercicio47.java    # Intersección de vectores
├── Ejercicio48.java    # Selection Sort
├── Ejercicio49.java    # Elementos únicos
└── Ejercicio50.java    # Detección de duplicado (suma de Gauss)
```

---

## Autor

**Daniel Romero**
Estudiante de Ingeniería de Software — Universidad Manuela Beltrán (Bogotá, 3° semestre)

GitHub: [@danielll4151](https://github.com/danielll4151)

---

## Contexto académico

Ejercicios desarrollados en el curso de **Lógica de Programación / Estructuras de Datos** de la Universidad Manuela Beltrán. El énfasis está en resolver cada problema desde los fundamentos, sin depender de métodos predefinidos de la librería estándar de Java, para fortalecer la comprensión de los algoritmos subyacentes.
