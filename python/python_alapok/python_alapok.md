# Python alapok

<a href="../../leiras.md">Kezdőlap</a>

## 

Ezt a vezérlési szerkezetet akkor használjuk, ha olyan adatstruktúrán szeretnénk végigiterálni, melynek elemei `sorba rendezhetőek`, `indexálhatóak`.
**Az indexálás mindig 0-tól kezdődik.**

<ins>Például: </ins>

1. Írjuk ki egymás alá egy szó betűit.

```
szo = "almafa"

for i in range(len(szo)):
	print(szo[i])
```

2. Határozzuk meg egy lista elemeinek az összegét.

```
lista = [12, 582, -58, 89]

osszeg = 0

for i in range(len(lista)):
	osszeg += lista[i]

print(f"A lista elemeinek összege: {osszeg}")
```

Másik megoldás.

```
lista = [12, 582, -58, 89]

osszeg = 0

for elem in lista:
	osszeg += elem

print(f"A lista elemeinek összege: {osszeg}")
```
