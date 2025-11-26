# Manual de uso del sistema web para estética

Este documento describe las pantallas principales del sistema web y cómo utilizarlas de manera eficiente. Cada sección incluye un mockup ilustrativo para familiarizarte con el diseño general y el flujo de trabajo.

## Login

📝 **Descripción breve**

Pantalla inicial donde el personal ingresa sus credenciales para acceder al sistema. Incluye recordatorios de métricas clave para llegar informado al panel principal.

🖼️ **Screenshot de la página**

![Mockup de Login](images/login.svg)

🎯 **¿Para qué sirve esta página?**

Validar la identidad de cada colaborador, habilitar la recuperación de acceso y asegurar que solo usuarios autorizados entren al panel operativo.

📌 **¿Qué contiene esta página?**

- Formulario de acceso con campos de correo electrónico y contraseña.
- Botón principal **Iniciar sesión**.
- Mensaje de error o indicación para recuperar el acceso.
- Panel lateral con indicadores rápidos: próximas citas, pagos pendientes, servicios más solicitados y alertas de stock.

🔄 **Flujo de uso**

1. El usuario ingresa su correo y contraseña.
2. Presiona **Iniciar sesión**.
3. Si las credenciales son válidas, el sistema redirige al **Dashboard**; de lo contrario, muestra el mensaje de error con opciones de recuperación.

## Dashboard

📝 **Descripción breve**

Visión general del desempeño diario de la estética: citas del día, facturación y alertas de servicio e inventario, organizada en tarjetas de resumen.

🖼️ **Screenshot de la página**

![Mockup de Dashboard](images/dashboard.svg)

🎯 **¿Para qué sirve esta página?**

Centralizar indicadores operativos en tiempo real y ofrecer accesos directos hacia las áreas de Citas, Pagos, Servicios e Inventario.

📌 **¿Qué contiene esta página?**

- Barra lateral de navegación con accesos a todos los módulos.
- Tarjetas de métricas rápidas: citas del día, facturación, satisfacción.
- Sección de agenda y actividad reciente con enlaces hacia citas, pagos y alertas de stock.
- Encabezado con título de página y fecha/turno actual.

🔄 **Flujo de uso**

1. Tras iniciar sesión, el usuario aterriza en el **Dashboard**.
2. Revisa los indicadores clave (citas, ventas, satisfacción).
3. Usa los accesos laterales o los enlaces en tarjetas para ir a Citas, Pagos, Servicios o Inventario según la tarea que necesite.

## Citas

📝 **Descripción breve**

Agenda operativa donde se programan, reprograman y controlan las citas en tiempo real por especialista, servicio y sala.

🖼️ **Screenshot de la página**

![Mockup de Citas](images/citas.svg)

🎯 **¿Para qué sirve esta página?**

Administrar la agenda diaria, verificar disponibilidad, mover horarios y registrar check-in/checkout de cada cliente.

📌 **¿Qué contiene esta página?**

- Filtros superiores por fecha, especialista, servicio y estado.
- Tabla con columnas: Cliente, Servicio, Especialista, Hora, Sala, Estado y Acciones.
- Acciones rápidas por fila: reprogramar, check-in, cancelar, pasar a sala, agregar nota.
- Botón principal **Nueva cita**.

🔄 **Flujo de uso**

1. El usuario selecciona filtros (p. ej., fecha y especialista) para acotar la agenda.
2. Revisa la tabla y usa las acciones correspondientes: confirmar, pasar a sala, cancelar o finalizar.
3. Cuando se necesita registrar una nueva reserva, presiona **Nueva cita**, completa los datos y guarda; la tabla se actualiza al instante.

## Pagos

📝 **Descripción breve**

Módulo financiero para registrar cobros, conciliar métodos de pago y descargar recibos asociados a cada cita o servicio.

🖼️ **Screenshot de la página**

![Mockup de Pagos](images/pagos.svg)

🎯 **¿Para qué sirve esta página?**

Controlar el estado de cada transacción, identificar pagos pendientes y generar comprobantes para los clientes.

📌 **¿Qué contiene esta página?**

- Barra de filtros por rango de fechas, método de pago, estado y especialista.
- Tabla con columnas: Ticket, Cliente, Servicio, Total, Método, Estado y Recibo.
- Acciones por fila: cobrar/conciliar, descargar recibo o marcar como pendiente.
- Botón **Registrar pago** para cobros manuales o fuera de cita.

🔄 **Flujo de uso**

1. El usuario ajusta filtros para revisar un periodo o método específico.
2. Identifica pagos pendientes en la tabla y ejecuta la acción **Cobrar** o **Conciliar** según corresponda.
3. Genera o descarga recibos y confirma que el estado cambie a pagado.

## Servicios

📝 **Descripción breve**

Catálogo central de los servicios que ofrece la estética, con detalles de duración, precio y especialistas asignados.

🖼️ **Screenshot de la página**

![Mockup de Servicios](images/servicios.svg)

🎯 **¿Para qué sirve esta página?**

Mantener actualizado el portafolio de servicios, controlar su disponibilidad y garantizar precios y tiempos correctos para la agenda.

📌 **¿Qué contiene esta página?**

- Filtros por categoría, duración, especialista y rango de precios.
- Lista/tabla de servicios con nombre, duración, precio, especialistas asignados y estado (activo/pausado).
- Acciones por servicio: editar información, activar/pausar, duplicar o eliminar.
- Botón **Nuevo servicio** para agregar ofertas adicionales.

🔄 **Flujo de uso**

1. El usuario consulta o filtra servicios por categoría o duración.
2. Ajusta datos (precio, tiempo, especialista) desde las acciones de cada servicio.
3. Agrega nuevos servicios con **Nuevo servicio** y define su disponibilidad inmediata.

## Inventario

📝 **Descripción breve**

Panel para controlar existencias de productos y consumibles utilizados en los servicios, con alertas de reposición.

🖼️ **Screenshot de la página**

![Mockup de Inventario](images/inventario.svg)

🎯 **¿Para qué sirve esta página?**

Monitorear stock, costos y puntos de reorden para evitar faltantes durante la operación diaria.

📌 **¿Qué contiene esta página?**

- Filtros por categoría, nivel de stock, proveedor y estado.
- Tabla con campos: Producto, Categoría, Stock, Punto de reorden, Costo, Estatus y Acciones.
- Indicadores visuales para niveles de stock: ok, bajo y crítico.
- Acciones: editar producto, registrar entrada/salida, generar orden de compra.
- Botón **Nuevo producto**.

🔄 **Flujo de uso**

1. Se aplican filtros para revisar insumos críticos o por proveedor.
2. El usuario revisa las alertas de bajo o crítico y ejecuta **Reordenar** o **Reabastecer** según el caso.
3. Registra entradas/salidas y actualiza costos; si un producto baja de su punto de reorden, el sistema lo marca como alerta hasta reponer.
