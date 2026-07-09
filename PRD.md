# Product Requirements Document (PRD)
# Telegram Auto Order Bot - Produk Digital

**Version**: 1.0.0  
**Date**: 2026-07-08  
**Author**: Hermes Agent  
**Status**: Planning Phase

---

## 📋 Executive Summary

Bot Telegram untuk automasi penjualan produk digital (Netflix, Spotify, YouTube Premium, dll) dengan pembayaran QRIS dan delivery otomatis setelah payment confirmed.

### Key Features
- ✅ Katalog produk digital interaktif
- ✅ Order creation & invoice generation
- ✅ QRIS payment integration (Xendit/Midtrans)
- ✅ Auto-delivery setelah payment confirmed
- ✅ Admin panel untuk management
- ✅ Stock management & reporting

---

## 🎯 Business Goals

1. **Automation**: Reduce manual order processing dari 5 menit → 0 menit
2. **Scalability**: Handle 100+ orders/day tanpa human intervention
3. **Reliability**: 99% uptime, 0% failed delivery
4. **User Experience**: Order completion dalam < 2 menit dari checkout ke delivery

---

## 👥 User Personas

### **Customer (Buyer)**
- **Need**: Beli akun digital dengan cepat, murah, trusted
- **Pain Point**: Seller manual lambat, tidak 24/7, sering kehabisan stock
- **Goal**: Checkout → bayar → terima akun dalam < 5 menit

### **Admin (Seller)**
- **Need**: Manage stock, monitor orders, track revenue
- **Pain Point**: Manual delivery memakan waktu, susah track inventory
- **Goal**: Upload stock → auto-sell → view reports

---

## 🔄 User Flow

### **Customer Journey**

```
1. START
   ├─ User: /start
   └─ Bot: Welcome message + Katalog produk

2. BROWSE CATALOG
   ├─ Bot: Display products (inline keyboard)
   │   ├─ Netflix 1 Bulan - Rp 25.000
   │   ├─ Spotify Premium 1 Bulan - Rp 15.000
   │   ├─ YouTube Premium 1 Bulan - Rp 20.000
   │   └─ ...
   └─ User: Klik produk

3. PRODUCT DETAIL
   ├─ Bot: Show detail (name, price, duration, desc, stock)
   ├─ Button: [Beli Sekarang] [Kembali]
   └─ User: Klik "Beli Sekarang"

4. ORDER CONFIRMATION
   ├─ Bot: Konfirmasi order
   │   Product: Netflix 1 Bulan
   │   Price: Rp 25.000
   │   Stock: Available
   ├─ Button: [✅ Confirm] [❌ Cancel]
   └─ User: ✅ Confirm

5. PAYMENT
   ├─ Bot: Generate QRIS + Invoice
   │   Order ID: ORD-20260708-001
   │   Amount: Rp 25.000
   │   Payment: QRIS (scan or click link)
   │   Expires: 15 menit
   ├─ Send QR Code image
   ├─ Button: [Cek Status Pembayaran]
   └─ User: Scan QRIS & bayar

6. PAYMENT WEBHOOK (Background)
   ├─ Payment Gateway → Webhook
   ├─ Bot: Verify payment
   ├─ Mark order as "paid"
   └─ Trigger auto-delivery

7. AUTO-DELIVERY
   ├─ Bot: Get available account from stock
   ├─ Mark account as "sold"
   ├─ Send to user:
   │   🎉 Pembayaran berhasil!
   │   
   │   📦 AKUN NETFLIX 1 BULAN
   │   Email: user@example.com
   │   Password: ********
   │   
   │   Link Login: https://netflix.com
   │   
   │   Invoice: [Download PDF]
   ├─ Mark order as "delivered"
   └─ Log transaction

8. POST-DELIVERY
   ├─ User: Test login
   ├─ Bot: "Apakah akun berfungsi?" [✅ Ya] [❌ Tidak]
   └─ [Optional] Support channel

9. END
```

### **Admin Journey**

```
1. ADMIN ACCESS
   ├─ Admin: /admin
   ├─ Bot: Verify admin user_id
   └─ Bot: Admin Dashboard

2. ADMIN DASHBOARD
   ├─ Button Grid:
   │   [📦 Kelola Produk]  [📊 Lihat Orders]
   │   [➕ Tambah Stock]   [💰 Revenue]
   │   [📈 Reports]        [⚙️ Settings]
   └─ Admin: Pilih action

3. KELOLA PRODUK
   ├─ List all products
   ├─ Actions per product:
   │   - Edit (name, price, desc)
   │   - Toggle active/inactive
   │   - View stock count
   └─ Button: [➕ Tambah Produk Baru]

4. TAMBAH STOCK
   ├─ Admin: Pilih produk
   ├─ Bot: "Upload file .txt atau .csv"
   │   Format:
   │   email,password
   │   user1@mail.com,pass123
   │   user2@mail.com,pass456
   ├─ Admin: Upload file
   ├─ Bot: Parse & validate
   ├─ Bot: "Import 50 akun berhasil!"
   └─ Update stock count

5. VIEW ORDERS
   ├─ Filter options:
   │   - Today / This Week / This Month / All
   │   - Status: Pending / Paid / Delivered / Cancelled
   ├─ Display order list (paginated)
   ├─ Per order: Order ID, User, Product, Status, Time
   └─ Click order → Detail view

6. REVENUE & REPORTS
   ├─ Today's revenue: Rp XXX
   ├─ This month: Rp XXX
   ├─ Total orders: XXX
   ├─ Success rate: XX%
   ├─ Button: [Download Report CSV]
   └─ Export to file

7. SETTINGS
   ├─ Payment gateway config
   ├─ Webhook URL
   ├─ Admin user management
   ├─ Bot messages customization
   └─ Save changes
```

---

## 🗂️ Database Schema

### **Products Table**
```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,                    -- "Netflix Premium 1 Bulan"
    slug TEXT UNIQUE NOT NULL,             -- "netflix-1month"
    type TEXT NOT NULL,                    -- "netflix", "spotify", "youtube"
    duration TEXT,                          -- "1month", "3month", "1year"
    price INTEGER NOT NULL,                -- 25000 (dalam rupiah)
    description TEXT,                       -- Detail produk
    stock_count INTEGER DEFAULT 0,         -- Jumlah akun available
    total_sold INTEGER DEFAULT 0,          -- Total terjual
    active BOOLEAN DEFAULT 1,              -- Aktif atau tidak
    image_url TEXT,                         -- URL gambar produk
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_products_active ON products(active);
CREATE INDEX idx_products_type ON products(type);
```

### **Orders Table**
```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    order_id TEXT UNIQUE NOT NULL,         -- "ORD-20260708-001"
    user_id INTEGER NOT NULL,              -- Telegram user_id
    username TEXT,                          -- Telegram username
    first_name TEXT,                        -- User first name
    product_id INTEGER NOT NULL,
    quantity INTEGER DEFAULT 1,
    total_price INTEGER NOT NULL,
    
    -- Payment info
    payment_method TEXT DEFAULT 'qris',    -- qris, transfer, ewallet
    payment_provider TEXT,                  -- xendit, midtrans, moota
    payment_id TEXT,                        -- External payment ID
    payment_url TEXT,                       -- Payment link
    qr_code_url TEXT,                       -- QR code image URL
    
    -- Status & timestamps
    status TEXT DEFAULT 'pending',         -- pending, paid, delivered, expired, cancelled, refunded
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    paid_at TIMESTAMP,
    delivered_at TIMESTAMP,
    expires_at TIMESTAMP,                   -- Payment expiry (15 min dari created)
    cancelled_at TIMESTAMP,
    
    -- Delivery info
    delivered_account_id INTEGER,          -- FK to accounts table
    
    -- Metadata
    notes TEXT,                             -- Admin notes
    user_feedback TEXT,                     -- "Akun berfungsi?" response
    
    FOREIGN KEY(product_id) REFERENCES products(id),
    FOREIGN KEY(delivered_account_id) REFERENCES accounts(id)
);

CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created ON orders(created_at DESC);
CREATE INDEX idx_orders_order_id ON orders(order_id);
```

### **Accounts Table** (Inventory)
```sql
CREATE TABLE accounts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    product_id INTEGER NOT NULL,
    
    -- Account credentials
    email TEXT,
    password TEXT,
    cookie TEXT,                            -- Netflix cookie untuk bot netflix
    
    -- Status
    status TEXT DEFAULT 'available',       -- available, reserved, sold, invalid
    reserved_by_order_id TEXT,             -- Temporary lock during order
    sold_to_order_id TEXT,                 -- Final order yang beli
    
    -- Metadata
    notes TEXT,                             -- Admin notes (e.g., "Premium Family")
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reserved_at TIMESTAMP,
    sold_at TIMESTAMP,
    
    FOREIGN KEY(product_id) REFERENCES products(id)
);

CREATE INDEX idx_accounts_product_status ON accounts(product_id, status);
CREATE INDEX idx_accounts_status ON accounts(status);
```

### **Transactions Table** (Audit Log)
```sql
CREATE TABLE transactions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    order_id TEXT NOT NULL,
    event_type TEXT NOT NULL,              -- order_created, payment_pending, payment_success, 
                                           -- payment_failed, delivered, cancelled, refunded
    event_data TEXT,                        -- JSON metadata
    amount INTEGER,                         -- Amount involved
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by TEXT,                        -- system, admin, webhook
    
    FOREIGN KEY(order_id) REFERENCES orders(order_id)
);

CREATE INDEX idx_transactions_order ON transactions(order_id);
CREATE INDEX idx_transactions_type ON transactions(event_type);
CREATE INDEX idx_transactions_created ON transactions(created_at DESC);
```

### **Admin Users Table**
```sql
CREATE TABLE admin_users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER UNIQUE NOT NULL,       -- Telegram user_id
    username TEXT,
    role TEXT DEFAULT 'admin',             -- admin, superadmin
    active BOOLEAN DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_admin_users_id ON admin_users(user_id);
```

### **Settings Table**
```sql
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT,
    description TEXT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Default settings
INSERT INTO settings (key, value, description) VALUES
('payment_gateway', 'xendit', 'xendit, midtrans, or moota'),
('payment_expiry_minutes', '15', 'Payment expiry time in minutes'),
('webhook_url', '', 'Webhook URL for payment notifications'),
('support_username', '', 'Telegram support contact'),
('bot_maintenance', '0', '1 = maintenance mode, 0 = normal');
```

---

## 🔌 Payment Gateway Integration

### **Paymenku.com (Selected)**

**Why Paymenku?**
- ✅ Support QRIS, e-wallet, virtual account
- ✅ Payment gateway lokal Indonesia
- ✅ Easy API, webhook support
- ✅ Kompetitif fee untuk market Indonesia
- ✅ Dashboard lengkap

**API Flow:**

```python
# 1. Create QRIS Payment
import xendit
xendit.api_key = "xnd_development_..."

def create_payment(order_id, amount):
    qr_code = xendit.QRCode.create(
        external_id=order_id,
        type="DYNAMIC",
        callback_url="https://yourdomain.com/webhook/xendit",
        amount=amount
    )
    return {
        'payment_id': qr_code.id,
        'qr_string': qr_code.qr_string,  # Generate QR dari string ini
        'qr_url': qr_code.qr_url          # Direct payment link
    }

# 2. Webhook Handler
@app.route('/webhook/xendit', methods=['POST'])
def xendit_webhook():
    # Verify callback authenticity
    callback_token = request.headers.get('X-CALLBACK-TOKEN')
    if callback_token != os.getenv('XENDIT_CALLBACK_TOKEN'):
        return {'error': 'Invalid token'}, 401
    
    data = request.json
    external_id = data['external_id']  # order_id
    status = data['status']             # COMPLETED, EXPIRED
    amount = data['amount']
    
    if status == 'COMPLETED':
        # Process payment success
        order = db.get_order(external_id)
        order.status = 'paid'
        order.paid_at = datetime.now()
        db.save(order)
        
        # Trigger auto-delivery
        asyncio.create_task(deliver_order(order))
        
        # Log transaction
        log_transaction(external_id, 'payment_success', data)
    
    elif status == 'EXPIRED':
        # Mark order as expired
        order = db.get_order(external_id)
        order.status = 'expired'
        db.save(order)
        
        log_transaction(external_id, 'payment_expired', data)
    
    return {'success': True}

# 3. Check Payment Status (manual)
def check_payment_status(payment_id):
    qr_code = xendit.QRCode.get(qr_code_id=payment_id)
    return qr_code.status  # ACTIVE, COMPLETED, EXPIRED
```

**Xendit Pricing:**
- QRIS: 0.7% per transaksi
- Min Rp 10.000
- No monthly fee

---

## 🤖 Bot Commands & Handlers

### **Public Commands**
```
/start          - Welcome message + katalog
/catalog        - Lihat semua produk
/myorders       - Riwayat order saya
/help           - Bantuan & FAQ
/support        - Contact support
```

### **Admin Commands**
```
/admin          - Admin dashboard
/addproduct     - Tambah produk baru
/addstock       - Upload stock akun
/orders         - Lihat semua orders
/revenue        - Revenue report
/broadcast      - Broadcast message ke semua user
```

### **Callback Query Handlers**
```python
# Katalog navigation
catalog_page_{n}         # Pagination
product_{product_id}     # View product detail
buy_{product_id}         # Confirm purchase
cancel_order_{order_id}  # Cancel order

# Payment
check_payment_{order_id} # Manual check status
pay_qris_{order_id}      # Show QRIS again

# Admin
admin_products           # Product management
admin_orders             # Order list
admin_revenue            # Revenue dashboard
edit_product_{id}        # Edit product
toggle_product_{id}      # Activate/deactivate
delete_product_{id}      # Delete product

# Feedback
feedback_ok_{order_id}   # Akun berfungsi
feedback_bad_{order_id}  # Akun bermasalah
```

---

## 📱 Bot Messages Template

### **Welcome Message**
```
🎬 Selamat datang di Auto Order Bot!

Kami menjual akun digital premium dengan harga terjangkau:
• Netflix Premium
• Spotify Premium
• YouTube Premium
• Disney+ Hotstar
• Dan lainnya...

✨ Keunggulan kami:
✅ Proses otomatis 24/7
✅ Pengiriman instant setelah bayar
✅ Harga terjangkau
✅ Akun original & garansi

💰 Pembayaran: QRIS (semua e-wallet & bank)

Klik tombol di bawah untuk mulai belanja! 👇
```

### **Product Detail**
```
🎬 NETFLIX PREMIUM 1 BULAN

📦 Detail Produk:
• Durasi: 1 Bulan (30 hari)
• Kualitas: Full HD/4K
• Multi-device: Ya
• Garansi: 7 hari replace

💰 Harga: Rp 25.000

📊 Stock: Tersedia (45 akun)

🚀 Pengiriman: Instant setelah bayar

⚠️ Catatan:
- Akun private, bukan sharing
- Tidak boleh ganti password/email
- Contact support jika ada masalah
```

### **Order Invoice**
```
📝 INVOICE PESANAN

Order ID: ORD-20260708-001
Tanggal: 08 Juli 2026, 23:45 WIB

━━━━━━━━━━━━━━━━━━━
📦 Produk:
Netflix Premium 1 Bulan

💰 Harga: Rp 25.000
━━━━━━━━━━━━━━━━━━━

Total Bayar: Rp 25.000

💳 Metode Pembayaran: QRIS
⏰ Berlaku hingga: 08 Juli 2026, 00:00 WIB (15 menit)

Scan QR code di bawah atau klik tombol pembayaran:
```

### **Delivery Message**
```
🎉 PEMBAYARAN BERHASIL!

Terima kasih telah berbelanja. Berikut detail akun Anda:

━━━━━━━━━━━━━━━━━━━
📦 NETFLIX PREMIUM 1 BULAN

📧 Email: user12345@example.com
🔑 Password: Pass****123

🔗 Link Login: https://netflix.com/login

⚠️ PENTING:
• Jangan ganti password/email
• Jangan share akun ke orang lain
• Garansi 7 hari (replace jika bermasalah)
━━━━━━━━━━━━━━━━━━━

Apakah akun sudah berfungsi dengan baik?
```

---

## 🔐 Security & Best Practices

### **Payment Security**
1. **Webhook Verification**
   - Verify callback token dari payment gateway
   - Validate signature (HMAC)
   - Log semua webhook events

2. **Order Validation**
   - Check order belum expired
   - Check order belum di-deliver
   - Prevent double delivery

3. **Rate Limiting**
   - Max 5 orders per user per hour
   - Max 10 check_payment clicks per order

### **Data Security**
1. **Credentials Storage**
   - Encrypt password di database (AES-256)
   - Tidak log credentials di plain text
   - Secure .env file (chmod 600)

2. **Admin Access**
   - Whitelist admin user_id
   - Log semua admin actions
   - Two-factor authentication (optional)

3. **API Keys**
   - Environment variables only
   - Rotate keys regularly
   - Separate dev/prod keys

### **Error Handling**
1. **Graceful Failures**
   - Catch all exceptions
   - User-friendly error messages
   - Log errors dengan context

2. **Rollback Mechanisms**
   - Database transactions
   - Mark account as available jika delivery gagal
   - Refund flow untuk payment issues

3. **Monitoring**
   - Log critical events
   - Alert admin jika stock habis
   - Track failed deliveries

---

## 📊 Metrics & Analytics

### **Key Metrics**
- Daily/Monthly revenue
- Total orders (by status)
- Conversion rate (view → order → paid)
- Average order value
- Stock turnover rate
- Payment success rate
- Delivery success rate
- Customer satisfaction (feedback)

### **Reports**
- Revenue report (daily/weekly/monthly)
- Best selling products
- Stock movement (in/out)
- Failed transactions analysis
- User activity heatmap

---

## 🚀 Development Roadmap

### **Phase 1: MVP (Week 1-2)**
- ✅ Basic bot structure
- ✅ Product catalog (hardcoded)
- ✅ Order creation
- ✅ Manual payment (transfer bank + screenshot)
- ✅ Manual delivery by admin
- ✅ SQLite database
- ✅ Basic admin commands

### **Phase 2: Automation (Week 3-4)**
- ✅ QRIS payment integration (Xendit)
- ✅ Webhook handler
- ✅ Auto-delivery system
- ✅ Stock management
- ✅ Order expiry automation
- ✅ Basic analytics

### **Phase 3: Enhancement (Week 5-6)**
- ✅ Admin dashboard (web-based)
- ✅ Bulk stock upload
- ✅ Invoice PDF generation
- ✅ Customer feedback system
- ✅ Refund system
- ✅ Multi-payment gateway

### **Phase 4: Scale (Week 7+)**
- ✅ PostgreSQL migration
- ✅ Redis caching
- ✅ Load balancer
- ✅ Advanced analytics
- ✅ API for external integrations
- ✅ Multi-language support

---

## 🛠️ Tech Stack Summary

**Core:**
- Python 3.10+
- python-telegram-bot 21.x
- SQLite3 (MVP) → PostgreSQL (Production)

**Payment:**
- Xendit Python SDK
- Alternative: Midtrans, Moota

**Infrastructure:**
- Docker + Docker Compose
- Nginx (reverse proxy)
- Certbot (SSL)

**Monitoring:**
- Logging (Python logging module)
- Optional: Sentry for error tracking

**Deployment:**
- CT 104 Dockerhost (Proxmox)
- GitHub Actions for CI/CD

---

## 📝 Next Steps

1. **Setup Development Environment**
   - Create project directory
   - Setup virtual environment
   - Install dependencies

2. **Database Schema Implementation**
   - Create SQLite database
   - Write migration scripts
   - Seed sample data

3. **Bot Core Development**
   - Implement handlers (start, catalog, order)
   - Create inline keyboards
   - Build order flow

4. **Payment Integration**
   - Sign up Xendit account
   - Implement QRIS generation
   - Setup webhook endpoint

5. **Auto-Delivery System**
   - Build stock manager
   - Implement delivery logic
   - Test end-to-end flow

6. **Testing**
   - Unit tests untuk critical functions
   - Integration tests untuk order flow
   - Load testing untuk webhook

7. **Deployment**
   - Docker containerization
   - Deploy to CT 104
   - Setup domain & SSL
   - Configure webhook URL

8. **Documentation**
   - User guide
   - Admin guide
   - API documentation

---

## 📎 Appendix

### **Environment Variables**
```bash
# Bot Configuration
TELEGRAM_BOT_TOKEN=your_bot_token
ADMIN_USER_IDS=123456789,987654321

# Database
DATABASE_URL=sqlite:///data/orders.db
# DATABASE_URL=postgresql://user:pass@host:5432/dbname

# Payment Gateway (Xendit)
XENDIT_API_KEY=xnd_development_...
XENDIT_CALLBACK_TOKEN=your_webhook_token
XENDIT_PUBLIC_KEY=xnd_public_...

# Application
APP_URL=https://yourdomain.com
WEBHOOK_PATH=/webhook/xendit
WEBHOOK_PORT=8000

# Features
PAYMENT_EXPIRY_MINUTES=15
MAX_ORDERS_PER_USER_PER_HOUR=5
ENABLE_MAINTENANCE_MODE=false

# Optional
SENTRY_DSN=https://...
REDIS_URL=redis://localhost:6379/0
```

### **Sample Product Data**
```json
[
  {
    "name": "Netflix Premium 1 Bulan",
    "slug": "netflix-1month",
    "type": "netflix",
    "duration": "1month",
    "price": 25000,
    "description": "Akun Netflix Premium sharing 1 bulan. Full HD/4K, multi-device.",
    "image_url": "https://example.com/netflix.png"
  },
  {
    "name": "Spotify Premium 1 Bulan",
    "slug": "spotify-1month",
    "type": "spotify",
    "duration": "1month",
    "price": 15000,
    "description": "Akun Spotify Premium 1 bulan. No ads, unlimited skips, offline mode.",
    "image_url": "https://example.com/spotify.png"
  },
  {
    "name": "YouTube Premium 1 Bulan",
    "slug": "youtube-1month",
    "type": "youtube",
    "duration": "1month",
    "price": 20000,
    "description": "YouTube Premium 1 bulan. No ads, background play, YouTube Music included.",
    "image_url": "https://example.com/youtube.png"
  }
]
```

---

## 📞 Support & Contact

**Development Team:**
- Lead: Hermes Agent
- Platform: CT 104 Dockerhost
- Deployment: Proxmox Self-Hosted

**Documentation:**
- GitHub Repo: TBD
- API Docs: TBD
- User Guide: TBD

---

**Document Version:** 1.0.0  
**Last Updated:** 2026-07-08  
**Status:** ✅ Ready for Implementation
