# Tarea 11 · Configuración y Carga de Datos en Odoo 19 — ParguelaPlus S.L.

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









## 10. Declaración de uso de IA

* **Herramienta:** Gemini
* **Uso:** Consulta de opciones específicas de Odoo 19 Community y estructuración del README
* **Cambios realizados:** Ejecución manual de todas las configuraciones, preparación de CSVs, importaciones, facturación, capturas y generación del backup en el entorno local
