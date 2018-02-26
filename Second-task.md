## Second task (02/26/2018)
### Create domain entities:
*Bill Cycle:*
- *status: `DRAFT, ACTIVE, COMPLETED`*
- *valid_from*
- *valid_to*

*Bill Cycle Run:*
- *status: `CREATED, ERROR, COMPLETED`*
- *start_date*
- *end_date*

*Subscription:*
- *status: `DRAFT, ACTIVE, EXPIRED`*
- *valid_from*
- *valid_to*

*Invoice:*
- *balance*

***Given Relations:***
* _BillCycle has many Subscription_
* _BillCycle has many BillCysleRuns_
* _BillCycleRun has many Invoices_
* _Subscription has many Invoices_
* _Product has many Subscriptions_
* _Category has many Products_

### Implement CRUD

### Implement quering in uri path on all fields
_e.g.: `/product?name=Apple&category_id=1`_

### Implement described business logic
* _When created Subscription is DRAFT. User can change some properties until He turn action – Activate._
* _Until Subscription.status is DRAFT user cannot run  any BillCycleRun._

* _On run BillCycleRun it create invoices on all related Subscription except Subscription that doesn’t match ValidFrom ValidTo fields._

* _All BillCycleRuns create jobs (Quarts) that runs async. If any job unexpectedly stopped, all invoices in that transaction should be reverted._

### Implement actions on provided busines logic (Only POST and GET)
_e.g.: `/bill_cycle/2/bill_cycle_run/3/run`_
