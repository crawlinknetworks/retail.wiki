Module: purchase

MODEL:

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    category: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    vendor: { type: mongoose.Schema.Types.ObjectId, ref: 'vendors' },
    expense: { type: mongoose.Schema.Types.ObjectId, ref: 'expenses' }, // While purchage goods, user may expense some amount, like labourCost, Transport cost ...
    name: String,
    desc: String,
    date: Date,
    billNo: String,
    purchageNo: Number, // auto generate
    extId: String,
    totalAmount: Number,
    taxAmount: Number,
    paidAmount: Number,
    balanceAmount: Number,
    note: String,
    file: String,
    items: [{
        stock: { type: mongoose.Schema.Types.ObjectId, ref: 'stocks' },
        name: String,
        desc: String,
        model: String,
        batch: String,
        expiryAt: Date,
        quantity: Number,
        price: Number,
        unit: String,   // Purchage Unit
        tax: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
        taxPerent: Number,
        taxPrice: Number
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
