# Pricing Models

The pricing models are based on a by-hand translation of publicly available pricing files provided by major global cloud providers.
Initially, we only support Amazon AWS and Google GCP (As far as we can tell, Microsoft doesn't make it's price list easily available to the public).

Both Amazon and Google publish their price lists as JSON.
That is where the similarity ends.
Since their are no standards for cloud price lists, each company made it's own.

## AWS (Amazon) Pricing Model

https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json

The fully spayed model is rather large (>100,000 rows) and sparse (each row has a small set of non-null columns).
This seems to be OK for requests that involve a single query (sub 50 ms is common),
but anything involving aggregation is expensive.
For example:
* Which EC2 instance types are available in all regions?
* What is the minimum and maximum cost per hour for each instance type?
* How many entries for each 'offer_code', 'product_family' combination?

We'll probably want a look-aside table for these summaries. 
The look-aside table will be populated as part of the AWS ingest process.

## GPC (Google) Pricing Model

 https://cloudpricingcalculator.appspot.com/static/data/pricelist.json

# Performance Models

<<TBD>>