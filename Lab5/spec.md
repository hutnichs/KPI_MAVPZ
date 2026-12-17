1. Призначення та межі
Модель описує компоненти онлайн-зоомагазину, їхні    Provided   / Required -інтерфейси, залежності, доступ до даних і зовнішні інтеграції. Вона охоплює каталог, клієнтські й працівницькі операції, замовлення, оплату та обмін статусами доставки. Деталізація платіжного процесу відповідає Lab2–Lab4.

Усередині системи: Web UI, API/Application Backend, Catalog Service, Order Service, Payment Service, Delivery Integration, Payment Gateway Adapter, Scheduler, Data Access, PostgreSQL, Security Audit Log.

Зовні системи: Payment Gateway та Delivery Service API.

Не входить до моделі: OAuth/Identity, Email/SMS, email-сповіщення про доставку, резервування товарів до оплати, часткова оплата, зберігання карткових даних, 3-D Secure, antifraud, чарджбеки, фіскальні чеки, клієнтське скасування замовлення та ручне повернення коштів. Автентифікація клієнта в сценаріях Lab2 вважається вже виконаною.
2. Компоненти
Компонент Відповідальність Основні дані/межі
Web UI Сторінки каталогу, кошика/замовлення, відгуків та робочі екрани працівника, показує стан оплати, причину невдачі й кнопку повторуНе містить бізнес-правил оплати та не звертається до БД напряму
API / Application Backend Єдина серверна точка входу, маршрутизує запити UI до доменних сервісів Клієнт уже авторизований, механізм Identity не моделюється
Catalog Service Перегляд каталогу, товарів, категорій, зображень і тегів, операції каталогу працівника Product, Category, Supplier, Prod_Img, Tags, не змінює платіжні стани
Order Service Оформлення та читання замовлень, позицій, відгуків, надає суму/позиції замовлення Payment Service Orders, Order_Prod, Review, Review_Pet_Snapshot, Customer, Pet, Employee
Payment Service Перевірка правил оплати, створення Payment, обробка callback, переходи статусів, перевірка залишків і атомарне списання, запуск повернення Payment, Orders, Order_Prod, Product, бізнес-правила REQ-001–REQ-017
Payment Gateway Adapter Перетворює внутрішні команди на запити шлюзу та приймає callback, перевіряє HMAC-SHA256 до читання/зміни даних платежуНе зберігає PAN/CVV/expiry, TLS 1.3
Delivery Integration Обмін даними доставки: запит створення/отримання tracking number і прийом оновлень статусу від зовнішнього APIDelivery, жодних email-сповіщень
Scheduler Не рідше ніж раз на 30 секунд знаходить pending-платежі старші за 15 хвилин і переводить їх у failed/timeout у межах 60 секунд після порогуВикликає Payment Service, самостійно не реалізує бізнес-правила
Data AccessРепозиторії та транзакційний доступ до таблиць, ізоляція не нижче REPEATABLE READ, повтор serialization failure до 3 разів Відображає точні сутності, не є окремою БД
PostgreSQL 16+ Персистентне реляційне сховище обмеження цілісності та stock >= 0
Security Audit Log Зберігає записи безпеки для callback-відмов та конфліктів UTC timestamp, pay_id або позначка відсутності, HTTP-код, retention не менше 90 днів
3. Інтерфейси
Інтерфейс Тип Реалізація/споживач Призначення
ICustomerWeb Provided Web UI/Customer Перегляд каталогу, замовлення, оплата, відгуки
IEmployeeWeb Provided Web UI/Employee Керування каталогом, обробка й відправлення замовлень
IPetShopAPI Provided API Backend/Web UI HTTPS API для UI
ICatalogUseCases Provided Catalog Service/API Backend Читання й адміністрування каталогу
IOrderUseCases Provided Order Service/API Backend Замовлення, позиції, відгуки, читання даних замовлення
IPaymentUseCases Provided Payment Service/API Backend Початок/повтор оплати, отримання стану
IDeliveryUseCases Provided Delivery Integration/API Backend та Order Service Ініціювання/оновлення доставки
IOrderPaymentData Required Payment Service → Data Access Читання Orders, Order_Prod та суми
IPaymentRepository Required Payment Service → Data Access Створення/оновлення Payment, пошук за pay_id
IInventoryRepository Required Payment Service → Data Access Атомарна перевірка та списання Product.stock
IOrderRepository Required Order Service → Data Access Операції Orders та Order_Prod
ICatalogRepository Required Catalog Service → Data Access Операції каталогу
IDeliveryRepository Required Delivery Integration → Data Access Читання/оновлення Delivery
ITransactionManager Required Domain Services → Data Access Транзакції та повтор serialization failure
IPaymentGateway Required Payment Gateway Adapter → Payment Gateway createPaymentRequest, refundPayment
IPaymentCallback Provided Payment Gateway Adapter / Payment Gateway paymentCallback, refundCallback
IDeliveryProvider Required Delivery Integration → Delivery Service API Зовнішній API логістики
IDeliveryWebhook Provided Delivery Integration / Delivery Service API Вхідні повідомлення про статус доставки
ISchedulerJobs Required Scheduler → Payment Service Обробка прострочених pending платежів
ISecurityAuditWriter Required Payment Gateway Adapter → Security Audit Log Запис подій 401/404/409 та потрібних security events
4. Залежності та правила взаємодії
1. Web UI → API Backend, прямого доступу UI до Data Access/PostgreSQL немає.
2. API Backend → Catalog Service, Order Service, Payment Service, Delivery Integration.
3. Payment Service → Payment Gateway Adapter для запитів оплати/повернення зворотні повідомлення входять через IPaymentCallback.
4. Payment Service → Data Access у межах транзакцій. Перевірка наявності всіх товарів і списання stock - неподільна операція.
5. Успішний callback може бути прийнятий для pending або failed із причиною timeout. Для success при Orders.status = new і достатньому stock транзакція встановлює Payment.status = paid, Orders.status = paid і зменшує stock. Якщо stock недостатній - Payment.status = paid, Orders.status = cancelled, stock не змінюється, після commit ініціюється повне повернення.
6. Якщо замовлення вже не new, успішний платіж стає paid, замовлення й stock не змінюються, після commit ініціюється повне повернення.
7. declined для pending переводить Payment у failed із причиною declined, замовлення лишається new.
8. Timeout: 15 хвилин від створення Payment, Scheduler запускається кожні 30 секунд, перехід у failed/timeout - не пізніше 60 секунд після порогу.
9. Підпис HMAC-SHA256 перевіряється до будь-якого читання/модифікації платіжних даних. Невалідний підпис - HTTP 401, невідомий платіж - 404, суперечливий перехід - 409, коректний дубль - 200 без змін.
10. Паралельні success для різних платежів, що претендують на останній товар, серіалізуються транзакційним доступом, stock не може стати від'ємним (REQ-017, NFR-010).
11. Delivery Integration взаємодіє лише з Delivery Service API та таблицею Delivery. Email/SMS ідентичності та сповіщень немає.
12. Зовнішні канали - HTTPS/TLS 1.3. Карткові реквізити не надходять у сховище PetShop і не записуються в журнали.
5. Узгодженість із моделлю даних Lab1
Data Access відображає сутності й назви Lab1 без перейменування:
- Customer, Pet, Product, Prod_Img, Category, Supplier, Tags, Orders, Order_Prod, Delivery, Payment, Review, Review_Pet_Snapshot, Employee.
- Рольові FK added_by, processed_by, shipped_by посилаються на Employee.empl_id.
- Order_Prod містить quantity і price_at_purchase, Review_Pet_Snapshot зберігає знімок атрибутів Pet.
- Чисті M:N Customer–Product (wishlist) та Product–Tags не отримують нових асоціативних таблиць.
- У моделі не додаються таблиці для карток, користувацьких облікових даних, email-повідомлень чи резервів товару.
6. Вимірювані нефункціональні обмеження
- До 500 одночасних активних користувачів, до 50 платежів/год, до 5 callback/с.
- Каталог: ≤1,5 с для 95% запитів, початок оплати до redirect: ≤2 с для 95%, callback: <500 мс для 99%.
- HTTPS/TLS 1.3, HMAC-SHA256 із секретом ≥32 байтів.
- PostgreSQL ≥16, REPEATABLE READ або вище, повтор serialization failure до 3 разів.
- Доступність backend і БД ≥99,5% за календарний місяць з визначеним у Lab2 винятком планового обслуговування.
- Scheduler: інтервал ≤30 с, security log: UTC, pay_id/позначка відсутності, HTTP-код, зберігання ≥90 днів.
- UI українською, UTF-8, адаптивність та браузерна підтримка згідно NFR-008.
