Module: purchase

MODEL:

```

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    vendor: { type: mongoose.Schema.Types.ObjectId, ref: 'vendors' },
    expenses: [{ type: mongoose.Schema.Types.ObjectId, ref: 'expenses' }], // While purchage goods, user may expense some amount, like labourCost, Transport cost ...
    name: String,
    desc: String,
    date: Date,
    billNo: String,
    sid: Number, // auto generate
    extId: String,
    netAmount: Number,
    totalAmount: Number,
    taxAmount: Number,
    paidAmount: Number,
    balanceAmount: Number,
    note: String,
    file: String,
    items: [{  // Purchase based on different batch or model
        stock: { type: mongoose.Schema.Types.ObjectId, ref: 'stocks' },
        model: { type: String, default: 'NA' },
        batch: { type: String, default: 'NA' },
        expiryAt: Date,
        price: Number,
        quantity: Number,
        note: String,
        netAmount: Number,
        totalAmount: Number,
        taxAmount: Number,
        taxes: [{
            _id: false,
            name: String,  // SGST,CGST,IGST
            percent: Number,
            amount: Number,
        }],
    }]
}, { timestamps: true });


```

API:

```
router.get("/api/purchases", AuthCtrl.checkUserIdToken, PurchaseCtrl.getAllPurchases);
router.get("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, PurchaseCtrl.getPurchase);
router.post("/api/purchases", AuthCtrl.checkUserIdToken, PurchaseCtrl.createPurchase);
router.put("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, PurchaseCtrl.updatePurchase);
router.delete("/api/purchases/:purchaseId", AuthCtrl.checkUserIdToken, PurchaseCtrl.deletePurchase);
```
