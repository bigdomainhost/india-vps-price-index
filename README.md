# India VPS & dedicated server price index

Monthly snapshot of public VPS, VDS and dedicated server prices from hosting providers that sell servers with an **Indian data centre location**, recorded from each provider's own pricing page.

- **Latest:** [`data/india-vps-price-index-2026-11.csv`](data/india-vps-price-index-2026-11.csv), prices read on **25 November 2026** (32 plans).
- **Page with tables, charts and notes:** https://bigdomainhost.in/india-vps-server-price-index.html
- **Licence:** [CC BY 4.0](LICENSE). Please cite as: *India VPS & Dedicated Server Price Index, Bigdomainhost, November 2026, https://bigdomainhost.in/india-vps-server-price-index.html*

## Key numbers (25 Nov 2026)

- 4 GB RAM VPS: median **₹636.50 a month** across the 12 plans checked (₹429 to ₹2,112).
- Dedicated servers with an Indian location: median **₹7,999 a month**.
- Several Indian hosts advertise a long-term first price that renews higher; the CSV records the renewal price where the page states one.

## Columns

| Column | Meaning |
|---|---|
| segment | vps-entry, vps-4gb, vds or dedicated |
| provider, plan | As named on the provider's page |
| cpu, ram_gb, storage, transfer | As stated by the provider |
| india_location | City/region as stated; "India (city not stated)" if no city |
| listed_price, listed_currency | Price exactly as listed |
| price_inr_per_month | Monthly price in rupees (USD at ₹88 = US$1; EUR via the ECB rate of the day, then ₹88) |
| price_inr_incl_gst_18, incl_gst_basis | Price with 18% GST where the page shows or implies it; basis of that figure |
| term_for_listed_price | Billing term needed for the listed price |
| month_to_month_inr | Price on monthly billing, where listed |
| renewal_inr, renewal_note | Renewal price and wording, where stated |
| tax_basis | Whether the page says prices include or exclude tax |
| notes, source_url, checked_date | Notes, the exact page read, and the date |
| is_publisher | `yes` for Bigdomainhost's own rows |

## Method

- From each provider's public pricing page (or public pricing API for Vultr and Akamai), without logging in and without coupon codes.
- The lowest monthly price the page shows for each plan, with the term it needs. Hourly-billed clouds are recorded at their monthly price.
- Providers whose page could not be read are left out rather than guessed (see the page's Methodology section).
- **Bias:** Bigdomainhost publishes this index and is one of the providers. Our rows follow the same rules, the data is sorted by price rather than ranked, and our rows are marked `is_publisher = yes`.

Prices change often; always check the provider's page before buying. Corrections: support@bigdomainhost.com or open an issue.

A new CSV is added each month; older months stay in `data/`.
