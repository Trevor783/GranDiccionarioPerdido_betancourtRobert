# 🧙 Misiones de Python — Colecciones y Comprensiones

Este proyecto contiene varias misiones para practicar:

- Listas.
- Diccionarios.
- Comprensiones de listas.
- Comprensiones de diccionarios.
- Uso de `sum()`, `max()` y `len()`.
- Detección y corrección de errores lógicos.

---

# 🧪 Misión 1 — El Caldero de las Pociones

## Problema

Merlinius escribió:

```python
resultado = [
    p["nombre"]
    for p in pociones
    if max(p["ingredientes"]) > 30
]
```

## ¿Qué está haciendo realmente?

La función `max()` obtiene únicamente el ingrediente con mayor cantidad.

Ejemplo:

```python
[20, 25, 18]
```

`max()` devuelve:

```python
25
```

El programa comprueba:

```python
25 > 30
```

Por lo tanto, no encuentra la poción.

## Error

No tiene error sintáctico.

Es un error lógico porque utiliza una función incorrecta.

## Corrección

Se necesita sumar todos los ingredientes:

```python
resultado = [
    p["nombre"]
    for p in pociones
    if sum(p["ingredientes"]) > 30
]
```

Resultado:

```python
['Explosión']
```

---

# 🐉 Misión 2 — El Registro de Dragones

## Problema

Merlinius escribió:

```python
medias = {
    d["nombre"]: max(d["oro"]) / len(d["oro"])
    for d in dragones
}
```

## ¿Qué hace realmente?

Obtiene el robo máximo de oro y lo divide entre el número de semanas.

Ejemplo:

```python
[500, 800, 700]
```

Hace:

```python
800 / 3
```

Pero eso no es una media.

## Error

La media debe calcularse sumando todos los valores y dividiendo entre la cantidad de datos.

## Corrección:

```python
medias = {
    d["nombre"]: sum(d["oro"]) / len(d["oro"])
    for d in dragones
}
```

Resultado:

```python
{
"Smaug": 666.67,
"Firulais": 25.0,
"Pepito": 176.67
}
```

---

# 👻 Misión 3 — Los Fantasmas Contables

## Problema

Merlinius escribió:

```python
nominas = {
    nombre: datos["horas"] + datos["precio"]
    for nombre, datos in fantasmas.items()
}
```

## ¿Qué hace realmente?

Suma las horas trabajadas y el precio.

Ejemplo:

```python
30 + 8 = 38
```

Por eso Casper cree que cobra 38 monedas.

## Error

El precio es lo que cobra por cada hora.

Debe multiplicar:

```python
horas * precio
```

## Corrección:

```python
nominas = {
    nombre: datos["horas"] * datos["precio"]
    for nombre, datos in fantasmas.items()
}
```

Resultado:

```python
{
"Casper": 240,
"Mocos": 250,
"Pepa": 240
}
```

---

# 🦄 Misión 4 — El Bosque de los Unicornios

## Problema

Merlinius escribió:

```python
altos = [
    fila
    for fila in felicidad
    for nivel in fila
    if nivel > 20
]
```

## ¿Qué devuelve realmente?

Devuelve filas completas que contienen valores mayores que 20.

El problema es que guarda:

```python
fila
```

en lugar de:

```python
nivel
```

## Corrección:

```python
altos = [
    nivel
    for fila in felicidad
    for nivel in fila
    if nivel > 20
]
```

Resultado:

```python
[25, 40, 35]
```

---

# 💀 Misión 5 — Los Esqueletos y los Cofres

## Problema

Merlinius escribió:

```python
if sum(s["oro"]/len(s["oro"])) > 50
```

## Error

Está intentando dividir una lista:

```python
[80, 90, 120] / 3
```

Python no puede realizar esa operación.

Primero hay que sumar y después dividir.

## Corrección:

```python
ricos = [
    s["esqueleto"]
    for s in cofres
    if sum(s["oro"]) / len(s["oro"]) > 50
]
```

Resultado:

```python
['Jack']
```

Jack es el único esqueleto rico.

---

# 🧹 Misión 6 — La Escoba Rebelde

## Problema

Merlinius escribió:

```python
distancias = {
    v["escoba"]: max(v["km"])
    for v in viajes
}
```

## ¿Qué hace realmente?

Guarda únicamente el viaje más largo de cada escoba.

Ejemplo:

```python
Nimbus:
[12,18,20]
```

Devuelve:

```python
20
```

Pero el total recorrido es:

```python
12 + 18 + 20 = 50
```

## Error

Utiliza `max()` cuando necesita sumar kilómetros.

## Corrección:

```python
distancias = {
    v["escoba"]: sum(v["km"])
    for v in viajes
}
```

Resultado:

```python
{
"Nimbus": 50,
"Cometa": 25,
"Rayo": 83
}
```

---

# 😈 Misión Final — El Demonio de la Comprensión

## Código original

```python
hechizos = {
    h["nombre"]: sum(h["energia"])
    for h in grimorio
    if max(h["energia"]) > 20
}
```

## ¿Qué hace realmente?

Filtra los hechizos comprobando si el valor máximo de energía supera 20.

Después suma toda la energía.

## Problema

La condición usa:

```python
max()
```

por lo que solo mira el número más alto de la lista.

Ejemplo:

```python
[15,14,16]
```

Tiene máximo:

```python
16
```

y no supera 20.

## ¿Qué pretendía hacer?

Probablemente encontrar hechizos cuya energía total sea superior a 20.

Debe usar:

```python
sum()
```

en la condición.

## Corrección:

```python
hechizos = {
    h["nombre"]: sum(h["energia"])
    for h in grimorio
    if sum(h["energia"]) > 20
}
```

Resultado:

```python
{
"Fuego": 30,
"Rayo": 45,
"Luz": 22
}
```

---

# ⚠️ Conclusión

La mayoría de errores son errores lógicos.

El programa puede ejecutarse sin problemas, pero producir resultados incorrectos.

Funciones importantes:

- `sum()` → suma todos los valores.
- `max()` → obtiene el valor más alto.
- `len()` → cuenta elementos.

Elegir correctamente la función es lo que permite que el programa haga exactamente lo que se necesita.