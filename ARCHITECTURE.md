# Technical Architecture Document
# Telegram Auto Order Bot

**Version**: 1.0.0  
**Date**: 2026-07-09  
**Status**: Planning Phase

---

## 🏗️ System Architecture

### **High-Level Architecture**

```
┌──────────────────────────────────────────────────────────────┐
│                        TELEGRAM API                          │
│                   (Bot Updates Webhook)                      │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                    TELEGRAM BOT SERVER                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │              python-telegram-bot                       │  │
│  │  ┌──────────────────────────────────────────────────┐  │  │
│  │  │  Handlers Layer                                   │  │  │
│  │  │  • CommandHandler (/start, /catalog, /admin)     │  │  │
│  │  │  • CallbackQueryHandler (inline buttons)         │  │  │
│  │  │  • MessageHandler (text, files)                  │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────┘  │
│                         │                                     │
│                         ▼                                     │
│  ┌────────────────────────────────────────────────────────┐  │
│  │              Business Logic Layer                      │  │
│  │  • OrderManager                                        │  │
│  │  • ProductManager                                      │  │
│  │  • StockManager                                        │  │
│  │  • PaymentService                                      │  │
│  │  • DeliveryService                                     │  │
│  │  • NotificationService                                 │  │
│  └────────────────────────────────────────────────────────┘  │
│                         │                                     │
│                         ▼                                     │
│  ┌────────────────────────────────────────────────────────┐  │
│  │              Data Access Layer                         │  │
│  │  • Database Models (SQLAlchemy ORM)                   │  │
│  │  • CRUD Operations                                     │  │
│  │  • Query Builder                                       │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────┬───────────────────┬───────────────────────┘
                   │                   │
                   ▼                   ▼
         ┌──────────────────┐  ┌──────────────────┐
         │   SQLite/PostgreSQL   Payment Gateway  │
         │     Database      │  │   (Xendit)      │
         │                   │  │   • QRIS        │
         │  • Products       │  │   • Webhook     │
         │  • Orders         │  │   • Callback    │
         │  • Accounts       │  └──────────────────┘
         │  • Transactions   │
         │  • Admin Users    │
         └──────────────────┘
```

---

## 📦 Component Details

### **1. Bot Server (Main Application)**

**File: `bot.py`**
```python
"""
Main entry point - Initialize bot application
"""
from telegram.ext import Application
from handlers import register_handlers
from database import init_db
from config import BOT_TOKEN

def main():
    # Initialize database
    init_db()
    
    # Create application
    app = Application.builder().token(BOT_TOKEN).build()
    
    # Register all handlers
    register_handlers(app)
    
    # Start bot
    app.run_polling()

if __name__ == '__main__':
    main()
```

### **2. Handlers Layer**

**File: `handlers/__init__.py`**
```python
"""
Register all bot handlers
"""
from .start import start_handler
from .catalog import catalog_handlers
from .order import order_handlers
from .payment import payment_handlers
from .admin import admin_handlers
from .callback import callback_handler

def register_handlers(app):
    # Public commands
    app.add_handler(start_handler)
    app.add_handlers(catalog_handlers)
    app.add_handlers(order_handlers)
    app.add_handlers(payment_handlers)
    
    # Admin commands
    app.add_handlers(admin_handlers)
    
    # Callback queries (inline buttons)
    app.add_handler(callback_handler)
```

**File: `handlers/start.py`**
```python
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import CommandHandler, ContextTypes

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle /start command"""
    keyboard = [
        [InlineKeyboardButton("🛒 Lihat Katalog", callback_data="catalog_page_1")],
        [InlineKeyboardButton("📦 Pesanan Saya", callback_data="my_orders")],
        [InlineKeyboardButton("❓ Bantuan", callback_data="help")],
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    welcome_text = (
        "🎬 *Selamat datang di Auto Order Bot!*\n\n"
        "Kami menjual akun digital premium dengan harga terjangkau:\n"
        "• Netflix Premium\n"
        "• Spotify Premium\n"
        "• YouTube Premium\n\n"
        "✨ *Keunggulan kami:*\n"
        "✅ Proses otomatis 24/7\n"
        "✅ Pengiriman instant setelah bayar\n"
        "✅ Harga terjangkau\n"
        "✅ Akun original & garansi\n\n"
        "💰 *Pembayaran:* QRIS (semua e-wallet & bank)\n\n"
        "Klik tombol di bawah untuk mulai belanja! 👇"
    )
    
    await update.message.reply_text(
        welcome_text,
        reply_markup=reply_markup,
        parse_mode='Markdown'
    )

start_handler = CommandHandler("start", start_command)
```

### **3. Business Logic Layer**

**File: `services/order_manager.py`**
```python
"""
Order management service
"""
from datetime import datetime, timedelta
from database.models import Order, Product, Account
from database.session import get_db
from .payment_service import PaymentService
from .delivery_service import DeliveryService
import uuid

class OrderManager:
    def __init__(self):
        self.payment_service = PaymentService()
        self.delivery_service = DeliveryService()
    
    def create_order(self, user_id: int, username: str, product_id: int) -> Order:
        """Create new order"""
        db = get_db()
        
        # Get product
        product = db.query(Product).filter_by(id=product_id).first()
        if not product or not product.active:
            raise ValueError("Product not found or inactive")
        
        # Check stock
        if product.stock_count < 1:
            raise ValueError("Product out of stock")
        
        # Generate order ID
        order_id = f"ORD-{datetime.now().strftime('%Y%m%d')}-{str(uuid.uuid4())[:8].upper()}"
        
        # Calculate expiry (15 minutes from now)
        expires_at = datetime.now() + timedelta(minutes=15)
        
        # Create order
        order = Order(
            order_id=order_id,
            user_id=user_id,
            username=username,
            product_id=product_id,
            quantity=1,
            total_price=product.price,
            status='pending',
            expires_at=expires_at
        )
        
        db.add(order)
        db.commit()
        
        return order
    
    async def process_payment(self, order_id: str) -> dict:
        """Generate payment for order"""
        db = get_db()
        order = db.query(Order).filter_by(order_id=order_id).first()
        
        if not order:
            raise ValueError("Order not found")
        
        # Generate QRIS payment
        payment = await self.payment_service.create_qris(
            order_id=order_id,
            amount=order.total_price
        )
        
        # Update order with payment info
        order.payment_id = payment['payment_id']
        order.payment_url = payment['payment_url']
        order.qr_code_url = payment['qr_code_url']
        db.commit()
        
        return payment
    
    async def mark_as_paid(self, order_id: str):
        """Mark order as paid and trigger delivery"""
        db = get_db()
        order = db.query(Order).filter_by(order_id=order_id).first()
        
        if not order:
            raise ValueError("Order not found")
        
        # Update status
        order.status = 'paid'
        order.paid_at = datetime.now()
        db.commit()
        
        # Trigger auto-delivery
        await self.delivery_service.deliver_order(order)
    
    def get_user_orders(self, user_id: int, limit: int = 10):
        """Get user's order history"""
        db = get_db()
        return db.query(Order).filter_by(user_id=user_id)\
            .order_by(Order.created_at.desc())\
            .limit(limit)\
            .all()
```

**File: `services/payment_service.py`**
```python
"""
Payment gateway integration (Xendit)
"""
import xendit
import qrcode
import io
from config import XENDIT_API_KEY, WEBHOOK_URL

xendit.api_key = XENDIT_API_KEY

class PaymentService:
    async def create_qris(self, order_id: str, amount: int) -> dict:
        """Create QRIS payment"""
        try:
            # Create QR Code payment
            qr_payment = xendit.QRCode.create(
                external_id=order_id,
                type="DYNAMIC",
                callback_url=f"{WEBHOOK_URL}/webhook/xendit",
                amount=amount
            )
            
            # Generate QR code image
            qr_image = self._generate_qr_image(qr_payment.qr_string)
            
            return {
                'payment_id': qr_payment.id,
                'qr_string': qr_payment.qr_string,
                'payment_url': qr_payment.qr_url,
                'qr_code_url': qr_payment.qr_url,  # Can be replaced with uploaded image URL
                'qr_image': qr_image  # BytesIO object
            }
        except Exception as e:
            raise Exception(f"Payment creation failed: {str(e)}")
    
    def _generate_qr_image(self, qr_string: str) -> io.BytesIO:
        """Generate QR code image from string"""
        qr = qrcode.QRCode(
            version=1,
            error_correction=qrcode.constants.ERROR_CORRECT_L,
            box_size=10,
            border=4,
        )
        qr.add_data(qr_string)
        qr.make(fit=True)
        
        img = qr.make_image(fill_color="black", back_color="white")
        bio = io.BytesIO()
        img.save(bio, 'PNG')
        bio.seek(0)
        return bio
    
    async def check_status(self, payment_id: str) -> str:
        """Check payment status"""
        try:
            qr_payment = xendit.QRCode.get(qr_code_id=payment_id)
            return qr_payment.status  # ACTIVE, COMPLETED, EXPIRED
        except Exception as e:
            raise Exception(f"Status check failed: {str(e)}")
```

**File: `services/delivery_service.py`**
```python
"""
Auto-delivery service
"""
from database.models import Order, Account, Product
from database.session import get_db
from datetime import datetime
from telegram import Bot
from config import BOT_TOKEN

class DeliveryService:
    def __init__(self):
        self.bot = Bot(BOT_TOKEN)
    
    async def deliver_order(self, order: Order):
        """Auto-deliver account to user"""
        db = get_db()
        
        try:
            # Get available account
            account = db.query(Account).filter_by(
                product_id=order.product_id,
                status='available'
            ).first()
            
            if not account:
                # No stock available - alert admin
                await self._alert_admin_no_stock(order)
                return False
            
            # Mark account as sold
            account.status = 'sold'
            account.sold_to_order_id = order.order_id
            account.sold_at = datetime.now()
            
            # Update order
            order.status = 'delivered'
            order.delivered_at = datetime.now()
            order.delivered_account_id = account.id
            
            # Update product stock count
            product = db.query(Product).filter_by(id=order.product_id).first()
            product.stock_count -= 1
            product.total_sold += 1
            
            db.commit()
            
            # Send account to user
            await self._send_account_to_user(order, account)
            
            return True
            
        except Exception as e:
            db.rollback()
            # Alert admin about delivery failure
            await self._alert_admin_delivery_failed(order, str(e))
            return False
    
    async def _send_account_to_user(self, order: Order, account: Account):
        """Send account credentials to user via Telegram"""
        product = order.product
        
        message = (
            "🎉 *PEMBAYARAN BERHASIL!*\n\n"
            f"Terima kasih telah berbelanja. Berikut detail akun Anda:\n\n"
            f"━━━━━━━━━━━━━━━━━━━\n"
            f"📦 *{product.name.upper()}*\n\n"
            f"📧 Email: `{account.email}`\n"
            f"🔑 Password: `{account.password}`\n\n"
        )
        
        if product.type == 'netflix':
            message += "🔗 Link Login: https://netflix.com/login\n\n"
        elif product.type == 'spotify':
            message += "🔗 Link Login: https://spotify.com/login\n\n"
        elif product.type == 'youtube':
            message += "🔗 Link Login: https://youtube.com/premium\n\n"
        
        message += (
            "⚠️ *PENTING:*\n"
            "• Jangan ganti password/email\n"
            "• Jangan share akun ke orang lain\n"
            "• Garansi 7 hari (replace jika bermasalah)\n"
            "━━━━━━━━━━━━━━━━━━━\n\n"
            f"Order ID: `{order.order_id}`\n"
            f"Invoice: /invoice_{order.order_id}\n\n"
            "Apakah akun sudah berfungsi dengan baik?"
        )
        
        # Keyboard for feedback
        from telegram import InlineKeyboardButton, InlineKeyboardMarkup
        keyboard = [
            [
                InlineKeyboardButton("✅ Ya, Berfungsi", callback_data=f"feedback_ok_{order.order_id}"),
                InlineKeyboardButton("❌ Ada Masalah", callback_data=f"feedback_bad_{order.order_id}")
            ]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        
        await self.bot.send_message(
            chat_id=order.user_id,
            text=message,
            reply_markup=reply_markup,
            parse_mode='Markdown'
        )
    
    async def _alert_admin_no_stock(self, order: Order):
        """Alert admin when stock is empty"""
        # TODO: Implement admin notification
        pass
    
    async def _alert_admin_delivery_failed(self, order: Order, error: str):
        """Alert admin when delivery fails"""
        # TODO: Implement admin notification
        pass
```

### **4. Webhook Handler**

**File: `webhook_server.py`**
```python
"""
Webhook server untuk menerima payment notifications
"""
from flask import Flask, request, jsonify
import asyncio
from services.order_manager import OrderManager
from config import XENDIT_CALLBACK_TOKEN
import logging

app = Flask(__name__)
order_manager = OrderManager()
logger = logging.getLogger(__name__)

@app.route('/webhook/xendit', methods=['POST'])
def xendit_webhook():
    """Handle Xendit payment webhook"""
    try:
        # Verify callback token
        callback_token = request.headers.get('X-CALLBACK-TOKEN')
        if callback_token != XENDIT_CALLBACK_TOKEN:
            logger.warning("Invalid webhook callback token")
            return jsonify({'error': 'Unauthorized'}), 401
        
        # Parse webhook data
        data = request.json
        external_id = data.get('external_id')  # order_id
        status = data.get('status')
        amount = data.get('amount')
        
        logger.info(f"Webhook received: {external_id} - {status}")
        
        # Process based on status
        if status == 'COMPLETED':
            # Payment success - trigger delivery
            asyncio.run(order_manager.mark_as_paid(external_id))
            logger.info(f"Order {external_id} marked as paid and delivered")
        
        elif status == 'EXPIRED':
            # Payment expired
            # TODO: Mark order as expired
            logger.info(f"Order {external_id} payment expired")
        
        return jsonify({'success': True}), 200
        
    except Exception as e:
        logger.error(f"Webhook processing error: {str(e)}")
        return jsonify({'error': str(e)}), 500

@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint"""
    return jsonify({'status': 'ok'}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000)
```

### **5. Database Models**

**File: `database/models.py`**
```python
"""
SQLAlchemy database models
"""
from sqlalchemy import Column, Integer, String, Boolean, DateTime, Text, ForeignKey
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import relationship
from datetime import datetime

Base = declarative_base()

class Product(Base):
    __tablename__ = 'products'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(255), nullable=False)
    slug = Column(String(100), unique=True, nullable=False)
    type = Column(String(50), nullable=False)  # netflix, spotify, youtube
    duration = Column(String(20))  # 1month, 3month, 1year
    price = Column(Integer, nullable=False)
    description = Column(Text)
    stock_count = Column(Integer, default=0)
    total_sold = Column(Integer, default=0)
    active = Column(Boolean, default=True)
    image_url = Column(String(500))
    created_at = Column(DateTime, default=datetime.now)
    updated_at = Column(DateTime, default=datetime.now, onupdate=datetime.now)
    
    # Relationships
    orders = relationship("Order", back_populates="product")
    accounts = relationship("Account", back_populates="product")

class Order(Base):
    __tablename__ = 'orders'
    
    id = Column(Integer, primary_key=True)
    order_id = Column(String(50), unique=True, nullable=False)
    user_id = Column(Integer, nullable=False)
    username = Column(String(100))
    first_name = Column(String(100))
    product_id = Column(Integer, ForeignKey('products.id'), nullable=False)
    quantity = Column(Integer, default=1)
    total_price = Column(Integer, nullable=False)
    
    # Payment
    payment_method = Column(String(20), default='qris')
    payment_provider = Column(String(20), default='xendit')
    payment_id = Column(String(100))
    payment_url = Column(String(500))
    qr_code_url = Column(String(500))
    
    # Status & timestamps
    status = Column(String(20), default='pending')  # pending, paid, delivered, expired, cancelled
    created_at = Column(DateTime, default=datetime.now)
    paid_at = Column(DateTime)
    delivered_at = Column(DateTime)
    expires_at = Column(DateTime)
    cancelled_at = Column(DateTime)
    
    # Delivery
    delivered_account_id = Column(Integer, ForeignKey('accounts.id'))
    
    # Metadata
    notes = Column(Text)
    user_feedback = Column(String(20))  # ok, bad
    
    # Relationships
    product = relationship("Product", back_populates="orders")
    delivered_account = relationship("Account", foreign_keys=[delivered_account_id])

class Account(Base):
    __tablename__ = 'accounts'
    
    id = Column(Integer, primary_key=True)
    product_id = Column(Integer, ForeignKey('products.id'), nullable=False)
    email = Column(String(255))
    password = Column(String(255))
    cookie = Column(Text)
    status = Column(String(20), default='available')  # available, reserved, sold, invalid
    reserved_by_order_id = Column(String(50))
    sold_to_order_id = Column(String(50))
    notes = Column(Text)
    created_at = Column(DateTime, default=datetime.now)
    reserved_at = Column(DateTime)
    sold_at = Column(DateTime)
    
    # Relationships
    product = relationship("Product", back_populates="accounts")

class Transaction(Base):
    __tablename__ = 'transactions'
    
    id = Column(Integer, primary_key=True)
    order_id = Column(String(50), nullable=False)
    event_type = Column(String(50), nullable=False)
    event_data = Column(Text)
    amount = Column(Integer)
    created_at = Column(DateTime, default=datetime.now)
    created_by = Column(String(20), default='system')

class AdminUser(Base):
    __tablename__ = 'admin_users'
    
    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, unique=True, nullable=False)
    username = Column(String(100))
    role = Column(String(20), default='admin')
    active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.now)
```

---

## 🔧 Configuration

**File: `config.py`**
```python
"""
Application configuration
"""
import os
from dotenv import load_dotenv

load_dotenv()

# Bot
BOT_TOKEN = os.getenv('TELEGRAM_BOT_TOKEN')

# Database
DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///data/orders.db')

# Payment Gateway (Xendit)
XENDIT_API_KEY = os.getenv('XENDIT_API_KEY')
XENDIT_CALLBACK_TOKEN = os.getenv('XENDIT_CALLBACK_TOKEN')

# Application
APP_URL = os.getenv('APP_URL', 'https://yourdomain.com')
WEBHOOK_URL = f"{APP_URL}/webhook"
WEBHOOK_PORT = int(os.getenv('WEBHOOK_PORT', 8000))

# Features
PAYMENT_EXPIRY_MINUTES = int(os.getenv('PAYMENT_EXPIRY_MINUTES', 15))
MAX_ORDERS_PER_USER_PER_HOUR = int(os.getenv('MAX_ORDERS_PER_USER_PER_HOUR', 5))
ENABLE_MAINTENANCE = os.getenv('ENABLE_MAINTENANCE', 'false').lower() == 'true'

# Admin
ADMIN_USER_IDS = [int(x) for x in os.getenv('ADMIN_USER_IDS', '').split(',') if x]

# Optional
SENTRY_DSN = os.getenv('SENTRY_DSN')
REDIS_URL = os.getenv('REDIS_URL')
```

---

## 🐳 Docker Deployment

**File: `Dockerfile`**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Create data directory
RUN mkdir -p /app/data

# Expose webhook port
EXPOSE 8000

# Run both bot and webhook server
CMD ["python", "main.py"]
```

**File: `docker-compose.yml`**
```yaml
version: '3.8'

services:
  bot:
    build: .
    container_name: auto-order-bot
    restart: unless-stopped
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    environment:
      - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
      - XENDIT_API_KEY=${XENDIT_API_KEY}
      - XENDIT_CALLBACK_TOKEN=${XENDIT_CALLBACK_TOKEN}
      - APP_URL=${APP_URL}
      - DATABASE_URL=sqlite:///data/orders.db
    ports:
      - "8000:8000"
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

---

## 📊 Deployment Flow

```
1. Development (Local)
   ├─ venv/bin/python bot.py
   ├─ Test dengan ngrok untuk webhook
   └─ SQLite database

2. Staging (CT 104)
   ├─ Docker build & run
   ├─ Expose port via nginx
   ├─ SSL dengan certbot
   └─ Webhook URL configured

3. Production
   ├─ PostgreSQL database
   ├─ Redis caching
   ├─ Load balancer (optional)
   └─ Monitoring & alerts
```

---

**Document Status:** ✅ Complete  
**Next:** Implementation Phase
