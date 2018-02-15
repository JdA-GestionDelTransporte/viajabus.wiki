Recopilación de ideas y conceptos relacionados con la funcionalidad de revisión de tarifas.

Por ahora lo que tenemos está centrado en la descripción funcional de la revisión unitaria de tarifas.

### ToC
1. [Definiciones](#definiciones)
1. [Descripción revisión unitaria](#descripción-revisión-unitaria)
1. [Tipo de índice `Revisión de precios`](#tipo-de-índice-revisión-de-precios)
1. [Informe básico de tarifas](#informe-básico-de-tarifas)

***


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

[⇡ Ir a ToC](#toc)


# Descripción revisión unitaria
_(descripción provisional basada en la propuesta EVS_VIAJABUS_Cálculo_Revisión_Tarifas_v01r03_SE.odt)_

1. Desde un contrato llegamos a la pantalla de Listado de tarifas del contrato:
![Revisión de tarifas del contrato](images/Revisión-de-tarifas/listado-tarifas-contrato.png)
   1. Esta pantalla muestra la relación / historia de tarifas ordenadas por fecha.
   1. Indica si una tarifa es _Tarifa base_. Sólo puede haber una tarifa base.
   1. Indica si una tarifa es _Extraordinario_ u _Ordinaria_ en cuyo caso reseña si corresponde a datos calculados por el sistema o ajuste manual (_Datos teóricos Sí / No_).
   1. Una tarifa extraordinaria, con el botón lupa, visualiza los datos de auditoría.
   1. Lupa en una ordinaria muestra los datos de cálculo y auditoría.
   1. Se puede cambiar el indicador de Tarifa base. Al guardar cambios si hay más de una tarifa base se muestra aviso de error.
   1. Se puede editar el importe de una tarifa extraordinaria.
   1. Se pueden editar las fechas de inicio y fin de vigencia de las tarifas existentes, teniendo en cuenta:
      1. No se admiten solapes de fechas entre tarifas.
      1. No puede haber más de una tarifa sin fecha de fin de vigencia.
      1. Se permite la existencia de _huecos_ entre las fechas de las diferentes tarifas.
      1. Debe existir una tarifa vigente a la fecha en que se realiza la edición.
   1. Se pueden suprimir tarifas siempre que haya una vigente a la fecha de la acción.
   1. Al modificar una tarifa o suprimirla, se actualizan los datos de auditoría.
   1. Según [Revisión de tarifas. Campo comentarios](https://github.com/JdA-GestionDelTransporte/viajabus/issues/42), existe un campo en la tarifa para comentarios, que se muestra en esta pantalla y que se puede editar.

1. Con [_Nuevo_] se crea una tarifa extraordinaria.

1. Con [_Revisar Tarifa Ordinaria_] se crea una tarifa ordinaria:
![Cálculo de revisión de tarifas](images/Revisión-de-tarifas/cálculo-revisión-tarifas.png)
   1. Tiene que existir una tarifa base. Este campo no es editable.
   1. Hay que indicar una fecha de inicio de vigencia.
   1. Los campos viajeros-kilómetros se cargan con los valores existentes en el sistema. Se pueden editar.
   1. ` ΔIPCmedio ` se obtiene del índice de revisión vinculado al contrato y vigente a fecha de vigencia de la tarifa. Es editable.
   1. Por defecto la tarifa se marca como base.
   1. La tarifa resultante se calcula a partir del resto de valores. No es editable.
   1. [_Calcular_] re-calcula la tarifa resultante.
   1. [_Guardar_] crea la nueva tarifa:
      1. Si hay una tarifa vigente la cierra al día anterior de la nueva tarifa **Sin afectar a sus datos de auditoría**.
      1. Si es tarifa base, desmarca cualquier otra tarifa base existente. **Sin afectar a sus datos de auditoría**.
   1. Según [Revisión de tarifas. Campo comentarios](https://github.com/JdA-GestionDelTransporte/viajabus/issues/42), existe un campo en la tarifa para comentarios.
   1. En [Revisión tarifa ordinaria. Operatoria](https://github.com/JdA-GestionDelTransporte/viajabus/issues/43), se describe el funcionamiento general de esta pantalla.

1. Pantalla consulta datos de cálculo de tarifa ordinaria:
![Consulta de datos de cálculo de revisión de tarifas](images/Revisión-de-tarifas/consulta-datos-cálculo-revisión-tarifas.png)
   1. Todos los campos son de consulta. No se pueden editar.
   1. Para modificar una tarifa ordinaria se debe borrar y crear una nueva.

[⇡ Ir a ToC](#toc)


# Tipo de índice `Revisión de precios`
Hemos detectado que para la revisión de tarifas, el valor del índice a aplicar durante el cálculo de una revisión ordinaria es diferente en función del contrato y el tiempo.

Más detalles en [Evolucionar la gestión de índices - Crear tipos - Vincular a contratos](https://github.com/JdA-GestionDelTransporte/viajabus/issues/39)

[⇡ Ir a ToC](#toc)


# Informe básico de tarifas
Definimos un informe básico de tarifas existentes en el sistema, sin filtros, que genera una hoja de cálculo con las siguientes columnas:
* Código de contrato
* Descripción del contrato
* CIF empresa
* Descripción empresa
* Fecha inicio vigencia tarifa
* Fecha fin vigencia tarifa
* Comentario tarifa
* Importe tarifa (` Tt `)
* Tipo tarifa (ordinaria / extraordinaria)
* Tarifa base (Si / No)
* Cálculo editado (Si / No)
* Campo tarifa base (` Tt-1 `)
* Coeficiente de renovación (` C `)
* Índice de revisión (` IndRev `)
* Evolución Kms (` X `)
* Viajeros-kilómetros (` VKmr `)
* Viajeros-kilómetros anterior (` VKmr-1 `)
* Auditoría usuario
* Auditoría fecha
* Auditoría acción

Más detalles en [Informe básico de tarifas](https://github.com/JdA-GestionDelTransporte/viajabus/issues/40)


[⇡ Ir a ToC](#toc)
