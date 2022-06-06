## JournalEntryForm

I was planning to create a bookkeeping software but ended up establishing my own mini-framework in the process and only managed to make the Journal Entry input form component.

Use this form on your project like:
```javascript
import { JournalEntryForm } from './path/to/JournalEntryForm.js'

/**
 each object has account as accountTitle and 
 amount where negative values represents Credit and positive represents debit
*/
let data = [
  {account: "Cash", amount: 3000},
  {account: "Assets", amount: -3000},
];

let summary = "Some description about this transaction"
let currency = "Php"

let JEF = new JournalEntryForm(data, summary, currency); //returns a <form> element

JEF.action = "some/file.php";
JEF.method = "post"; // default is post

document.body.appendChild(JEF);
```

