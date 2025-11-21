
<img width="357" height="697" alt="Captura de pantalla 2025-11-20 200736" src="https://github.com/user-attachments/assets/07ef4e2c-251c-4df5-addd-584cec14a113" />


### Explicación del diagrama de clases

Clases principales:
- **Cliente**
  - Atributos: id, nombre, email, telefono.
  - Responsabilidad: almacenar los datos del cliente y exponer operaciones CRUD.
- **Reserva**
  - Atributos: id, clienteId, servicioId, fecha, (precio opcional).
  - Responsabilidad: representar la reserva de un cliente a un servicio en una fecha concreta. Contiene lógica para crear/actualizar/eliminar reservas y calcular su precio.
- **Servicio**
  - Atributos: id, nombre, precio.
  - Responsabilidad: describir el servicio ofrecido (nombre y precio), y operaciones CRUD.

Relaciones:
- Un **Cliente** puede tener 0..* **Reservas** (uno a muchos).
- Un **Servicio** puede estar asociado a 0..* **Reservas** (uno a muchos).
- Cada **Reserva** referencia exactamente un Cliente y un Servicio.

Uso:
- En el backend, estas clases/entidades se mapean a colecciones/tablas (o a estructuras en memoria) y los controladores (`clientes.controller.ts`, `reservas.controller.ts`, `servicios.controller.ts`) implementan la lógica de negocio para manipular instancias de estas clases.
