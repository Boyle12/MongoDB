# 🍃 MongoDB Aggregation Framework Mastery

[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg?style=for-the-badge)](#)

A curated reference repository covering practical, real-world **MongoDB Aggregation Pipelines**. This repository serves as a hands-on cheat sheet for developers and database engineers looking to master multi-stage aggregation, filtering, group metrics, nested array queries, and regex patterns.

---

## 📌 Quick Links

- 📖 **Full Query Notes & Solutions**: [`notes.md`](./notes.md)
- 🗂️ **Sample Dataset Schema**: [View Below](#-sample-document-schema)
- ⚡ **Common Operators Covered**: [View Operators](#-key-aggregation-operators-covered)

---

## 📊 Summary of Queries

| # | Objective / Question | Primary Stages & Operators |
|---|----------------------|----------------------------|
| **1** | Count total active users | `$match`, `$count` |
| **2** | Calculate overall average age | `$group`, `$avg` |
| **3** | Top 5 common favorite fruits | `$group`, `$sort`, `$limit` |
| **4** | Gender distribution breakdown | `$group`, `$sum` |
| **5** | Top 3 countries with highest users | `$group`, `$sort`, `$limit` |
| **6** | Extract all unique eye colors | `$group` |
| **7** | Calculate average number of tags per user | `$addFields`, `$size`, `$ifNull`, `$group`, `$avg` |
| **8** | Count users having a specific tag (`"enum"`) | `$match`, `$count` |
| **9** | Find inactive users with specific tag (`"velit"`) | `$match`, `$project` |
| **10**| Filter users by phone area code prefix (`+1 (940)`) | `$match` (RegEx), `$count` |
| **11**| Find the most recently registered user | `$sort`, `$limit`, `$project` |
| **12**| Categorize/Group users by favorite fruit | `$group`, `$push` |
| **13**| Query by specific array index position (`tags.1`) | `$match`, `$count` |
| **14**| Aggregate users per company located in USA | `$match`, `$group` |

---

## 🧱 Sample Document Schema

The queries in [`notes.md`](./notes.md) are designed to run against a MongoDB collection with user documents structured like this:

```json
{
  "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
  "index": 0,
  "guid": "c4d5e6f7-a8b9-4c0d-1e2f-3a4b5c6d7e8f",
  "isActive": true,
  "age": 28,
  "eyeColor": "blue",
  "name": "Aurelia Gonzales",
  "gender": "female",
  "company": {
    "title": "YOGI",
    "email": "aureliagonzales@yogi.com",
    "phone": "+1 (940) 501-3965",
    "location": {
      "country": "USA",
      "address": "492 Linden Street, Southview"
    }
  },
  "tags": ["enim", "ad", "velit", "anim"],
  "favoriteFruit": "banana",
  "registered": "2023-01-15T08:32:19 -00:00"
}
```
🛠️ Key Aggregation Operators Covered
Filtering & Matching: $match, $count

Grouping & Accumulators: $group, $avg, $sum, $push

Transformation & Projection: $project, $addFields

Array Operators: $size, $ifNull, Array dot-notation (tags.1)

Ordering & Pagination: $sort, $limit

Pattern Matching: Regular Expressions (/^\+1 \(940\)/)

🚀 How to Use
Clone the repository:
```
git clone [https://github.com/Boyle12/MongoDB.git](https://github.com/Boyle12/MongoDB.git)
cd MongoDB
```
Open MongoDB Shell / Compass / Atlas:
Open the aggregation builder in MongoDB Compass or run the pipelines directly via mongosh:
```
db.users.aggregate([
  // Paste stages from notes.md here
]);
```
Read full detailed solutions in notes.md.

🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

📜 License
This project is licensed under the MIT License.
