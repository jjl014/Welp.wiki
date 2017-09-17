# Sample State
```
{
  entities: {
    users: {
      28: {
        id: 28,
        username: "speedy_speed_boy",
        img_url: "https://zenius-i-vanisher.com/simfiles/Z-I-v%20Summer%20Contest%202013/%5BMale%20Vocalists%5D%20-%20SPEEDY%20SPEED%20BOY/%5BMale%20Vocalists%5D%20-%20SPEEDY%20SPEED%20BOY-bg.png"
      },
      56: {
        id: 56,
        username: "bestfoodcritic2017",
        img_url: "http://www.foodcritic.io/images/foodcritic.png"
      },
      94: {
        id: 94,
        username: "aurelia",
        img_url: "http://pre12.deviantart.net/a367/th/pre/i/2016/275/3/4/_kg__rp_tracker_by_aurelia_rain-dajompl.png"
      },
      ...
    },
    reviews: {
      1: {
        id: 1,
        body: "This was the place I have ever eaten at!",
        author_id: 56,
        business_id: 104
      },
      2: {
        id: 2,
        body: "11/10, would come to eat here again.",
        author_id: 94,
        business_id: 104
      },
      3: {
        id: 3,
        body: "Definitely the best sushi in town by far.",
        author_id: 28,
        business_id: 104
      },
      ...
    },
    businesses: {
      104: {
        id: 104,
        name: "Izakaya Mai",
        address: "212 2nd Ave",
        city: "San Mateo",
        state: "CA",
        zipcode: 94401
      }
    }
  },
  session: {
    currentUser: {
      id: 77,
      username: "lucky_sevens",
      img_url: "http://tomconran.com/lucky7/wp-content/uploads/sites/3/2014/05/lucky7-logo.png"
    }
  },
  errors: {
    session: ["Invalid Username/Password"],
    businessForm: ["Business name cannot be blank', Business address cannot be blank"],
    reviewForm: ["Review body cannot be blank"]
  }
}
```