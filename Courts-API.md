# 0. Endpoints
  - [/api/court (GET)](#11-court-list)

# 1. Court Information
## 1.1 Court List
To get a list of all the courts, contact `GET /api/court`. This will respond with information about the courts in the following format:

```json
[
  {
    "id": 1,
    "name": "Kanzlei Schlichtungsbehörde",
    "street": "Bäumleingasse",
    "number": "5",
    "city": "Basel",
    "zipCode": "4051",
    "telNumber": "+41 61 267 64 39",
    "email": null
  },
  ...
]
```