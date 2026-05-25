# problema-5


# Matriz:
# [Nombre del recurso, Lunes, Martes, Miércoles, Jueves, Viernes]
recursos = [
    ["Ana", 8, 8, 9, 8, 8],
    ["Luis", 10, 9, 8, 9, 8],
    ["Carlos", 7, 8, 7, 8, 7],
    ["María", 9, 9, 9, 8, 9] ]
def calcular_jornada(horas):
    total = sum(horas)
    if total > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario Estándar"
    return total, clasificacion
for recurso in recursos:
    nombre = recurso[0]
    horas = recurso[1:]
    total, clasificacion = calcular_jornada(horas)
    print("Recurso:", nombre)
    print("Total horas:", total)
    print("Clasificación:", clasificacion)
