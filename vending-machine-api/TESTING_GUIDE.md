# Testing Guide - Verify All Fixes

## Prerequisites

```powershell
# Install Python (if not already installed)
# Download from https://www.python.org/downloads/

# Navigate to project
cd "c:\Users\hp\OneDrive\Desktop\assignment\vending-machine-api"

# Create virtual environment
python -m venv .venv

# Activate virtual environment
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Running the Application

```powershell
# Start the server
uvicorn app.main:app --reload

# Server will run at: http://127.0.0.1:8000
# API Documentation: http://127.0.0.1:8000/docs
```

---

## Test Cases to Verify Fixes

### ✅ Test 1: Cascade Deletion (Bug #1 & #2)

**Before Fix**: Deleting a slot left orphaned items in database  
**After Fix**: Deleting a slot removes all its items

```bash
# 1. Create a slot
POST http://127.0.0.1:8000/slots
{
  "code": "A1",
  "capacity": 10
}

# 2. Add items to slot
POST http://127.0.0.1:8000/slots/{slot_id}/items
{
  "name": "Coke",
  "price": 40,
  "quantity": 5
}

# 3. Delete the slot
DELETE http://127.0.0.1:8000/slots/{slot_id}

# 4. Try to get the item (should return 404)
GET http://127.0.0.1:8000/items/{item_id}
```

**Expected**: Item should be deleted automatically ✅

---

### ✅ Test 2: Capacity Validation (Bug #3)

**Before Fix**: Inverted logic blocked valid additions  
**After Fix**: Only blocks when capacity is exceeded

```bash
# 1. Create slot with capacity 10
POST http://127.0.0.1:8000/slots
{
  "code": "B1",
  "capacity": 10
}

# 2. Add 8 items (should succeed)
POST http://127.0.0.1:8000/slots/{slot_id}/items
{
  "name": "Pepsi",
  "price": 35,
  "quantity": 8
}

# 3. Try to add 5 more (should fail - exceeds capacity)
POST http://127.0.0.1:8000/slots/{slot_id}/items
{
  "name": "Sprite",
  "price": 30,
  "quantity": 5
}
```

**Expected**: First add succeeds, second fails with "Total items would exceed slot capacity" ✅

---

### ✅ Test 3: Timestamp Update (Bug #4)

**Before Fix**: updated_at didn't change when price updated  
**After Fix**: updated_at reflects the change time

```bash
# 1. Create slot and add item
POST http://127.0.0.1:8000/slots
{
  "code": "C1",
  "capacity": 10
}

POST http://127.0.0.1:8000/slots/{slot_id}/items
{
  "name": "Fanta",
  "price": 30,
  "quantity": 5
}

# 2. Note the updated_at timestamp
GET http://127.0.0.1:8000/items/{item_id}

# 3. Wait 2 seconds, then update price
PATCH http://127.0.0.1:8000/items/{item_id}/price
{
  "price": 35
}

# 4. Check updated_at timestamp (should be newer)
GET http://127.0.0.1:8000/items/{item_id}
```

**Expected**: updated_at timestamp should change after price update ✅

---

### ✅ Test 4: Bulk Add Capacity & Atomicity (Bug #5)

**Before Fix**: Could exceed capacity, current_item_count not updated, partial commits  
**After Fix**: Validates total capacity, updates counter, single commit

```bash
# 1. Create slot with capacity 10
POST http://127.0.0.1:8000/slots
{
  "code": "D1",
  "capacity": 10
}

# 2. Bulk add items totaling 12 (should fail)
POST http://127.0.0.1:8000/slots/{slot_id}/items/bulk
{
  "items": [
    {"name": "Coke", "price": 40, "quantity": 6},
    {"name": "Pepsi", "price": 35, "quantity": 6}
  ]
}

# 3. Bulk add items totaling 8 (should succeed)
POST http://127.0.0.1:8000/slots/{slot_id}/items/bulk
{
  "items": [
    {"name": "Coke", "price": 40, "quantity": 4},
    {"name": "Pepsi", "price": 35, "quantity": 4}
  ]
}

# 4. Check slot's current_item_count
GET http://127.0.0.1:8000/slots
```

**Expected**: First bulk add fails, second succeeds, current_item_count shows 8 ✅

---

### ✅ Test 5: Price Validation (Bug #6)

**Before Fix**: Could create items with price=0  
**After Fix**: Price must be > 0

```bash
# Try to create item with price=0 (should fail)
POST http://127.0.0.1:8000/slots/{slot_id}/items
{
  "name": "Free Item",
  "price": 0,
  "quantity": 5
}
```

**Expected**: Validation error - "Input should be greater than 0" ✅

---

### ✅ Test 6: Change Breakdown (Bug #7)

**Before Fix**: Missing 1 and 2 rupee denominations  
**After Fix**: Includes all denominations [1, 2, 5, 10, 20, 50, 100]

```bash
# Test small change amounts
GET http://127.0.0.1:8000/purchase/change-breakdown?change=3
GET http://127.0.0.1:8000/purchase/change-breakdown?change=7
GET http://127.0.0.1:8000/purchase/change-breakdown?change=123
```

**Expected Results**:
- change=3: `{"3": {"2": 1, "1": 1}}`
- change=7: `{"7": {"5": 1, "2": 1}}`
- change=123: `{"123": {"100": 1, "20": 1, "2": 1, "1": 1}}` ✅

---

## Complete Test Sequence

```bash
# Health check
GET http://127.0.0.1:8000/health

# Create slots
POST /slots {"code": "A1", "capacity": 10}
POST /slots {"code": "B1", "capacity": 5}

# Add items
POST /slots/{slot_id}/items {"name": "Coke", "price": 40, "quantity": 5}
POST /slots/{slot_id}/items/bulk {"items": [...]}

# View data
GET /slots
GET /slots/full-view
GET /slots/{slot_id}/items

# Update price
PATCH /items/{item_id}/price {"price": 45}

# Purchase
POST /purchase {"item_id": "...", "cash_inserted": 50}

# Remove items
DELETE /slots/{slot_id}/items/{item_id}?quantity=2
DELETE /slots/{slot_id}/items

# Delete slot
DELETE /slots/{slot_id}
```

---

## Expected Behavior Summary

✅ All validation errors return appropriate HTTP status codes  
✅ Database maintains referential integrity  
✅ Timestamps update correctly  
✅ Capacity limits are enforced  
✅ Transactions are atomic  
✅ Price must be positive  
✅ Change breakdown uses all denominations  

---

## Common Issues During Testing

### Issue: Database already exists with old schema
**Solution**: Delete `vending.db` file and restart the server

### Issue: Virtual environment not activated
**Solution**: Run `.venv\Scripts\activate` before starting server

### Issue: Port 8000 already in use
**Solution**: Use different port: `uvicorn app.main:app --reload --port 8001`

---

## Database Inspection (Optional)

```powershell
# Install sqlite browser or use command line
sqlite3 vending.db

# View tables
.tables

# View schema
.schema slots
.schema items

# Check cascade works
SELECT * FROM items WHERE slot_id = 'some-deleted-slot-id';
# Should return nothing after slot deletion
```

---

All tests should pass with the fixes applied! 🎉
