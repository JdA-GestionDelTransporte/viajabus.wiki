Recopilación de ideas y conceptos relacionados con la funcionalidad de revisión de tarifas.

# Definiciones
* **Tarifa Partícipe Empresa**: (TPE) tarifa por kilómetro, en euros y sin IVA, que se utiliza para obtener la tarifa de usuario.
* **Revisión unitaria** de tarifas: permita revisar la TPE de un contrato.
* **Revisión múltiple** de tarifas: permite efectuar una selección previa de contratos y aplicar un revisión de TPE a esa selección.
* **Revisión ordinaria de tarifa**: nueva TPE basada en la fórmula tipo evolución de los Viajeros-kilómetros e índice.
* **Revisión extraordinaria**: establece directamente el valor de la TPE. Se calcula con un algoritmo externo al sistema.
* **Tarifa base**: Tarifa TPE a renovar en un revisión ordinaria de tarifa.

### Fórmula tipo evolución Viajeros-kilómetros e índice
La nueva TPE se calcula aplicando la fórmula ` Tt = Tt-1 * C ` , donde:

| Campo | Definición |
| --- | --- |
| ` Tt ` | Nuevo valor TPE |
| ` Tt-1 ` | Tarifa base que se renueva |
| ` C ` | Coeficiente de renovación |

El coeficiente ` C ` se calcula aplicando la fórmula ` C = 1 + IndRev - X `, donde:

| Campo | Definición |
| --- | --- |
| ` C ` | Coeficiente de renovación |
| ` IndRev ` | Índice de revisión. Actualmente (febrero 2018) es el incremento del IPC medio publicado por el Instituto Nacional de Estadística |
| ` X ` | Porcentaje evolución viajeros-kilómetros |

El Porcentaje evolución viajeros-kilómetros ` X ` se calcula aplicando la fórmula ` X = 1 / 100 * [(VKmr - VKmr-1) / VKmr-1] ` y limitando el valor a ` 0 ≤ X ≤ 1 `, donde:

| Campo | Definición |
| --- | --- |
| ` X ` | Porcentaje evolución viajeros-kilómetros |
| ` VKmr ` | Viajeros-kilómetros del año natural anterior a la revisión |
| ` VKmr-1 ` | Viajeros-kilómetros del año anterior a ` VKmr ` |

# Descripción revisión unitaria
_(descripción provisional basada en la propuesta EVS_VIAJABUS_Cálculo_Revisión_Tarifas_v01r03_SE.odt)_

1. Desde un contrato llegamos a la pantalla de Listado de tarifas del contrato:
![image](https://user-images.githubusercontent.com/1719440/36046204-6ce61978-0dd8-11e8-8b4d-3a00224c1d9d.png)
   1. Desde esta pantalla se puede consultar la relación / historia de tarifas.
   1. Se indica si una tarifa es _Tarifa base_. Sólo puede haber una tarifa base.
   1. Se indica si una tarifa es _Extraordinario_ u _Ordinaria_ en cuyo caso se indica si corresponde a los datos calculados por el sistema o han sido ajustados manualmente (_Datos teóricos Sí / No_).
   1.  

  Y más

1. Hola caracola
1. sss


## Tipar índices revisión de precios
Preeliminar:

Para el año que viene hay que indicar qué indice de revisión de precio aplica al contrato.
El indice se aplica por contrato
Hay que tipar los índices
Permitir que un índice no hay que grabar la fecha de fin de vigencia

## Informe básico
Contrato, descripción, CIF, Descripción, datos revisión (VKmr, Vkmr-1, X, IndRev, C, Tt-1, Tt, fecha vigencia inicio) y sin fin de vigencia.

1. Item 1
1. Item 2
1. Item 3
   1. Item 3a
   1. Item 3b
