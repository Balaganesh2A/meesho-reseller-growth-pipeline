# Verified business findings

**Dataset scope:** seeded project data, April–June 2026; 900 orders and 24 resellers.
**Revenue definition:** quantity × unit_price across all statuses, matching the project's SQL.

## Findings
- Total order value: ₹1,262,066.92.
- April: ₹419,417.43.
- May: ₹444,594.25.
- June: ₹398,055.24.
- June vs May order-value change: -10.47%.
- Highest category: Ethnic Wear (₹365,999.91).
- Highest region: North (₹337,125.46).
- Highest reseller: RS019 (₹75,295.09).
- Zero-order reseller: RS024.
- Status counts: Cancelled: 91, Delivered: 638, Pending: 56, Returned: 115.

## Interpretation cautions
These are results from a synthetic/seeded portfolio project dataset, not actual Meesho operational data. "Revenue" here is order value and includes returned, cancelled, and pending orders because the core SQL aggregates all statuses without filtering.
