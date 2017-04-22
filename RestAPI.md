# Get menu items of a domain

`http://172.16.118.27:8000/orderings/domains/<domain-id>/locations/<location-id>`

where `<domain-id> = 1, <location-id> = 1` for example.

# Add new menu items to a domain

`http://172.16.118.27:8000/orderings/domains/<domain-id>/items/add`

    {
        "items": [
            {
                "category": {
                    "pk": 1, 
                    "name": "Drinks"
                }, 
                "name": "Beer", 
                "tags": [
                    {
                        "pk": 3, 
                        "name": "Alc"
                    }
                ], 
                "price": "2.30", 
                "pk": 1, 
                "description": "Good stuff."
            }, 
            {
                "category": {
                    "pk": 2, 
                    "name": "Main dish"
                }, 
                "name": "Schnitzel", 
                "tags": [
                    {
                        "pk": 2, 
                        "name": "Meat stuff"
                    }
                ], 
                "price": "4.00", 
                "pk": 2, 
                "description": "Mega guad."
            }, 
            {
                "category": {
                    "pk": 2, 
                    "name": "Main dish"
                }, 
                "name": "Lasagne", 
                "tags": [
                    {
                        "pk": 2, 
                        "name": "Meat stuff"
                    }, 
                    {
                        "pk": 4, 
                        "name": "Tastyyyy"
                    }
                ], 
                "price": "0.00", 
                "pk": 3, 
                "description": "Best stuff @ #Hackaburg17."
            }
        ]
    }

# Place an order 

`http://172.16.118.27:8000/orderings/domains/<domain-id>/locations/<location-id>/place`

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