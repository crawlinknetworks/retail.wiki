module: Expense
MODEL:
```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    name: String,
    desc: String,
    date: Date,
    amount: Number,
    taxPercent: Number,
    taxAmount: Number,
    file:String,
}, { timestamps: true });
```

API:
```

router.get("/api/expenses", AuthCtrl.checkUserIdToken, ExpenseCtrl.getAllExpenses);
router.get("/api/expenses/:expenseId", AuthCtrl.checkUserIdToken, ExpenseCtrl.getExpense);
router.post("/api/expenses", AuthCtrl.checkUserIdToken, ExpenseCtrl.createExpense);
router.put("/api/expenses/:expenseId", AuthCtrl.checkUserIdToken, ExpenseCtrl.updateExpense);
router.delete("/api/expenses/:expenseId", AuthCtrl.checkUserIdToken, ExpenseCtrl.deleteExpense);

```