```js
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "The NoMad Restaurant",
        address: "1170 Broadway",
        city: "New York",
        state: "NY",
        zip: 10001,
        phone_number: 212-796-1500,
        open_time: 7:00 AM,
        close_time: 10:00 PM,
        cuisine: "New American"
        description: "Sophisticated, multi-room venue for refined, French-inspired modern cuisine, cocktails &                      wine.",
        star: 4.8,
        ownerId: 11,
        likerIds: [11, 25]
      }
    },
    users: {
      1: {
        id: 1,
        firstname: "Muhammed",
        lastname: "Imtiyaz",
        email: "mi@gmail.com",
        reservationIds: [3, 6],
        favoriteRestaurantIds: [3, 7, 1, 5],
        reviewIds:[1]
      },
    }
    reservations: {
        3: {
           id: 3,
           user_id: 1,
           restaurant_id: 1,
           seats: 2,
           start_time: 2019-01-30 20:00:00
           end_time: 2019-01-30 21:00:00
        }
    },
    reviews: {
        1: {
          id: 1,
          user_id: 1,
          restaurant_id: 1,
          overall_rating: 5,
          food_rating: 5,
          service_rating: 5,
          ambience_rating: 5,
          comment: "fantastic experience"
        }
    },
    favorites: {
        1: {
          id: 1,
          user_id: 1,
          restaurant_id: 1,
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    restaurantSearch: ["Search field cannot be blank"],
    reservation: ["Reservation could not be made. Please try again"]
  },
  session: {
    currentUserId: 48
  }
}
```