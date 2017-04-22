# Get menu items of a domain

`http://172.16.118.27:8000/orderings/domains/<domain-id>`

where `<domain-id> = 1` for example.

# Place an order 

`http://172.16.118.27:8000/orderings/domains/<domain-id>/place`

where `<domain-id> = 1` for example. Body must have the following format:

    {
        'location': <location-id> @integer,
        'items': [
            {
                'pk': <primary-key> @integer,
                'count': @integer,
            },
            ...
        ]
    }