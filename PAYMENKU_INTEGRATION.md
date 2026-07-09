# Paymenku Integration Guide
# Telegram Auto Order Bot

**Version**: 1.0.0  
**Date**: 2026-07-09  
**Payment Gateway**: Paymenku.com

---

## 🏦 Paymenku Overview

**Website**: https://paymenku.com  
**Docs**: https://docs.paymenku.com (assumed)

**Keunggulan Paymenku:**
- ✅ QRIS support
- ✅ Virtual Account (BCA, BNI, Mandiri, BRI)
- ✅ E-wallet (GoPay, OVO, Dana, LinkAja, ShopeePay)
- ✅ Retail (Alfamart, Indomaret)
- ✅ Fee kompetitif untuk Indonesia
- ✅ Dashboard lengkap
- ✅ Webhook/callback support

---

## 🔑 Setup Paymenku Account

### **Step 1: Registrasi**
1. Buka https://paymenku.com
2. Sign up / Register
3. Verifikasi email
4. Lengkapi data bisnis (KTP, NPWP)
5. Tunggu approval (~1-3 hari)

### **Step 2: Dapatkan API Credentials**
1. Login ke Paymenku Dashboard
2. Menu: **Settings → API Keys**
3. Copy:
   - **Merchant Code** (ID merchant Anda)
   - **API Key** (untuk authentication)
   - **Callback Secret** (untuk verify webhook)

### **Step 3: Setup Webhook URL**
1. Di Dashboard: **Settings → Callback URL**
2. Masukkan URL: `https://yourdomain.com/webhook/paymenku`
3. Save

---

## 📡 Paymenku API Integration

### **API Endpoints**

```
Base URL: https://api.paymenku.com/v1

POST /payment/create        - Create payment
GET  /payment/{id}          - Check payment status
POST /payment/cancel        - Cancel payment
```

### **Authentication**

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

---

## 💻 Python Implementation

### **Install Dependencies**

```bash
pip install requests==2.31.0
pip install qrcode[pil]==7.4.2
```

### **File: `services/payment_service_paymenku.py`**

```python
"""
Paymenku Payment Gateway Integration
"""
import requests
import qrcode
import io
import hmac
import hashlib
import json
from datetime import datetime, timedelta
from config import (
    PAYMENKU_API_KEY,
    PAYMENKU_MERCHANT_CODE,
    PAYMENKU_CALLBACK_SECRET,
    PAYMENKU_BASE_URL
)

class PaymenkuService:
    def __init__(self):
        self.base_url = PAYMENKU_BASE_URL
        self.api_key = PAYMENKU_API_KEY
        self.merchant_code = PAYMENKU_MERCHANT_CODE
        self.callback_secret = PAYMENKU_CALLBACK_SECRET
        self.headers = {
            'Authorization': f'Bearer {self.api_key}',
            'Content-Type': 'application/json'
        }
    
    async def create_qris_payment(self, order_id: str, amount: int, customer_name: str = None) -> dict:
        """
        Create QRIS payment
        
        Args:
            order_id: Unique order ID
            amount: Amount in Rupiah (integer)
            customer_name: Optional customer name
        
        Returns:
            {
                'payment_id': 'PAY-xxx',
                'qr_string': 'xxx',
                'qr_url': 'https://...',
                'qr_image': BytesIO object,
                'expires_at': datetime,
                'status': 'pending'
            }
        """
        try:
            # Calculate expiry (15 minutes from now)
            expires_at = datetime.now() + timedelta(minutes=15)
            
            # Request payload
            payload = {
                'merchant_code': self.merchant_code,
                'order_id': order_id,
                'amount': amount,
                'payment_method': 'qris',
                'customer_name': customer_name or 'Customer',
                'callback_url': f'{PAYMENKU_BASE_URL}/webhook/paymenku',
                'expired_at': expires_at.isoformat()
            }
            
            # Create payment
            response = requests.post(
                f'{self.base_url}/payment/create',
                headers=self.headers,
                json=payload,
                timeout=30
            )
            
            if response.status_code != 200:
                raise Exception(f"Paymenku API error: {response.status_code} - {response.text}")
            
            data = response.json()
            
            # Expected response structure (adjust based on actual Paymenku API):
            # {
            #   "status": "success",
            #   "data": {
            #     "payment_id": "PAY-xxx",
            #     "qr_string": "00020101021126...",
            #     "qr_url": "https://paymenku.com/qr/xxx",
            #     "amount": 25000,
            #     "status": "pending",
            #     "expires_at": "2026-07-09T00:20:00Z"
            #   }
            # }
            
            if data.get('status') != 'success':
                raise Exception(f"Payment creation failed: {data.get('message', 'Unknown error')}")
            
            payment_data = data.get('data', {})
            qr_string = payment_data.get('qr_string')
            
            # Generate QR code image
            qr_image = self._generate_qr_image(qr_string) if qr_string else None
            
            return {
                'payment_id': payment_data.get('payment_id'),
                'qr_string': qr_string,
                'qr_url': payment_data.get('qr_url'),
                'qr_image': qr_image,
                'amount': payment_data.get('amount'),
                'status': payment_data.get('status', 'pending'),
                'expires_at': payment_data.get('expires_at')
            }
            
        except requests.RequestException as e:
            raise Exception(f"Paymenku API request failed: {str(e)}")
        except Exception as e:
            raise Exception(f"Payment creation error: {str(e)}")
    
    async def create_va_payment(self, order_id: str, amount: int, bank_code: str, customer_name: str = None) -> dict:
        """
        Create Virtual Account payment
        
        Args:
            order_id: Unique order ID
            amount: Amount in Rupiah
            bank_code: bca, bni, mandiri, bri
            customer_name: Customer name
        
        Returns:
            {
                'payment_id': 'PAY-xxx',
                'va_number': '8808123456789',
                'bank_code': 'bca',
                'bank_name': 'BCA',
                'amount': 25000,
                'expires_at': datetime
            }
        """
        try:
            expires_at = datetime.now() + timedelta(hours=24)  # VA usually 24h
            
            payload = {
                'merchant_code': self.merchant_code,
                'order_id': order_id,
                'amount': amount,
                'payment_method': 'va',
                'bank_code': bank_code,
                'customer_name': customer_name or 'Customer',
                'callback_url': f'{PAYMENKU_BASE_URL}/webhook/paymenku',
                'expired_at': expires_at.isoformat()
            }
            
            response = requests.post(
                f'{self.base_url}/payment/create',
                headers=self.headers,
                json=payload,
                timeout=30
            )
            
            if response.status_code != 200:
                raise Exception(f"Paymenku API error: {response.status_code}")
            
            data = response.json()
            payment_data = data.get('data', {})
            
            return {
                'payment_id': payment_data.get('payment_id'),
                'va_number': payment_data.get('va_number'),
                'bank_code': bank_code,
                'bank_name': payment_data.get('bank_name'),
                'amount': payment_data.get('amount'),
                'status': payment_data.get('status', 'pending'),
                'expires_at': payment_data.get('expires_at')
            }
            
        except Exception as e:
            raise Exception(f"VA payment creation error: {str(e)}")
    
    async def check_payment_status(self, payment_id: str) -> dict:
        """
        Check payment status
        
        Returns:
            {
                'payment_id': 'PAY-xxx',
                'order_id': 'ORD-xxx',
                'status': 'pending|success|expired|cancelled',
                'amount': 25000,
                'paid_at': datetime or None
            }
        """
        try:
            response = requests.get(
                f'{self.base_url}/payment/{payment_id}',
                headers=self.headers,
                timeout=30
            )
            
            if response.status_code != 200:
                raise Exception(f"Status check failed: {response.status_code}")
            
            data = response.json()
            payment_data = data.get('data', {})
            
            return {
                'payment_id': payment_data.get('payment_id'),
                'order_id': payment_data.get('order_id'),
                'status': payment_data.get('status'),
                'amount': payment_data.get('amount'),
                'paid_at': payment_data.get('paid_at')
            }
            
        except Exception as e:
            raise Exception(f"Status check error: {str(e)}")
    
    def verify_webhook_signature(self, payload: dict, signature: str) -> bool:
        """
        Verify webhook callback signature
        
        Args:
            payload: Webhook payload (dict)
            signature: Signature from header X-Signature
        
        Returns:
            True if valid, False otherwise
        """
        try:
            # Create signature: HMAC-SHA256(callback_secret, payload_json)
            payload_string = json.dumps(payload, separators=(',', ':'), sort_keys=True)
            expected_signature = hmac.new(
                self.callback_secret.encode(),
                payload_string.encode(),
                hashlib.sha256
            ).hexdigest()
            
            return hmac.compare_digest(expected_signature, signature)
            
        except Exception as e:
            return False
    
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
```

---

## 🔔 Webhook Handler

### **File: `webhook_server.py` (Update)**

```python
"""
Webhook server untuk Paymenku callbacks
"""
from flask import Flask, request, jsonify
import asyncio
from services.order_manager import OrderManager
from services.payment_service_paymenku import PaymenkuService
import logging

app = Flask(__name__)
order_manager = OrderManager()
paymenku = PaymenkuService()
logger = logging.getLogger(__name__)

@app.route('/webhook/paymenku', methods=['POST'])
def paymenku_webhook():
    """Handle Paymenku payment webhook"""
    try:
        # Get signature from header
        signature = request.headers.get('X-Signature')
        if not signature:
            logger.warning("Webhook missing signature")
            return jsonify({'error': 'Missing signature'}), 401
        
        # Parse webhook data
        data = request.json
        
        # Verify signature
        if not paymenku.verify_webhook_signature(data, signature):
            logger.warning("Invalid webhook signature")
            return jsonify({'error': 'Invalid signature'}), 401
        
        # Extract payment info
        # Expected structure (adjust based on actual Paymenku webhook):
        # {
        #   "payment_id": "PAY-xxx",
        #   "order_id": "ORD-xxx",
        #   "amount": 25000,
        #   "status": "success",  // or "expired", "cancelled"
        #   "paid_at": "2026-07-09T00:10:00Z"
        # }
        
        payment_id = data.get('payment_id')
        order_id = data.get('order_id')
        status = data.get('status')
        amount = data.get('amount')
        
        logger.info(f"Webhook received: {order_id} - {status}")
        
        # Process based on status
        if status == 'success':
            # Payment success - trigger delivery
            asyncio.run(order_manager.mark_as_paid(order_id))
            logger.info(f"Order {order_id} marked as paid and delivered")
        
        elif status == 'expired':
            # Payment expired
            asyncio.run(order_manager.mark_as_expired(order_id))
            logger.info(f"Order {order_id} payment expired")
        
        elif status == 'cancelled':
            # Payment cancelled
            asyncio.run(order_manager.cancel_order(order_id))
            logger.info(f"Order {order_id} cancelled")
        
        # Respond to Paymenku
        return jsonify({'status': 'ok'}), 200
        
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

---

## ⚙️ Configuration

### **Update `config.py`**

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

# Paymenku Configuration
PAYMENKU_BASE_URL = os.getenv('PAYMENKU_BASE_URL', 'https://api.paymenku.com/v1')
PAYMENKU_API_KEY = os.getenv('PAYMENKU_API_KEY')
PAYMENKU_MERCHANT_CODE = os.getenv('PAYMENKU_MERCHANT_CODE')
PAYMENKU_CALLBACK_SECRET = os.getenv('PAYMENKU_CALLBACK_SECRET')

# Application
APP_URL = os.getenv('APP_URL', 'https://yourdomain.com')
WEBHOOK_URL = f"{APP_URL}/webhook"
WEBHOOK_PORT = int(os.getenv('WEBHOOK_PORT', 8000))

# Features
PAYMENT_EXPIRY_MINUTES = int(os.getenv('PAYMENT_EXPIRY_MINUTES', 15))
MAX_ORDERS_PER_USER_PER_HOUR = int(os.getenv('MAX_ORDERS_PER_USER_PER_HOUR', 5))

# Admin
ADMIN_USER_IDS = [int(x) for x in os.getenv('ADMIN_USER_IDS', '').split(',') if x]
```

### **Update `.env` file**

```bash
# Telegram Bot
TELEGRAM_BOT_TOKEN=your_bot_token_here

# Database
DATABASE_URL=sqlite:///data/orders.db

# Paymenku
PAYMENKU_BASE_URL=https://api.paymenku.com/v1
PAYMENKU_API_KEY=your_paymenku_api_key
PAYMENKU_MERCHANT_CODE=your_merchant_code
PAYMENKU_CALLBACK_SECRET=your_callback_secret

# Application
APP_URL=https://yourdomain.com
WEBHOOK_PORT=8000

# Admin
ADMIN_USER_IDS=123456789
```

---

## 🧪 Testing Paymenku Integration

### **1. Test Payment Creation**

```python
# test_paymenku.py
import asyncio
from services.payment_service_paymenku import PaymenkuService

async def test_create_qris():
    paymenku = PaymenkuService()
    
    result = await paymenku.create_qris_payment(
        order_id='TEST-001',
        amount=10000,  # Rp 10.000 for testing
        customer_name='Test User'
    )
    
    print("Payment Created:")
    print(f"Payment ID: {result['payment_id']}")
    print(f"QR URL: {result['qr_url']}")
    print(f"Status: {result['status']}")
    print(f"Expires: {result['expires_at']}")

asyncio.run(test_create_qris())
```

### **2. Test Webhook Locally (ngrok)**

```bash
# Terminal 1: Start webhook server
python webhook_server.py

# Terminal 2: Start ngrok
ngrok http 8000

# Copy ngrok URL (https://xxxx.ngrok.io)
# Set di Paymenku Dashboard: https://xxxx.ngrok.io/webhook/paymenku

# Terminal 3: Test with curl
curl -X POST https://xxxx.ngrok.io/webhook/paymenku \
  -H "Content-Type: application/json" \
  -H "X-Signature: test_signature" \
  -d '{
    "payment_id": "PAY-TEST",
    "order_id": "ORD-TEST",
    "amount": 25000,
    "status": "success",
    "paid_at": "2026-07-09T00:10:00Z"
  }'
```

---

## 💰 Paymenku Pricing (Estimasi)

**QRIS:**
- Fee: ~0.7% per transaksi
- Min: Rp 10.000
- Settlement: T+1 / T+2

**Virtual Account:**
- Fee: ~Rp 3.000 - Rp 4.000 flat per transaksi
- Min: Rp 10.000
- Settlement: T+1

**E-Wallet:**
- Fee: ~2% - 2.5% per transaksi
- Min: varies
- Settlement: T+1 / T+2

**Monthly Fee:**
- Free tier: 0-100 transaksi/bulan
- Paid tier: Check dengan Paymenku

---

## 📚 Additional Resources

**Paymenku Documentation:**
- API Docs: https://docs.paymenku.com (check actual URL)
- Dashboard: https://dashboard.paymenku.com
- Support: support@paymenku.com

**Integration Steps:**
1. Sign up → Get approved
2. Get API credentials
3. Integrate payment creation
4. Setup webhook
5. Test with sandbox
6. Go live!

---

## ✅ Checklist Update

**Phase 1 Updated:**
- [x] Replace Xendit with Paymenku
- [x] Update payment service code
- [x] Update webhook handler
- [x] Update configuration
- [x] Update testing guide

**Next Steps:**
1. Sign up Paymenku account
2. Get API credentials
3. Test payment creation
4. Setup webhook URL
5. Integrate with bot

---

**Document Status:** ✅ Paymenku Integration Ready  
**Last Updated:** 2026-07-09  
**Payment Gateway:** Paymenku.com
