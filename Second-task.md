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