module: order

MODEL
```ts

const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    customer: { type: mongoose.Schema.Types.ObjectId, ref: 'customers' },

    sid: Number,
    note: String,  // note
    date: Date,

    billingName: String,
    billingTaxNo: String, // Customer Tax number, GST number
    deliveryAddress: String, // TODO: Customer delivery address
    billingAddress: String, // customer billing address
    
    salesTaxNo: { type: String, },  // Saller Tax Number, Crawlink gstin  number,
    salesAddress: { type: String, },

    netAmount: Number, // Actual bill amount
    taxAmount: Number,  // Tax amount, inclusing all taxes.
    totalAmount: Number, // total amount collected, actual bill amount + taxAmount
    paidAmount: Number, // Paid amount collection from customer
    balanceAmount: Number, // Balance amount

    isPaid: { type: Boolean, default: false },
    isCanceled: { type: Boolean, default: false },
    paidDate: Date,

    items: [{
        product: { type: mongoose.Schema.Types.ObjectId, ref: 'products' },
        name: String,
        desc: String,
        quantity: Number,
        price: Number,
        netAmount: Number,
        totalAmount: Number,
        taxAmount: Number,
        taxPercent: Number,
        taxes: [{
            _id: false,
            name: String,
            percent: Number,
            amount: Number
        }],
    }]

}, { timestamps: true });

```

API
```ts
router.get("/api/invoices", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.getAllInvoices);
router.get("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.getInvoice);
router.post("/api/invoices", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.createInvoice);
router.put("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.updateInvoice);
router.delete("/api/invoices/:invoiceId", AuthCtrl.checkUserIdToken, upload.none(), InvoiceCtrl.deleteInvoice);
```