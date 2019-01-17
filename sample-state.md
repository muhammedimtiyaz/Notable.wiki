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
        star: {
               overall: 5,
               food: 4,
               service: 5,
               ambience: 5
              },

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
        favoriteRestaurantIds: [3, 7, 1, 5]
      },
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