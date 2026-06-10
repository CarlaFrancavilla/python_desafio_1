# 🦶 Desafío 1 Python Básico

Tres mini-programas hechos con diccionarios, inputs, random y f-strings. Sin librerías raras, sin magia negra.

---

## 🍉 Frutería Virtual

Un diccionario que hace de catálogo de frutas con precios. El usuario busca una fruta y el programa le dice si la tiene o no.

**Conceptos usados:** `dict`, `.get()`, `input()`

```python
catalogo_frutas.get(fruta_usuario, "No tenemos esa fruta en el almacén, qué pena.")
```

---

## 🎲 Casino Virtual

Lanza dos dados virtuales y muestra los valores obtenidos y su suma.

**Conceptos usados:** `random.randint()`, f-strings

```python
dado1 = random.randint(1, 6)
dado2 = random.randint(1, 6)
```

---

## 🍫 ¿Cuánto chocolate me puedo morfar?

El programa calcula cuántas porciones de chocolate podés comer sin pasarte de tu límite calórico diario.

**Conceptos usados:** `float()`, `input()`, `round()`, división

```python
total_porcion = limite_diario / porcion
print(f"Podés comer {round(total_porcion)} porciones si no te comés otra cosa en el día")
```

---

## 🚀 Cómo ejecutarlo

1. Abrí Jupyter Notebook
2. Ejecutá las celdas **en orden** (importante, no seas yo que me dí los cuernos con el kernel)
3. Seguí las instrucciones en pantalla

---

## 🧠 Lo que aprendí

- Los decimales en Python van con **punto**, no con coma (1.50, no 1,50)
- Jupyter no recuerda nada si reiniciás el kernel — ejecutar en orden o llorar
- `round()` sin segundo argumento redondea al entero más cercano
- `math.floor()` y `math.ceil()` para redondear siempre para abajo o para arriba

---

*Hecho con mucho 🧉 y algún que otro paréntesis olvidado, Dios.*
