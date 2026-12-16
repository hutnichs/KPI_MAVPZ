Питання:
виправ гілку refund і гілки fork/join

Відповідь:
Оновлено діаграму: розведено повідомлення клієнта після fork залежно від причини (брак товару проти вже закритого/оплаченого замовлення), а гілку refund доповнено перевіркою підпису та статусу при отриманні refundCallback, а також виходом без блокування при відсутності підтвердження повернення.   

Mermaid
flowchart TD
    subgraph Customer["Клієнт (Customer)"]
        Start(["Початок"]) --> ClickPay["Натиснути Оплатити / Повторити оплату"]
        ShowErr["Показати повідомлення про відмову"] --> EndReject(["Кінець: Відмовлено"])
        RedirectGW["Перейти на сторінку шлюзу та оплатити"] --> WaitRes{"Чекати результат"}
        ShowTimeout["Показати: Шлюз не відповів вчасно"] --> EndTimeout(["Кінець: Таймаут"])
        ShowDeclined["Показати: Оплату відхилено"] --> EndDeclined(["Кінець: Відхилено шлюзом"])
        ShowPaid["Показати: Замовлення оплачено"] --> EndPaid(["Кінець: Успіх"])
        ShowOutOfStock["Показати: Товар закінчився, кошти буде повернено"] --> JoinRefund
        ShowOrderState["Показати актуальний статус замовлення"] --> JoinRefund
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

        ForkRefund{{"Fork: паралельні дії"}} --> CheckReasonUI{"Причина: брак товару?"}
        CheckReasonUI -- "Так" --> ShowOutOfStock
        CheckReasonUI -- "Ні" --> ShowOrderState

        ForkRefund --> SendRefund["Надіслати повідомлення: refundPayment"]
        SendRefund --> WaitRefund{"Отримано refundCallback?"}
        WaitRefund -- "Так" --> CheckRefHmac{"Підпис HMAC та статус refunded валідні?"}
        CheckRefHmac -- "Ні (конфлікт/помилка)" --> LogRefErr["Запис у журнал безпеки + HTTP 401/409"] --> JoinRefund
        CheckRefHmac -- "Так (дубль refunded)" --> RespRefDup["HTTP 200 без змін"] --> JoinRefund
        CheckRefHmac -- "Так (з paid у refunded)" --> SetRefunded["Оновити Payment = refunded + HTTP 200"] --> JoinRefund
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
Що саме виправлено в fork/join та гілці refund
Розділено гілку UI після fork: якщо замовлення було new і забракло товару, клієнту показується повідомлення про повернення через брак товару (ShowOutOfStock); якщо замовлення вже було paid або cancelled, показується актуальний стан замовлення (ShowOrderState).   

Уточнено обробку refundCallback: після refundPayment враховано отримання refundCallback, перевірку підпису/конфлікту (HTTP 401 / 409), ідемпотентний дубль (HTTP 200), успішний перехід Payment = refunded (HTTP 200) і випадок відсутності підтвердження повернення без блокування join.   
