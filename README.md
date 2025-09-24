# tp.listas-# 1) Crear lista con números del 1 al 100 que sean múltiplos de 4
multiplos_4 = list(range(4, 101, 4))
print("Ejercicio 1:", multiplos_4)

# 2) Lista con cinco elementos y mostrar el penúltimo
cosas = ["guitarra", "cine", "musica", "libro", "futbol"]
print("Ejercicio 2 - Penúltimo elemento:", cosas[-2])

# 3) Lista vacía y agregar tres palabras con append
lista_vacia = []
lista_vacia.append("python")
lista_vacia.append("lista")
lista_vacia.append("ejercicio")
print("Ejercicio 3:", lista_vacia)

# 4) Reemplazar segundo y último valor de la lista "animales"
animales = ["perro", "gato", "conejo", "pez"]
animales[1] = "loro"     # segundo elemento
animales[-1] = "oso"     # último elemento
print("Ejercicio 4:", animales)

# 5) Explicación
"El programa crea una lista, realiza cambios en sus elementos y luego muestra el resultado por pantalla."

# 6) Lista de números del 10 al 30 con saltos de 5 y mostrar los dos primeros
numeros = list(range(10, 31, 5))
print("Ejercicio 6 - Lista completa:", numeros)
print("Ejercicio 6 - Dos primeros elementos:", numeros[:2])

# 7) Reemplazar valores centrales de la lista "autos"
autos = ["sedan", "polo", "suran", "gol"]
autos[1:3] = ["camioneta", "coupe"]
print("Ejercicio 7:", autos)

# 8) Crear lista vacía "dobles" y agregar el doble de 5, 10 y 15
dobles = []
dobles.append(5 * 2)
dobles.append(10 * 2)
dobles.append(15 * 2)
print("Ejercicio 8:", dobles)

# 9) Lista de compras
compras = [["pan", "leche"], ["arroz", "fideos", "salsa"], ["agua"]]

# a) Agregar "jugo" al tercer cliente
compras[2].append("jugo")

# b) Reemplazar "fideos" por "tallarines"
compras[1][1] = "tallarines"

# c) Eliminar "pan" del primer cliente
compras[0].remove("pan")

# d) Imprimir lista resultante
print("Ejercicio 9:", compras)

# 10) Lista anidada con elementos específicos
lista_anidada = [15, True, [25.5, 57.9, 30.6], False]
print("Ejercicio 10:", lista_anidada)
