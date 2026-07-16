# calculadora-anestesia
Scrip interactivo en Python para el calculo de dosificacion de anestesicos locales (lidocaina)
def calcular_anestesia():

    print("Calculadora_de_lidocaina_2%_en_adultos")

    # pedir_el_peso_del_paciente
    peso = float(input("Ingresa_el_peso_del_paciente_en_Kg:"))

    # 1. Calculo_por_peso
    dosis_por_peso = float(peso * 4.4)

    # 2. Aplicar_el_tope_maximo_absoluto_en_adultos_(300mg)
    if dosis_por_peso > 300:
        dosis_final_mg = 300
        nota = "Nota: Se_aplico_el_limite_maximo_absoluto_de_300mg_por_seguridad."
    else:
        dosis_final_mg = dosis_por_peso
        nota = "Nota: Dosis_calculada_con_base_en_el_peso_corporal."

    mg_cartucho = 36
    cartuchos_maximos = dosis_final_mg / mg_cartucho
    
    # mostrar_resultados
    print(f"\n======================")
    print(f"RESULTADO_SEGURO_PARA: {peso}Kg")
    print(f"-Dosis_maxima_de_cartucho_permitido: {round(cartuchos_maximos, 1)}")
    print(f"{nota}")
    print(f"=================================")

calcular_anestesia()
