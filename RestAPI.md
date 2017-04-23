# Request API token

**Permissions:** isAuthenticated,  
**GET:** `http://172.16.118.27:8000/orderings/domains/<domain-id>/locations/<location-id>/token`

Response is

    {'token': @integer}

# Validate an API token

**POST:** `http://172.16.118.27:8000/orderings/domains/<domain-id>/locations/<location-id>/token/validate`

Data is

    {'token': @integer}

# Get menu items of a domain

**GET**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/locations/<location-id>`

where `<domain-id> = 1, <location-id> = 1` for example.

# Add new menu items to a domain

**NOT IMPLEMENTED YET.**

**POST**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/items/add`

    {
        "items": [
            {
                "category": {
                    "name": "Drinks"
                }, 
                "name": "Beer", 
                "tags": [
                    {
                        "name": "Alc"
                    }
                ], 
                "price": "2.30", 
                "description": "Good stuff."
            }, 
            {
                "category": {
                    "name": "Main dish"
                }, 
                "name": "Schnitzel", 
                "tags": [
                    {
                        "name": "Meat stuff"
                    }
                ], 
                "price": "4.00", 
                "description": "Mega guad."
            }, 
            {
                "category": {
                    "name": "Main dish"
                }, 
                "name": "Lasagne", 
                "tags": [
                    {
                        "name": "Meat stuff"
                    }, 
                    {
                        "name": "Tastyyyy"
                    }
                ], 
                "price": "0.00", 
                "description": "Best stuff @ #Hackaburg17."
            }
        ]
    }

# Place an order 

**POST**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/locations/<location-id>/place`

where `<domain-id> = 1, <location-id> = 1` for example. Body must have the following format:

    {
        'items': [
            {
                'pk': <primary-key> @integer,
                'count': @integer,
            },
            ...
        ]
    }

# Update an order

**PUT**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/orders/<order-id>/update`

Body must have format:

    {'status': <status-id>}

where `<status-id>` is one of `{'Todo', 'Doing', 'Done'}`.

# Delete an order

**DELETE**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/orders/<order-id>/delete`

# Poll orders

**GET**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/orders/poll`


# Poll orders grouped in categories

**GET**: `http://172.16.118.27:8000/orderings/domains/<domain-id>/orders/pollcat`

Result is:

    {
        "Todo": {
            <location-id>: [
                {
                    "pk": <item-order-id>,
                    "item": <serialized-item>,
                    "order": <serialized-order>,
                },
                ...
            ],
            ...
        "Doing": ...,
        ...
    }