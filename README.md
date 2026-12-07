# Tarea 11 · Configuración y Carga de Datos en Odoo 19 — ParguelaPlus S.L. Continuación de la tarea 13

## 1. Ejercicio 1 · Dependencias

Módulos instalados automáticamente al instalar únicamente **Facturación** (`account`):
* `account`, `analytic`, `base`, `base_import`, `base_setup`, `bus`, `contacts`, `digest`, `iap`, `iap_mail`, `mail`, `onboarding`, `payment`, `phone_validation`, `portal`, `product`, `resource`, `sms`, `uom`, `web`, `web_editor`, `web_tour`.

![Facturación instalada](capturaTarea11/moduloFacturacion.png)
![Facturación instalada](capturaTarea11/facturacionInstalada.png)
![Ventas instalada](capturaTarea11/ventas.png)
![Compras instalada](capturaTarea11/compras.png)
![Inventario instalada](capturaTarea11/inventario.png)
![Contactos instalada](capturaTarea11/contactos.png)


---

## 2. Ejercicio 2 · Configuración

![Datos de la empresa](capturaTarea11/configuracionCompañiaParguelaPLus.png)
![Logo de la empresa](capturaTarea11/LogoEmpresa.png)
![Comprobacion de la empresa](capturaTarea11/comprobacionEmpresa.png)
![Ajustes de facturación y opciones contables](capturaTarea11/opcionesContabilidad.png)
![Diario de banco con IBAN](capturaTarea11/Banco.png)
![Diario de banco con IBAN](capturaTarea11/creacionCuentaBancaria.png)

---

## 3. Ejercicio 3 · Importación

* **Orden de carga:** 1. Etiquetas de contacto (`res.partner.category`) → 2. Empresas y autónomos (`res.partner`) → 3. Personas de contacto (`res.partner`) → 4. Categorías de producto (`product.category`) → 5. Productos (`product.template`) → 6. Ajustes manuales (unidad *Horas* en `SV-001`, paquete `KIT-001` y posiciones fiscales).
* **Errores encontrados y solución:**
NIF sin prefijo `ES`:* Añadido prefijo `ES` y país `España`.
Autónomos mezclados con empresas:* Columna `is_company` configurada en `False` para autónomos y `True` para sociedades.
Uno de los errores que me he encontrado, es que al momento de validar la importación no me dejaba, ya que
el excel es estricto con los espacios o carácteres que se le añadan de más, el campo tiene que coincidir


![Creacion de datos ](capturaTarea11/creacionDatos.png)

![Datos de Empresa excel](capturaTarea11/DatosEmpresaCalc.png)
![Datos de Empresa validado](capturaTarea11/DatosEmpresaValido.png)
![Datos de Personas excel](capturaTarea11/DatosPersonasContac.png)
![Datos de Personas valido](capturaTarea11/DatosPersonasValid.png)
![Datos de Personas importado](capturaTarea11/DatosPersonasImportado.png)
![Datos de Productos excel](capturaTarea11/DatosProductoCalc.png)
![Datos de Productos valido](capturaTarea11/DatosProductosValid.png)
![Datos de Productos importado](capturaTarea11/DatosProductosImportados.png)
![Datos de ProductoCategoria excel](capturaTarea11/DatosProductosCatego.png)
![Datos de ProductoCategoria valido](capturaTarea11/CategoriaProductoValid.png)
![Datos de ProductoCategoria importado](capturaTarea11/CategoriaProductoImportado.png)
![Producto con impuestos y proveedor](capturaTarea11/HoraSoporteTecnicoUnidades.png)

---

## 4. Ejercicio 4 · Numeración

![Lista correlativa F2026-0101 a F2026-0106](capturaTarea11/TotalDeFacturasEmitidas.png)

---

## 5. Ejercicio 5 · Facturas

* **Duplicado previo de la base de datos:** Realizado antes de confirmar la primera factura (`real_antes_facturas`).

![Duplicado previo de la base de datos](capturaTarea11/RealDuplicado.png)
![Factura en PDF](capturaTarea11/FacturaImprimida.png)
![Facturas](capturaTarea11/facturaF2026-0101.png)
<img width="1847" height="755" alt="imagen" src="https://github.com/user-attachments/assets/bd388776-29f7-4b6a-9daa-976dbc8005f9" />

![Factura intracomunitaria](capturaTarea11/FacturaTecnologiaDoMinho.png)
![Facturas](capturaTarea11/facturaAcademiaCastelao.png)
![Facturas](capturaTarea11/FacturaHotelRiaDeArousa.png)
![Facturas](capturaTarea11/FacturaClinicaDentalMiramar.png)


--- 
# Facturas recibidas

![Factura recibidas](capturaTarea11/FacturaRecibidaInfodistribucionGa.png)
![Factura recibidas](capturaTarea11/FacturaRecibidaInmobilariaBouzas.png)
![Factura recibidas](capturaTarea11/FacturaRecibidaLicenciasAtlantico.png)
![Factura recibidas](capturaTarea11/FacturaRecibidaTelecomunicaciones.png)
![Factura recibida con retención IRPF](capturaTarea11/FacturaRecibidaMartaGomez.png)
![Lista de facturas recibidas con referencias](capturaTarea11/FacturasDeProveedores.png)
---

## 6. Ejercicio 6 · Exportación y verificación

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| **Clientes** | `[8]` | **8** | **0** — Sin diferencias. |
| **Proveedores** | `[5]` | **5** | **0** — Sin diferencias. |
| **Personas de contacto** | `[12]` | **14** | **+2** — Registros internos por defecto de Odoo (`Administrator` y `Simplified Invoice Partner (ES)`). |
| **Productos** | `[14]` | **14** | **0** — Sin diferencias. |
| **Facturas emitidas** | **6** | **6** | **0** — Sin diferencias. |
| **Facturas recibidas** | **5** | **5** | **0** — Sin diferencias. |

* **Verificación adicional:** Comprobados campo a campo 3 contactos al azar y verificada la suma total de facturas emitidas **10.507,25 €**
* **Exportación para gestoría:** Guardada en `datos/exportacion/` sin compatibilidad de importación y solo con los campos contables necesarios

![Exportación Facturas Emitidas](capturaTarea11/ExportacionFacturasEmitidas.png)
![Exportación Facturas Recibidas](capturaTarea11/ExportacionFacturasRecibidas.png)
![Exportación Proveedores](capturaTarea11/ExportacionProveedores.png)
![Exportación Clientes](capturaTarea11/ExportacionClientes.png)
![Exportación Contactos](capturaTarea11/ExportacionContactos.png)
![Exportación Productos](capturaTarea11/ExportacionProductos.png)
![Exportación para gestoría](capturaTarea11/ExportacionFacturaGestoria.png)

---

## 7. Ejercicio 7 · Módulo adicional

* **Módulo elegido:** **Proyectos** (`project`).
* **Por qué frente a los otros:** "ParguelaPlus S.L." presta servicios técnicos y mantenimientos periódicos a empresas, incluye tableros Kanban, etapas, tareas, plazos y tareas recurrentes
* **Datos introducidos:** Proyecto `Mantenimiento informático - Clínica Dental Miramar S.L.` con etapas (`por hacer`, `en curso`, `hecho`) y 3 tareas reales ("Copia de seguridad mensual", "Actualización de antivirus" y "Revisión de red").

![Proyecto](capturaTarea11/ProyectoModulo.png)
![Proyecto y tareas reales](capturaTarea11/ProyectoTareas.png)

---

## 8. Copia final

* **Fichero entregado en aula virtual:** `[real_edwyn_2026-11-30.zip]`
* **Fecha:** 30/11/2026

![Copia de seguridad final](capturaTarea11/BackupBasesDeDatos.png)

---

## 9. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 30/11/2026 | No se ven las cuentas contables en categorías | Permiso contable oculto en Community | Activar Mostrar todas las funciones contables en el usuario |
| 30/11/2026 | No se aplica el recargo del 5,2 % a "Ferretería O Castro". | Posición fiscal sin detección automática. | Marcar "Detectar automáticamente" en la posición fiscal |
| 30/11/2026 | No validación de importaciones (Mayorista, Minorista etc...) | Odoo es estricto con los separadores y mismo texto | Corregir los espacios puestos y copiar el nombre original |
---

## Tarea 13. Continuación

**Duplicación de la base real**

<img width="1052" height="579" alt="imagen" src="https://github.com/user-attachments/assets/62ae2d1d-b1a9-493e-a2b9-b0b818003f89" />

**Paso 2 activaciones**

<img width="686" height="201" alt="imagen" src="https://github.com/user-attachments/assets/38e3972d-c471-40e4-b1de-b5f9105fa987" />
<img width="686" height="201" alt="imagen" src="https://github.com/user-attachments/assets/b1f280a0-e699-4bde-b031-8fcdf5da287a" />
<img width="686" height="201" alt="imagen" src="https://github.com/user-attachments/assets/ca54f9af-9e52-4b11-9663-c6158a23fc4d" />

**Paso 3 almacenes**

<img width="1102" height="230" alt="imagen" src="https://github.com/user-attachments/assets/d2ef0869-0468-4245-91a5-26783794664d" />
<img width="967" height="555" alt="imagen" src="https://github.com/user-attachments/assets/2e24fcfb-3c9a-4a9d-b39c-c853a48eb0cd" />


<img width="1213" height="688" alt="imagen" src="https://github.com/user-attachments/assets/f9ff4b40-7a79-4e30-a630-f292a4a55500" />

**Paso 4 Preparar portátiles**

Comprobación de casilla rastrear inventario
<img width="967" height="555" alt="imagen" src="https://github.com/user-attachments/assets/eddf5241-b99e-4500-b885-9bf59891b741" />
<img width="967" height="555" alt="imagen" src="https://github.com/user-attachments/assets/17dc5570-52b0-4b65-8bda-2cb2729b01e7" />

**Inventario inicial**
<img width="1852" height="688" alt="imagen" src="https://github.com/user-attachments/assets/c4044e26-7b4f-4e29-9369-bbd0177895e5" />
<img width="1852" height="688" alt="imagen" src="https://github.com/user-attachments/assets/8db24cce-2c79-4451-b891-1b5b19903585" />

## Cobros y pagos

Factura F2026-0101
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/7e03b9be-9d6f-4aa9-a8e1-9188b9fec1ee" />
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/351b2f59-b186-49c5-9d33-afcd51f1021e" />

Factura F2026-0102
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/010e470c-54b4-4fbf-a32f-e90c7b8f9e75" />
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/3b7447c8-2982-4fac-8388-7e0d8e5ae3c5" />

Factura F2026-0104
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/4e1ea3dd-f5cc-4ac9-8c7a-98c4b79b5783" />
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/1bd300e6-89a7-4f13-a01d-f1b9333eb425" />

**Paso 2**

Factura F2026-0103
<img width="1852" height="799" alt="imagen" src="https://github.com/user-attachments/assets/26bc8284-1a42-433b-bb6f-e760fddc0b3d" />
<img width="1852" height="903" alt="imagen" src="https://github.com/user-attachments/assets/1dc5be18-5f1f-45ee-a880-06869d7f2328" />

**Paso 3**

Factura de proveedores

Factura ID-77812
<img width="1852" height="903" alt="imagen" src="https://github.com/user-attachments/assets/c37e2d51-4e33-48e9-bce1-75a7d042015a" />
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/b303ba7d-880c-4f9e-8a45-27b920d71d72" />

Factura LA/2026/0458
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/68941b22-6f59-4c4b-afa3-2651a38fb31a" />
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/ff9afb24-204a-4b5e-8dc7-e395ecc58299" />

Factura TV-26-10-0093
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/7393a3a6-aa86-4502-ad24-aacf053fdc19" />
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/eea5a179-360f-49fd-9a1e-099c0b0afc1a" />

Factura AL-2026-10
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/18dcdf21-d43b-49b0-bcc9-d205b837ed22" />
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/a68dc545-fc52-40d7-9bce-d6da9673ca64" />

**Paso 4 comprobar**

Ficha clientes
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/8797cfaa-6443-4e4f-b234-71e185b2a35d" />

Ficha proveedores
<img width="1852" height="924" alt="imagen" src="https://github.com/user-attachments/assets/243e2f5d-3cff-45a6-bbfe-1e68193c3beb" />

Para activar la columna importe adeudador le di al filtro:

<img width="65" height="78" alt="imagen" src="https://github.com/user-attachments/assets/96055042-0d45-4479-8345-27352831547f" />
<img width="448" height="399" alt="imagen" src="https://github.com/user-attachments/assets/25bc1ccd-5bbb-4343-8bbd-ac9524d8cf6b" />

## Ciclo de compra con número de serie

**Paso 1**
<img width="1849" height="762" alt="imagen" src="https://github.com/user-attachments/assets/444d8d05-d2ee-4bb9-8463-dd8323062afd" />
<img width="989" height="572" alt="imagen" src="https://github.com/user-attachments/assets/36a39d9e-d0ce-4f5f-a628-c5c476f1df43" />
<img width="1849" height="769" alt="imagen" src="https://github.com/user-attachments/assets/6ccfc988-b3e8-4a1b-9671-698a9e90adba" />

**Paso 2 recepción**

Validación
<img width="1849" height="769" alt="imagen" src="https://github.com/user-attachments/assets/f8793bef-57fc-41db-95ce-3a108fea8fc3" />

**Paso 3 Factura del proveedor y pago**

<img width="1849" height="927" alt="imagen" src="https://github.com/user-attachments/assets/da710135-44f1-49f9-9ad3-de8baf952d61" />

Pagado
<img width="1849" height="927" alt="imagen" src="https://github.com/user-attachments/assets/89376648-a88b-48a4-9d45-5effe63497e8" />


## Venta con entrega parcial

Campos
<img width="1849" height="927" alt="imagen" src="https://github.com/user-attachments/assets/268f0814-c6c4-4255-a333-60f6aac19290" />
<img width="1334" height="600" alt="imagen" src="https://github.com/user-attachments/assets/fe22eda0-ed7a-4d1d-ba45-3de126164b6c" />
<img width="1473" height="818" alt="imagen" src="https://github.com/user-attachments/assets/1f7f7e94-769f-47a9-a32d-61af2af07dfb" />
(corección de cantidades)


**Paso 2 - Entregar solo 2**

Operaciones detalladas
<img width="1473" height="818" alt="imagen" src="https://github.com/user-attachments/assets/1c4f1261-5a00-4f71-99d6-bf38c62f55ee" />
<img width="1473" height="818" alt="imagen" src="https://github.com/user-attachments/assets/a2f28663-7947-4f3a-8e17-940e4f6370ea" />
(tuve que cancelar el antiguo albarán)

Entrega parcial creada
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/48b03177-f613-4bbf-b699-23add1e5ff19" />
Comprobaciones
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/89a78c34-ad66-4467-8eb1-ee9dc29d50b2" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/588b9665-a3c9-4aa2-9f26-da82f0febd09" />

**Paso 3 - Factura lo entregado**

Creación de factura
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/1ef5fe5a-bcc2-4911-b0ac-9104b7177c58" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/1973b7c2-0c05-4edc-a013-4914dc69387e" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/cea6ee50-0ba6-4e19-b3ab-d08a4baf6a43" />

Registrar pago
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/87a67825-0de0-4688-8396-c5b1e55608da" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/27f0b07d-d488-4609-927a-8add2e91b940" />

**Paso 4 - Completar el pedido**

Factura de la unidad restante
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/3da94cd6-8d85-41a8-b141-a6422b077ba5" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/66a04f03-d060-43d5-9b33-5bcbd431f375" />

Registrar pago
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/94e0e7d5-2c9c-4fea-8336-5fc4e92c77a5" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/471927a6-54e4-444f-a63d-37bc9f947719" />

**Paso 5 - Rastreabilidad**
Trazabilidad
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/90e06638-c978-4bf7-818e-ca7fa57da389" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/976220c6-3405-4f43-8018-b1f4ea8dfaa5" />

## Traslados entre almacenes

**Paso 1 - Crear el traslado**

<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/d15bf38d-0430-411d-933b-c4dfc7142645" />

**Paso 2 - La furgoneta solo lleva cinco**

Cambiar cantidad por cinco
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/e9ac9eb0-cb8c-408a-8df6-ae5216e877c9" />

Entrega parcial
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/5cd3cee8-8e83-40bd-906d-1afd8bf8372f" />

Validación de la entrega pendiente
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/d9c90dbe-b873-4e40-854b-bcb1336c5828" />

**Paso 3 - Comprobar las existencias**

Comprobación de unidades y ubicación
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/1fa019b3-8276-4522-9a65-92b8331015e5" />


## Productos con variantes

**Paso 1 - El atributo**

Creación del atributo
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/cf9f7b29-ba5b-479a-80ec-4f00bf7d752d" />

**Paso 2 - El producto**

Creación producto funda portátil
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/b09fe84a-41a6-4c3c-ae95-a3da9ee54e1e" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/69b31c20-e13c-439c-9aac-7dee34ed4b23" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/a6a1928e-8fa5-4841-a51a-8df2bfa94124" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/f2ff0408-908f-4c91-86df-d6dc2e9272a1" />

Comprobación botón `Variante`

Tamaño 14
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/1a6fcc10-9272-405d-b8af-837e7e9c53c4" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/d8f74fc3-215d-4925-8831-2ec421aaa053" />

Tamaño 15
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/5554ed83-db5d-4184-a454-08ff1b760dae" />

Actualización `Variante`
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/90291717-2771-4f36-bdfa-773ff7bf7d44" />

**Paso 3 - Probarlo**

Creación de presupuesto para Academia Castelao
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/7987ece7-1ed7-4072-961d-84f1c467fc4e" />
<img width="1861" height="826" alt="imagen" src="https://github.com/user-attachments/assets/bbbfd77a-dc20-48f4-bc76-ea0b9496e984" />

## 9. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 30/11/2026 | No se ven las cuentas contables en categorías | Permiso contable oculto en Community | Activar Mostrar todas las funciones contables en el usuario |
| 30/11/2026 | No se aplica el recargo del 5,2 % a "Ferretería O Castro". | Posición fiscal sin detección automática. | Marcar "Detectar automáticamente" en la posición fiscal |
| 30/11/2026 | No validación de importaciones (Mayorista, Minorista etc...) | Odoo es estricto con los separadores y mismo texto | Corregir los espacios puestos y copiar el nombre original |
| 07/12/2026 | Problema al crear el inventario físico | No se aplicaba el cambio | Poner usuario: Administrador |

---

## 10. Declaración de uso de IA

* **Herramienta:** Gemini
* **Uso:** Consulta de opciones específicas de Odoo 19 Community y estructuración del README
* **Cambios realizados:** Ejecución manual de todas las configuraciones, preparación de CSVs, importaciones, facturación, capturas y generación del backup en el entorno local. Para la
* Tarea 13, no se ha utilizado IA
