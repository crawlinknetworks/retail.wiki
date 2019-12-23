module: stock

MODEL:
```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    // products: { type: mongoose.Schema.Types.ObjectId, ref: 'products' },
    categories: [{ type: mongoose.Schema.Types.ObjectId, ref: 'categories' }],
    brand: { type: mongoose.Schema.Types.ObjectId, ref: 'categories' },
    sid: Number, // Auto generate number
    name: String,
    desc: String,
    hsn: String, // HSN code as per standards, https://cleartax.in/s/gst-hsn-lookup
    // model: String,
    // batch: String,
    extId: String,  // External ID required to store other software product Id
    // expiryAt: Date,
    // purchasePrice: Number,
    // quantity: Number,  // Total quantity including all items
    unit: String, // Stock Unit
    isActive: Boolean,
    items: [{  // Stocks based on different batch or model
        purchase: { type: mongoose.Schema.Types.ObjectId, ref: 'purchases' },
        date: Date,
        model: String,
        batch: String,
        expiryAt: String,
        purchasePrice: Number,
        purchaseQuantity: Number,
        stockQuantity: Number, // initiall it is same as purchaseQuantity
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
router.get("/api/stocks", AuthCtrl.checkUserIdToken, StockCtrl.getAllStocks);
router.get("/api/stocks/:stockId", AuthCtrl.checkUserIdToken, StockCtrl.getStock);
router.post("/api/stocks", AuthCtrl.checkUserIdToken, StockCtrl.createStock);
router.put("/api/stocks/:stockId", AuthCtrl.checkUserIdToken, StockCtrl.updateStock);
router.delete("/api/stocks/:stockId", AuthCtrl.checkUserIdToken, StockCtrl.deleteStock);

```