| Исходное состояние   | Переходное состояние | Событие / условие                                                                                        |
| -------------------- | -------------------- | -------------------------------------------------------------------------------------------------------- |
| NONE                 | INITIATED            | Клиент оформил заказ и инициировал платёж (`PAYMENT_CREATED`).                                           |
| INITIATED            | CANCELED             | Клиент отменил платёж до начала обработки (`CUSTOMER_CANCEL_BEFORE_PROCESSING`).                         |
| INITIATED            | DEBIT_IN_PROGRESS    | Оркестратор отправил команду на списание средств (`DEBIT_REQUESTED`).                                    |
| DEBIT_IN_PROGRESS    | DEBITED              | Деньги успешно списаны / зарезервированы на счёте клиента (`DEBIT_SUCCEEDED`).                           |
| DEBIT_IN_PROGRESS    | FAILED               | Техническая ошибка при списании после исчерпания ретраев (`DEBIT_TECH_ERROR_MAX_RETRIES`).               |
| DEBIT_IN_PROGRESS    | CANCELED             | Бизнес-валидация / лимиты не позволяют списание, деньги не списаны (`DEBIT_REJECTED_BEFORE_WITHDRAWAL`). |
| DEBITED              | FRAUD_CHECK_PENDING  | Отправлен запрос в FraudCheck и внешние сервисы (`FRAUD_CHECK_REQUESTED`).                               |
| FRAUD_CHECK_PENDING  | DECISION_APPROVED    | Автофрод вернул «разрешить» (`FRAUD_AUTO_ALLOW`).                                                        |
| FRAUD_CHECK_PENDING  | DECISION_DECLINED    | Автофрод вернул «запретить» (`FRAUD_AUTO_DENY`).                                                         |
| FRAUD_CHECK_PENDING  | UNDER_MANUAL_REVIEW  | Автофрод запросил ручную проверку (`FRAUD_MANUAL_REVIEW_REQUIRED`).                                      |
| FRAUD_CHECK_PENDING  | DECISION_APPROVED    | Не получен ответ от сервисов до cut-off-time, сработал таймер (`CUTOFF_EXPIRED_AUTO_APPROVE`).           |
| UNDER_MANUAL_REVIEW  | DECISION_APPROVED    | Оператор безопасности одобрил операцию (`MANUAL_REVIEW_APPROVED`).                                       |
| UNDER_MANUAL_REVIEW  | DECISION_DECLINED    | Оператор безопасности отклонил операцию (`MANUAL_REVIEW_DECLINED`).                                      |
| UNDER_MANUAL_REVIEW  | DECISION_APPROVED    | Оператор не принял решение до cut-off-time, сработал таймер (`CUTOFF_EXPIRED_AUTO_APPROVE`).             |
| DECISION_APPROVED    | TRANSFER_IN_PROGRESS | Оркестратор инициировал перевод средств контрагенту (`TRANSFER_REQUESTED`).                              |
| DECISION_DECLINED    | REFUND_IN_PROGRESS   | Деньги были списаны, требуется автоматический возврат клиенту (`REFUND_REQUESTED_AFTER_DECLINE`).        |
| DECISION_DECLINED    | CANCELED             | Деньги не списывались (отказ до дебета), платёж просто закрывается (`DECLINE_WITHOUT_DEBIT`).            |
| TRANSFER_IN_PROGRESS | COMPLETED            | Перевод контрагенту успешно завершён (`TRANSFER_SUCCEEDED`).                                             |
| TRANSFER_IN_PROGRESS | REFUND_IN_PROGRESS   | Ошибка перевода после списания, требуется компенсация возвратом (`TRANSFER_FAILED_NEEDS_REFUND`).        |
| REFUND_IN_PROGRESS   | REFUNDED             | Возврат клиенту успешно выполнен (`REFUND_SUCCEEDED`).                                                   |
| REFUND_IN_PROGRESS   | FAILED               | Не удалось выполнить возврат после всех ретраев, требуется ручное вмешательство (`REFUND_FAILED_FATAL`). |
| COMPLETED            | COMPLETED            | Идемпотентный повтор события успеха, состояние не меняется (`DUPLICATE_EVENT`).                          |
| REFUNDED             | REFUNDED             | Идемпотентный повтор события возврата, состояние не меняется (`DUPLICATE_EVENT`).                        |
| CANCELED             | CANCELED             | Любые повторные события после окончательной отмены игнорируются.                                         |
| FAILED               | FAILED               | Любые новые события после фатальной ошибки логируются, состояние не меняется до ручного разбора.         |
