{
  entities: {
    sites: {
      1: {
        id: 1,
        title: "My Backyard",
        location: "19.422246, -99.179423",
        type: "camping",
        cost: 20,
        max_guests: 25,
      },
      2: {
        id: 2,
        title: "Yosemite",
        location: "Yosemite National Park",
        type: "camping",
        cost: 75,
        max_guests: 2,
      },
      3: {
        id: 3,
        title: "Mojave Desert",
        location: "Mojave National Preserve",
        type: "camping",
        cost: 35,
        max_guests: 4,
      }
    },
    bookings: {
      11: {
        id: 11,
        site_id: 1,
        user_id: 1,      
        check_in: '2019/10/28',
        check_out: '2019/11/01',
        num_guests: 1
      },
      25: {
        id: 25,
        site_id: 2,
        user_id: 7,      
        check_in: '1868/6/03',
        check_out: '1914/12/24',
        num_guests: 1
      }
    },
    reviews: {
      10: {
        site_id: 1,
        user_id: 1,
        rating: 5,
        body: "Wow, magnificent backyard!"
      },
      11: {
        site_id: 2,
        user_id: 7,
        rating: 5,
        body: "Can't believe I'm the first person to find this!"
      }
    },
    users: {
      1: {
        id: 1,
        first_name: Adrian,
        last_name: Rampy,
        email: jk@mail.com
      }
      2: {
        id: 2,
        first_name: John,
        last_name: Muir,
        email: hmb@hikers.hike
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    siteForm: ["Please fill out all fields"],
  },
  session: { currentUserId: 25 }
}