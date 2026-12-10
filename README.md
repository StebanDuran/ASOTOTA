<<<<<<< HEAD
# 🥛 SGA-ASOTOTA — Sistema de Gestión Lechera y Comercialización

Sistema de información integral (móvil y web) diseñado para automatizar la recolección diaria de leche en campo, el control de rutas, la gestión de inventario de insumos y las liquidaciones quincenales de la asociación **ASOTOTA** (Tota e Iza, Boyacá).

---

## 📖 ¿De qué trata el proyecto?

**SGA-ASOTOTA** es una solución tecnológica con arquitectura cliente-servidor y respaldo en la nube que reemplaza el manejo manual de planillas físicas y hojas de cálculo compartidas en el acopio y comercialización de aproximadamente **3.800 litros diarios de leche cruda** provenientes de **206 productores** locales.

El sistema cuenta con una **aplicación móvil con soporte Offline** (pensada para zonas de páramo sin cobertura de red) donde los recolectores registran los litros en tiempo real bajo un esquema de **registro único inmutable**, sincronizando los datos automáticamente al recuperar conexión. Por otro lado, ofrece un **panel administrativo web** donde se gestionan tarifas diferenciadas (Asociados y Afiliados), ventas de concentrados/insumos y el cálculo automático de pagos quincenales con emisión de comprobantes en PDF.

---

## 🎯 ¿Por qué se desarrolla? (Problemática y Justificación)

Actualmente, la operación diaria de la asociación presenta cuellos de botella críticos derivados del uso de hojas de cálculo sin control de acceso y registros en papel:

* **Pérdida y manipulación de datos:** El uso de archivos compartidos con permisos abiertos provoca el borrado accidental de planillas, descuadres de cuentas y conflictos por modificaciones no autorizadas.
* **Falta de conectividad en campo:** Las rutas de recolección operan en zonas rurales y de páramo desde las 6:00 a.m. sin señal móvil estable, retrasando la consolidación de datos hasta el cierre del día.
* **Cierres y liquidaciones lentas:** El cálculo quincenal (cortes del 1 al 15 y del 16 al 30/31) para 206 ganaderos, sumado al cruce manual de descuentos por compra de concentrados e insumos, consume demasiado tiempo operativo y es propenso a errores humanos.
* **Falta de trazabilidad para el productor:** Los ganaderos no cuentan con un canal directo para consultar sus entregas diarias, verificar precios vigentes o reportar observaciones de forma transparente.

**Objetivo:** Garantizar la integridad, disponibilidad y trazabilidad de la información mediante controles por roles, operación sin conexión y automatización contable.

---

## 🧩 Módulos Establecidos

El sistema está diseñado bajo una **arquitectura modular** que permite escalar futuras integraciones (como control de calidad de laboratorio o reportes para plantas de acopio como Agronit):

1. **👥 Gestión de Usuarios y Roles:**
   * Registro, autenticación y control de permisos diferenciados: **Administrador** (control total y auditoría), **Recolector** (registro único en campo) y **Proveedor/Productor** (consulta de historial y envío de observaciones sin edición).
   * Gestión de hojas de vida de los 206 productores (asociados y afiliados), datos bancarios y resguardo digital de documentos (cédula en PDF) bajo cumplimiento de la Ley 1581 de 2012.
2. **🚚 Gestión de Rutas de Recolección (Modo Offline):**
   * Parametrización y ordenamiento secuencial de las rutas principales (**Ruta Páramo** y **Ruta Pequeña**).
   * Captura rápida de litros en campo desde dispositivos móviles Android de gama baja sin necesidad de internet, con almacenamiento local y sincronización automática en segundo plano.
3. **🛒 Gestión de Compras (Acopio de Leche):**
   * Registro diario de leche adquirida por productor y ruta.
   * Bloqueo de edición tras el registro inicial (solo el Administrador puede anular bajo trazabilidad) y gestión centralizada de tarifas variables por litro.
4. **📦 Gestión de Productos e Inventario:**
   * Control de existencias en bodega de concentrados e insumos agropecuarios vendidos a los ganaderos.
5. **💰 Gestión de Ventas:**
   * Registro de venta de insumos a productores (para descuento en nómina o contado) y control de comercialización de leche hacia compradores finales.
6. **🧾 Gestión Contable y Liquidaciones:**
   * Cálculo automático de cortes quincenales (litros entregados × tarifa vigente − descuentos por insumos).
   * Generación automática de tirillas/comprobantes de pago en PDF, registro de pagos (efectivo o transferencia) y notificación por correo electrónico.

---

## 👥 Equipo de Desarrollo (Integrantes)

Proyecto desarrollado por aprendices del **Servicio Nacional de Aprendizaje (SENA) — Centro Minero (Sogamoso, Boyacá)**:

* **Wilmer Esteban Durán Patiño**
* **Yeison Santiago Murcia Velásquez**
* **Johan Sebastián Nossa Quiroga**
* **Juan Pablo Aranguren Vargas**

=======
# proyecto asotota
### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero
>>>>>>> 3f26aa8741f000bfb74327357168a1c258c1abb3
**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)  
**Ficha:** `3490984`  
**Grupo:** `1`

---

## 📋 Reglas de Negocio Clave

* **Inmutabilidad de registros (`RN-03`):** Un registro de litros sincronizado no puede ser eliminado ni alterado por recolectores o productores; cualquier ajuste requiere anulación auditada por el Administrador.
* **Cierres quincenales bloqueados (`RN-01`):** Una vez cerrado un periodo de liquidación, los litros y precios históricos quedan bloqueados contra modificaciones.
* **Tarifas diferenciadas (`RN-02`):** Los cambios de precio por litro aplican únicamente para periodos futuros, respetando la distinción entre productores *Asociados* y *Afiliados*.
* **Validación por ruta (`RN-04`):** Cada recolector solo puede registrar entregas de los productores asignados a su ruta diaria.