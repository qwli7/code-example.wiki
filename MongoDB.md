### 只查询指定字段
```mongodb
db.getCollection('VideoInfo').find({}, {"_id": 0, "data": 1}).skip(2000).limit(500)
```
第一个 {} 是查询条件，第二个 {} 中是指定查询哪些字段。在上例中，只查询了 `data` 这个字段的值。