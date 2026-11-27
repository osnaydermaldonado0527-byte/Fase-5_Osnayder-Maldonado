#Autor: Osnayder Maldonado
#Curso: Fundamentos de programacion 
#Grupo: 213022_23

from typing import List, Tuple

def crear_sesiones_ejemplo() -> List[Tuple[str, int, int]]:
    """Crea una matriz con al menos 5 sesiones: [ID Cliente, Duración (s), Clics]."""
    return [
        ("CLI-001", 240, 12),  # Alto: duración > 180 y clics > 8
        ("CLI-002", 45, 6),     # Bajo: duración < 60
        ("CLI-003", 120, 2),    # Bajo: clics < 3
        ("CLI-004", 150, 5),    # Medio: ni Alto ni Bajo
        ("CLI-005", 200, 7),    # Medio: duración > 180, pero clics no > 8 (no cumple Alto ni Bajo)
        ("CLI-006", 60, 3),     # Medio: en los límites exactos de Bajo (60 y 3)
    ]

def clasificar_compromiso(duracion_seg: int, num_clics: int) -> str:
    """
    Calcula el nivel de compromiso de una sesión según:
    - 'Alto': duración > 180 s Y clics > 8
    - 'Bajo': duración < 60 s O clics < 3
    - 'Medio': en cualquier otro caso
    """
    if duracion_seg > 180 and num_clics > 8:
        return "Alto"
    if duracion_seg < 60 or num_clics < 3:
        return "Bajo"
    return "Medio"

def generar_informe_compromiso(sesiones: List[Tuple[str, int, int]]) -> None:
    """Muestra un informe con el ID del cliente y su clasificación de compromiso."""
    print("=== INFORME DE COMPROMISO POR SESIÓN ===")
    for id_cliente, duracion_seg, num_clics in sesiones:
        nivel = clasificar_compromiso(duracion_seg, num_clics)
        print(f"ID Cliente: {id_cliente} | Compromiso: {nivel}")

def main() -> None:
    matriz_sesiones = crear_sesiones_ejemplo()
    generar_informe_compromiso(matriz_sesiones)

if __name__ == "__main__":
    main()

