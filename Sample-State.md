```
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "Hari",
        last_name: "S",
        zip_code: 94143
      },
      2: {
        id: 2,
        first_name: "Gordon",
        last_name: "Ramsey",
        zip_code: 10023
      }
    },
    businesses: {
      1: {
        id: 1,
        name: "Cotogna",
        address: "490 Pacific Ave",
        state: "CA",
        city: "San Francisco:,
        zip: 94133,
        phone_number: 4157758508,
        price_range: "$$$",
        review_ids: [2]
      },
      2: {
        id: 2,
        name: "App Academy",
        address: "825 Battery St",
        state: "CA",
        city: "San Francisco:,
        zip: 94111
        review_ids: [1]
      }
    },
    categories: {
      1: {
        id: 1,
        category_name: "Restaurant"
      },
      2: {
        id: 2,
        category_name: "Technical School"
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Intense, but SO worth it",
        rating: 5,
        user_id: 1,
        business_id: 2
      },
      2: {
        id: 1,
        body: "Best Italian restaurant in SF",
        rating: 4,
        user_id: 2,
        business_id: 1
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      reviewForm: ["Review cannot be blank"]
    },
    session: { currentUserId: 1 }
  }

}
```