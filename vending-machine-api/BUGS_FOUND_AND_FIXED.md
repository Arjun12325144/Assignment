# 🐛 Bugs Found and Fixed - Vending Machine API

This document details all bugs discovered in the codebase and how they were fixed.

---

## **Bug #1: Incorrect Cascade Deletion Configuration**

### 📍 Location
`app/models.py` - Line 24

### 🔴 Problem
```python
items = relationship("Item", back_populates="slot", cascade="save-update, merge")
```

The cascade configuration was set to `"save-update, merge"` which does NOT delete items when a slot is deleted. This violates database integrity and leaves orphaned items.

### ✅ Fix
```python
items = relationship("Item", back_populates="slot", cascade="all, delete-orphan")
```

### 💡 Explanation for Interview
"The cascade setting controls what happens to related items when a slot is deleted. The original `save-update, merge` only propagates saves and merges, but doesn't delete children. By using `all, delete-orphan`, when you delete a slot, all its items are automatically deleted, maintaining referential integrity. Additionally, I changed the ForeignKey from `ondelete='SET NULL'` to `ondelete='CASCADE'` and made `slot_id` NOT NULL since an item must belong to a slot."

---

## **Bug #2: Foreign Key Constraint Mismatch**

### 📍 Location
`app/models.py` - Line 34

### 🔴 Problem
```python
slot_id = Column(CHAR(36), ForeignKey("slots.id", ondelete="SET NULL"), nullable=True)
```

The foreign key was set to `SET NULL` on delete, which conflicts with business logic. An item should not exist without a slot.

### ✅ Fix
```python
slot_id = Column(CHAR(36), ForeignKey("slots.id", ondelete="CASCADE"), nullable=False)
```

### 💡 Explanation for Interview
"Items cannot exist without a slot in a vending machine. The original code allowed `slot_id` to be NULL and set it to NULL when a slot was deleted, creating orphaned items. By making it `nullable=False` and using `CASCADE`, we enforce that items must have a slot and are automatically deleted when their slot is removed."

---

## **Bug #3: Inverted Logic in Capacity Validation**

### 📍 Location
`app/services/item_service.py` - Lines 13-14

### 🔴 Problem
```python
if slot.current_item_count + data.quantity > slot.capacity:
    raise ValueError("capacity_exceeded")
if slot.current_item_count + data.quantity < settings.MAX_ITEMS_PER_SLOT:
    raise ValueError("capacity_exceeded")
```

The second condition has **inverted logic** - it raises `capacity_exceeded` when the count is LESS than the maximum. This would prevent valid additions and only allow additions that exceed capacity!

### ✅ Fix
Remove the second condition entirely:
```python
if slot.current_item_count + data.quantity > slot.capacity:
    raise ValueError("capacity_exceeded")
```

### 💡 Explanation for Interview
"This is a classic logic bug. The second check used `<` (less than) when it should logically be `>` (greater than), or more likely, it's a completely redundant check that was left in by mistake. Since we already check against `slot.capacity`, we don't need a second check against `MAX_ITEMS_PER_SLOT`. This bug would block all valid additions where the total would be less than MAX_ITEMS_PER_SLOT."

---

## **Bug #4: Updated Timestamp Not Being Updated**

### 📍 Location
`app/services/item_service.py` - Lines 58-63

### 🔴 Problem
```python
def update_item_price(db: Session, item_id: str, price: int) -> None:
    item = get_item_by_id(db, item_id)
    if not item:
        raise ValueError("item_not_found")
    prev_updated = item.updated_at  # ❌ Saves old timestamp
    item.price = price
    item.updated_at = prev_updated  # ❌ Sets it back to old value!
    db.commit()
```

The code explicitly preserves the old `updated_at` timestamp, defeating the purpose of tracking when the price was last updated.

### ✅ Fix
```python
def update_item_price(db: Session, item_id: str, price: int) -> None:
    item = get_item_by_id(db, item_id)
    if not item:
        raise ValueError("item_not_found")
    item.price = price
    db.commit()
```

### 💡 Explanation for Interview
"The `updated_at` column should automatically update whenever a record is modified, thanks to the `onupdate=datetime.utcnow` in the model definition. However, the code was explicitly preserving and resetting the old timestamp, which prevented tracking when price changes occurred. Removing those lines allows SQLAlchemy's `onupdate` to work correctly."

---

## **Bug #5: Bulk Add Missing Capacity Validation**

### 📍 Location
`app/services/item_service.py` - Lines 27-39

### 🔴 Problem
```python
def bulk_add_items(db: Session, slot_id: str, entries: list[ItemBulkEntry]) -> int:
    slot = db.query(Slot).filter(Slot.id == slot_id).first()
    if not slot:
        raise ValueError("slot_not_found")
    added = 0
    for e in entries:
        if e.quantity <= 0:
            continue
        item = Item(name=e.name, price=e.price, slot_id=slot_id, quantity=e.quantity)
        db.add(item)
        added += 1
        db.commit()  # ❌ Individual commits cause race conditions
        time.sleep(0.05)
    return added
```

**Multiple issues:**
1. No capacity validation before adding items
2. Committing after each item (atomicity violation)
3. `current_item_count` not updated
4. Race conditions due to `time.sleep()` and individual commits

### ✅ Fix
```python
def bulk_add_items(db: Session, slot_id: str, entries: list[ItemBulkEntry]) -> int:
    slot = db.query(Slot).filter(Slot.id == slot_id).first()
    if not slot:
        raise ValueError("slot_not_found")
    
    # Calculate total quantity to add
    total_quantity = sum(e.quantity for e in entries if e.quantity > 0)
    
    # Check capacity before adding anything
    if slot.current_item_count + total_quantity > slot.capacity:
        raise ValueError("capacity_exceeded")
    
    added = 0
    for e in entries:
        if e.quantity <= 0:
            continue
        item = Item(name=e.name, price=e.price, slot_id=slot_id, quantity=e.quantity)
        db.add(item)
        slot.current_item_count += e.quantity
        added += 1
    
    # Single commit for atomicity
    db.commit()
    return added
```

### 💡 Explanation for Interview
"This function had multiple critical bugs:
1. **No capacity validation** - it would add items even if they exceeded slot capacity
2. **Missing counter update** - `current_item_count` was never incremented
3. **Atomicity violation** - committing after each item meant partial success was possible if an error occurred mid-way
4. **Race condition vulnerability** - the artificial `time.sleep()` and multiple commits made it susceptible to concurrent operations

The fix validates total capacity upfront, updates the counter for each item, and commits everything in a single transaction."

---

## **Bug #6: Incorrect Price Validation**

### 📍 Location
`app/schemas.py` - Lines 21, 28

### 🔴 Problem
```python
class ItemCreate(BaseModel):
    name: str
    price: int = Field(..., ge=0)  # ❌ Allows price = 0
    quantity: int = Field(..., gt=0)

class ItemBulkEntry(BaseModel):
    name: str
    price: int = Field(..., ge=0)  # ❌ Allows price = 0
    quantity: int = Field(..., gt=0)
```

The validation used `ge=0` (greater than or equal to 0), allowing items to have a price of 0, which doesn't make business sense for a vending machine.

### ✅ Fix
```python
class ItemCreate(BaseModel):
    name: str
    price: int = Field(..., gt=0)  # price must be greater than 0
    quantity: int = Field(..., gt=0)

class ItemBulkEntry(BaseModel):
    name: str
    price: int = Field(..., gt=0)  # price must be greater than 0
    quantity: int = Field(..., gt=0)
```

### 💡 Explanation for Interview
"According to the API specification, price must be greater than 0 (`price > 0`). The schemas were using `ge=0` which allows zero-priced items. This violates business logic - you shouldn't be able to add free items to a vending machine. Changed to `gt=0` to enforce positive prices."

---

## **Bug #7: Missing Denominations in Config**

### 📍 Location
`app/config.py` - Line 7

### 🔴 Problem
```python
SUPPORTED_DENOMINATIONS: list[int] = [5, 10, 20, 50, 100]
```

The API specification requires `[1, 2, 5, 10, 20, 50, 100]` but the config was missing 1 and 2 rupee denominations.

### ✅ Fix
```python
SUPPORTED_DENOMINATIONS: list[int] = [1, 2, 5, 10, 20, 50, 100]
```

### 💡 Explanation for Interview
"The supported denominations were incomplete. The API spec explicitly lists `[1, 2, 5, 10, 20, 50, 100]` but the config only had `[5, 10, 20, 50, 100]`, missing 1 and 2 rupee coins. This would cause incorrect change breakdowns for small amounts. While the change breakdown algorithm would still work, it wouldn't match the expected denominations."

---

## **Bug #8: Unnecessary Race Condition Demo Code**

### 📍 Location
- `app/services/item_service.py` - Line 1, Line 37
- `app/services/purchase_service.py` - Line 1, Line 11

### 🔴 Problem
```python
import time
# ... later in code ...
time.sleep(0.05)  # demo: widens race window for concurrent purchase/restock
```

These were intentional "demo bugs" to create race conditions, but they serve no purpose in production code.

### ✅ Fix
Removed the `time` import and all `time.sleep()` calls.

### 💡 Explanation for Interview
"These were artificial delays added to demonstrate race conditions. In production code, they would unnecessarily slow down operations and could cause real concurrency issues. I removed them as part of making the code production-ready."

---

## 🎯 Summary

| Bug # | Type | Severity | Component |
|-------|------|----------|-----------|
| 1 | Data Integrity | 🔴 Critical | Database Model |
| 2 | Data Integrity | 🔴 Critical | Database Model |
| 3 | Logic Error | 🔴 Critical | Business Logic |
| 4 | Data Tracking | 🟡 Medium | Business Logic |
| 5 | Data Integrity + Race Condition | 🔴 Critical | Business Logic |
| 6 | Validation | 🟡 Medium | Input Validation |
| 7 | Configuration | 🟡 Medium | Configuration |
| 8 | Performance | 🟢 Low | Code Quality |

---

## 🚀 Testing the Fixes

To verify all bugs are fixed:

```bash
# Set up virtual environment
python -m venv .venv
.venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Run the application
uvicorn app.main:app --reload

# Test at http://127.0.0.1:8000/docs
```

Key test scenarios:
1. ✅ Delete a slot and verify items are also deleted
2. ✅ Try to add items exceeding capacity
3. ✅ Update item price and check updated_at timestamp
4. ✅ Bulk add items and verify capacity validation
5. ✅ Try to create item with price=0 (should fail)
6. ✅ Test change breakdown with small amounts (1, 2 rupees)

---

## 🎤 Interview Tips

**When explaining these bugs:**
1. **Start with the symptom** - "What would happen if this bug wasn't fixed?"
2. **Explain the root cause** - "Why did this bug occur?"
3. **Describe your fix** - "How did I solve it?"
4. **Discuss the impact** - "What could go wrong in production?"

**Key talking points:**
- **Bug #1 & #2**: Database integrity and proper relationship management
- **Bug #3**: Logic errors and defensive programming
- **Bug #4**: Importance of audit trails and timestamp tracking
- **Bug #5**: ACID properties (Atomicity, Consistency, Isolation, Durability)
- **Bug #6**: Input validation and business rules
- **Bug #7**: Configuration management and adherence to specifications

Good luck with your interview! 🎉
