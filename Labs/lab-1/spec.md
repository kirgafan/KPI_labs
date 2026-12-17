# Spec - Прокат туристичного спорядження

Модель прокату "Споряджай": один пункт видачі й повернення; без платежів і перевезень.

## Сутності та атрибути

PK - ключ запису; FK - посилання; UK - унікальне значення. UUID - формат id; string - текст; decimal - число; timestamp - дата й час.

| Сутність | Атрибути |
| --- | --- |
| Customer - клієнт | id (UUID, PK); full_name (string); email (string, UK); phone (string) |
| PickupPoint - пункт | id (UUID, PK); name (string); address (string) |
| EquipmentType - тип | id (UUID, PK); name (string); description (string); daily_rate (decimal) |
| EquipmentItem - окремий предмет | id (UUID, PK); equipment_type_id (UUID, FK); inventory_code (string, UK); status (string); current_pickup_point_id (UUID, FK, nullable); repair_id (UUID, UK, nullable); repair_pickup_point_id (UUID, FK, nullable) |
| Tag - тег | id (UUID, PK); name (string, UK) |
| PickupClerk - працівник пункту | id (UUID, PK); full_name (string); pickup_point_id (UUID, FK) |
| Rental - оренда | id (UUID, PK); customer_id (UUID, FK); pickup_point_id (UUID, FK); starts_at (timestamp); due_at (timestamp); status (string) |
| RentalLine - позиція оренди | id (UUID, PK); rental_id (UUID, FK); equipment_item_id (UUID, FK); daily_rate_at_booking (decimal); returned_at (timestamp, nullable) |

Rental.status: reserved, active, closed, cancelled. EquipmentItem.status: ready, maintenance, retired - стан експлуатації. Ціни - грн; лише returned_at, current_pickup_point_id, repair_id і repair_pickup_point_id можуть бути порожніми.

Поточний пункт предмета - це місце, де він фізично перебуває. У предмета є 0 або 1 поточний пункт, у пункту - 0 або більше предметів. Предмет із порожнім полем недоступний для бронювання в жодному пункті. Видача, повернення й передача в ремонт змінюють поле під тим самим блокуванням, що й бронювання. Потреба в цьому полі виникла в завданні 3, коли перевірка доступності почала звірятися з фактичним місцем предмета; в ER я вніс його окремим комітом.

Відкрита передача в ремонт зберігається поруч із предметом: `repair_id` унікальний для чинної передачі, а `repair_pickup_point_id` фіксує пункт, звідки предмет передали й де його приймуть назад. Обидва поля порожні, коли предмет не в ремонті. Працівник пункту - окрема сутність: API перевіряє роль і пункт за серверною сесією працівника.

## Зв'язки словами

0..* означає жодного або кілька, 1..* - щонайменше один. Кількість 0..1 означає "жодного або один".

| Зв'язок | Перший об'єкт має | Другий об'єкт має |
| --- | --- | --- |
| R1 Customer - Rental | 0..* оренд | 1 клієнта |
| R2 PickupPoint - Rental | 0..* оренд | 1 пункт видачі |
| R3 EquipmentType - EquipmentItem | 0..* предметів | 1 тип |
| R4 Rental - RentalLine | 1..* позицій | 1 оренду |
| R5 EquipmentItem - RentalLine | 0..* позицій в історії | 1 предмет |
| R6 EquipmentType - Tag | 1..* тегів | 0..* типів |
| R7 PickupPoint - EquipmentItem | 0..* предметів зберігає | 0..1 поточний пункт |
| R8 PickupPoint - PickupClerk | 0..* працівників | 1 пункт роботи |

## Критерії прийняття

- C1: у схемі є всі 8 сутностей і поля з таблиці; назви та типи збігаються.
- C2: усі PK і FK - UUID. RentalLine.rental_id має той самий тип, що Rental.id; integer не приймається.
- C3: зв'язки відповідають R1-R8. Тип без тегів не приймається; для EquipmentType - Tag немає посередника.
- C4: поля мають окремі значення, модель у 3NF. Email лише в Customer; погоджена ціна й повернення - у RentalLine.
- C5: email, inventory_code і Tag.name унікальні. Пара (rental_id, equipment_item_id) у RentalLine не повторюється. Ціни > 0; погоджена ціна не змінюється після зміни каталогу.
- C6: due_at > starts_at, returned_at >= starts_at. Чинні бронювання предмета не перетинаються; неповернений предмет недоступний навіть після due_at. closed - після всіх повернень; maintenance/retired не видаються.
- C7: Mermaid erDiagram у model.mmd; рендер diagram.svg створено з нього. Є промпти, аудит і ADR; без SQL DDL/ORM.
