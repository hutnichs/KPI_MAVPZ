Питання: 
Виправ цей файл (текст файлу). Прибери зайвий перехід у клієнта і виправ логіку SetCancell

Відповідь:
Прибрав зайву стрілку від ClickPay до ShowErr і виправив логіку після TxCheck -- "Ні": тепер Orders стає cancelled лише коли замовлення мало статус new і забракло товару, а якщо замовлення вже було paid або cancelled, його статус зберігається без змін (Payment = paid, HTTP 200).   Mermaidflowchart TD
    subgraph Customer["Клієнт (Customer)"]
        Start(["Початок"]) --> ClickPay["Натиснути Оплатити / Повторити оплату"]
        ShowErr["Показати повідомлення про відмову"] --> EndReject(["Кінець: Відмовлено"])
        RedirectGW["Перейти на сторінку шлюзу та оплатити"] --> WaitRes{"Чекати результат"}
        ShowTimeout["Показати: Шлюз не відповів вчасно"] --> EndTimeout(["Кінець: Таймаут"])
        ShowDeclined["Показати: Оплату відхилено"] --> EndDeclined(["Кінець: Відхилено шлюзом"])
        ShowPaid["Показати: Замовлення оплачено"] --> EndPaid(["Кінець: Успіх"])
        ShowRefundUI["Показати: Товар закінчився, кошти буде повернено / статус замовлення"] --> JoinRefund
    end

    subgraph System["Система (Payment Service + DB)"]
        ClickPay --> CheckOrder{"Orders.status == new, немає pending і спроб менше 5?"}
        CheckOrder -- "Ні" --> ShowErr
        CheckOrder -- "Так" --> CreatePay["Створити Payment(status = pending)"]
        CreatePay --> SendReq["Надіслати повідомлення: createPaymentRequest"]
        SendReq --> RedirectGW

        WaitRes -- "Надійшов callback" --> RecvCb["Прийняти paymentCallback(status, signature)"]
        RecvCb --> CheckHmac{"Підпис HMAC-SHA256 валідний?"}
        CheckHmac -- "Ні" --> Err401["Запис у журнал безпеки + HTTP 401"] --> End401(["Кінець: Невалідний підпис"])
        CheckHmac -- "Так" --> CheckExist{"Платіж pay_id існує?"}
        CheckExist -- "Ні" --> Err404["Запис у журнал безпеки + HTTP 404"] --> End404(["Кінець: Не знайдено"])
        CheckExist -- "Так" --> CheckStatus{"Який тип повідомлення?"}

        CheckStatus -- "Дубль статусу" --> Resp200Dup["HTTP 200 без змін"] --> EndDup(["Кінець: Дубль"])
        CheckStatus -- "Суперечливий статус" --> Err409["Запис у журнал безпеки + HTTP 409"] --> End409(["Кінець: Конфлікт"])
        CheckStatus -- "declined" --> SetDeclined["Payment = failed (declined), Orders = new, HTTP 200"] --> ShowDeclined

        CheckStatus -- "success" --> TxCheck{"Orders.status == new і stock вистачає?"}
        TxCheck -- "Так" --> SetPaid["Транзакція: Payment = paid, Orders = paid, списати stock, HTTP 200"] --> ShowPaid
        TxCheck -- "Ні" --> CheckNewStock{"Orders.status == new (бракує stock)?"}
        CheckNewStock -- "Так" --> SetPaidCancel["Транзакція: Payment = paid, Orders = cancelled, stock без змін, HTTP 200"] --> ForkRefund
        CheckNewStock -- "Ні (вже paid або cancelled)" --> SetPaidKeepOrder["Транзакція: Payment = paid, Orders без змін, stock без змін, HTTP 200"] --> ForkRefund

        ForkRefund{{"Fork: паралельні дії"}} --> PrepMsg["Підготувати сповіщення на сторінці замовлення"] --> ShowRefundUI
        ForkRefund --> SendRefund["Надіслати повідомлення: refundPayment"]
        SendRefund --> WaitRefund{"Отримано refundCallback(refunded)?"}
        WaitRefund -- "Так" --> SetRefunded["Payment = refunded, HTTP 200"] --> JoinRefund
        WaitRefund -- "Ні (поза автообробкою)" --> JoinRefund

        JoinRefund{{"Join"}} --> EndRefund(["Кінець: Повернення оброблено"])
    end

    subgraph Scheduler["Планувальник (Scheduler)"]
        WaitRes -- "Минуло 15 хв без відповіді" --> MarkTimeout["Оновити Payment = failed (timeout), Orders = new"]
        MarkTimeout --> ShowTimeout
    end

    subgraph Gateway["Платіжний шлюз (Payment Gateway)"]
        SendReq -. "Запит на оплату" .-> GWPay["Обробити оплату"]
        GWPay -. "Webhook результату" .-> RecvCb
        SendRefund -. "Запит на повернення" .-> GWRef["Виконати повернення коштів"]
        GWRef -. "Webhook повернення" .-> WaitRefund
    end
Що саме змінено:
Клієнт більше не переходить напряму з ClickPay до ShowErr — відмова відбувається лише після перевірки CheckOrder у системі.Замість єдиного SetCancel додано перевірку CheckNewStock: якщо замовлення було new і не вистачило товару, ставиться Orders = cancelled без зміни stock (SetPaidCancel), а якщо замовлення вже було paid або cancelled, статус замовлення зберігається (SetPaidKeepOrder).