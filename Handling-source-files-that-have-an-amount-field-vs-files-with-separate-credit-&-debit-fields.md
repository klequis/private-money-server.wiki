## Some source files have a structure with credit & debit fields

| description | debit | credit |
| ----------- | ------ | ----- |
| Grocery Store | 30 |  |
| Store Refund | | -50 |

The following must happen to move this data to the transactions collection
**debit**
- A debit must be made negative before put into the debit column
- A zero must be placed in the credit column

**credit**
- A credit must be made positive before put into the credit column
- A zero must be placed in the debit column

*Note:* I have not yet seen a case that had separate debit & credit columns where debits were negative and credits were positive.

## Some source files have a single amount field that contains debits and credits in the same column

| description | amount |
| ----------- | ------ |
| Grocery Store | -30 |
| Store Refund | 50 |

The following must happen

**If a negative value in amount column**
- The value goes in transactions.debit and a zero is put in transactions.credit

**If a positive value in the amount column**
- The value goes in the credit column and a zero goes in transactions.debit

*Note:* I have not seen a case that had a single amount field and credits were negative and debits positive.

