# Vehicle Data Model

Example structure used to think through inventory and filtering behavior.

```json
{
  "id": "veh_001",
  "make": "Jeep",
  "model": "Compass",
  "trim": "2.0 Limited 4x4",
  "year": 2022,
  "mileage_km": 32000,
  "price_brl": 129900,
  "transmission": "Automatic",
  "fuel": "Flex",
  "body_type": "SUV",
  "color": "Black",
  "status": "available",
  "featured": true,
  "images": [],
  "highlights": [
    "Inspected",
    "Warranty",
    "Trade-in accepted"
  ]
}
```

## Filterable fields

- make
- model
- year
- price
- mileage
- transmission
- fuel
- body type
- status

## Listing states

`draft → available → reserved → sold → archived`

This structure is illustrative and can be adapted to a CMS, database, spreadsheet, or dealership inventory API.
