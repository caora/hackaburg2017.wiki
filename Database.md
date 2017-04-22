http://www.plantuml.com/plantuml/uml/

```
var foodItems = [
    {
        name: "Hauptspeisen",
        items: [
            {
                id: 1,
                name: "Schnitzel mit Pommes",
                description: "Mega guad",
                tags: [
                    "deftig",
                    "lecker"
                    ],
                img: "/images/schnitzel.img",
                restricted: 0,
                sizes: [
                    "klein",
                    "normal"
                ],
                prices: [
                    4.00,
                    6.50
                ]
            },
            {
                id: 2,
                name: "Lasagne",
                description: "Mega kacke",
                tags: [
                    "deftig",
                    "lecker"
                ],
                img: "/images/lasagne.img",
                restricted: 0,
                prices: [
                    6.50
                ]
            }
        ]
    },
    {
        name: "Nachtische",
        items: [
            {
                id: 3,
                name: "Eisbecher",
                description: "eiskoid",
                tags: [
                    "süß",
                    "kalt"
                ],
                img: "/images/eis.img",
                restricted: 0,
                prices: [
                    3.50
                ]
            },
            {
                id: 4,
                name: "Kuchen",
                description: "naja",
                tags: [
                    "süß",
                    "lecker"
                ],
                img: "/images/kuchen.img",
                restricted: 0,
                prices: [
                    2.50
                ]
            },
            {
                name: "Softdrinks",
                items: [
                    {
                        id: 5,
                        name: "Cola",
                        description: "eiskoid",
                        tags: [
                            "erfrischend",
                            "kalt"
                        ],
                        img: "/images/cola.img",
                        restricted: 0,
                        sizes: [
                            "0.3l",
                            "0.5l"
                        ],
                        prices: [
                            2.00,
                            2.80
                        ]
                    },
                    {
                        id: 6,
                        name: "Wasser",
                        description: "sauber, spritzig",
                        tags: [
                            "erfrischend",
                            "kalt"
                        ],
                        img: "/images/wasser.img",
                        restricted: 0,
                        sizes: [
                            "0.3l",
                            "0.5l"
                        ],
                        prices: [
                            1.80,
                            2.20
                        ]
                    }
                ]
            },
            {
                name: "Alkoholische Getränke",
                items: [
                    {
                        id: 7,
                        name: "Bier",
                        description: "eiskoid",
                        tags: [
                            "erfrischend",
                            "alkoholisch"
                        ],
                        img: "/images/bier.img",
                        restricted: 16,
                        prices: [
                            2.80
                        ]
                    },
                    {
                        id: 8,
                        name: "Vodka-Lemon",
                        description: "naja",
                        tags: [
                            "longdrink",
                            "alkoholisch"
                        ],
                        img: "/images/vodka-lemon.img",
                        restricted: 18,
                        prices: [
                            6.50
                        ]
                    }
                ]
            }
        ]
    }
];
```