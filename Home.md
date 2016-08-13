Welcome to the cloud-compare wiki!

cloud-compare is a tool that compares product pricing across the public cloud providers.
We only use publicly available pricing data that can be retrieved without having an account on the service.

Currently we support:

* Amazon AWS (https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json)
* Google GCP (https://cloudpricingcalculator.appspot.com/static/data/pricelist.json)

We'd like to include Microsoft Azure, but we can't find a publicly available, machine-readable price list from them.

The system is written in Python (2.7) and Django (1.9).

Why Python and Django?

Why not?

Seriously though, I've been doing most of my work in C++ and Python for the last few years, so Python was a no-brainer (It's not like I'm going to write this stuff in C++ after all).

As for Django, it (like Rails) makes the DB really easy (as long as you use a SQL database).

Since none of this is really big, SQL seems like a good answer. 
(In general I believe one should use SQL until the DB sizes get big enough that SQL can't handle it).

# Coding Style

I have the typical love/hate relationship with coding style standards, but that's because I hate arguing about them.
One of the benefits to starting your own open-source project is you don't have to argue with anyone. You just have to enforce them from day one and "that's just the way it is".

Since enforcement tools already exist for these, we'll be adhering to these Python coding standards:

* [PEP8](https://www.python.org/dev/peps/pep-0008/)- Coding Standard
* [PEP257](https://www.python.org/dev/peps/pep-0257/) - Docstring Standard

# Design Notes

* [[UI Design | ui-design ]]
* [[Data Model Design | data-model-design]]
* [[Scrape and Ingest Design | ingest-design]]
* [[Testing | testing-design ]]

