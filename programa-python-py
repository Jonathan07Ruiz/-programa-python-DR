# -programa-python-DR
Código de problema en Python

# Problema 3: Inventario y reabastecimiento

# Matriz de inventario:
# [Codigo, Nombre, Stock actual, Stock minimo]

inventario = [
    [101, "Cuadernos", 10, 30],
    [102, "Lapices", 50, 40],
    [103, "Borradores", 5, 20],
    [104, "Lapiceros", 12, 25],
    [105, "Carpetas", 35, 30]
]

# Funcion para calcular la cantidad que se debe solicitar
def calcular_reabastecimiento(stock_actual, stock_minimo):

    if stock_actual < stock_minimo:
        cantidad = stock_minimo - stock_actual
    else:
        cantidad = 0

    return cantidad


# Lista para almacenar los resultados
resultados = []

# Recorrer la matriz de inventario
for articulo in inventario:

    codigo = articulo[0]
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]

    # Calcular cantidad a solicitar
    cantidad = calcular_reabastecimiento(
        stock_actual, stock_minimo
    )

    # Guardar nombre y cantidad solicitada
    resultados.append([nombre, cantidad])


# Mostrar resultados
print("======================================")
print("     REPORTE DE REABASTECIMIENTO")
print("======================================")

for resultado in resultados:
    print("Articulo:", resultado[0])
    print("Cantidad a solicitar:", resultado[1])
    print("--------------------------------------")
