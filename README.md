# 點數先進先出系統

### 已知限制：

1. 先進先出，行銷贈點先用 → 有償先用 → 無償最後
    
    解法：分順序 (find balance > 0 then sort by id or timestamp)
    
2. 無償可能有使用期限
    
    解法：每日排程處理
    
3. 點數退款時，贈送的點數保留，買點獲得的註銷
    
    解法：獲得的型態要分類
    
### Schema：
```
Table users {
  "id" integer [primary key]
}

Table user_wallets {
  "id" integer [primary key]
  "user_id" integer [ref: > users.id]
  "trusted" integer
  "bonus" integer 
}

Table v2025_orders {
  "id" integer [primary key]
  "user_id" integer [ref: > users.id]
}

Table point_programs {
  "id" integer [primary key]
  "price" integer
  "point" integer
}

Table point_orders {
  "id" integer [primary key, ref: < point_ledgers.ledgertable_id]
  "program_id" integer [ref: > point_programs.id]
  "user_id" integer [ref: > users.id]
  "amount" integer
  "status" tinyInt [note: "1:未付款, 2:已付款"]
}

Table point_rewards {
  "id" integer [primary key, ref: < point_ledgers.ledgertable_id]
  "program_id" integer [default: null, ref: > point_programs.id]
  "user_id" integer [ref: > users.id]
  "type" tinyInt [note: '1:買點附贈, 2:行銷']
  "amount" integer
  "expired_at" timestamp
}

Table point_ledgers {
  "id" integer [primary key]
  "ledgertable_id" integer 
  "ledgertable_type" string [note: "App\PointOrder or App\PointReward"]
  "user_id" integer [ref: > users.id]
  "v2025_order_id" integer [default:null, ref: > v2025_orders.id]
  "transaction_type" integer [note: '1:增加點數 2:減少點數 ]
  "point" integer
  "balance" integer
  "created_at" timestamp
  "updated_at" timestamp
  "deleted_at" timestamp
}
```
