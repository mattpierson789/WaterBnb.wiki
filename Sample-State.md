```js

{
  entities: {
    users: {
      1: {
        id: 1,
        name: 'Alice',
        email: 'alice@example.com',
      },
      2: {
        id: 2,
        name: 'Bob',
        email: 'bob@example.com',
      },
    },
    listings: {
      1: {
        id: 1,
        listerId: 1,
        pictures: 'url.com/1234',
        description: 'A cozy cabin in the woods',
        latitude: 45.6789,
        longitude: -89.1234,
        price: 75,
        city: 'Aspen',
        country: 'Colorado',
      },
      2: {
        id: 2,
        listerId: 2,
        pictures: 'url.com/5678',
        description: 'Modern apartment in the heart of the city',
        latitude: 37.7749,
        longitude: -122.4194,
        price: 120,
        city: 'San Francisco',
        country: 'California',
      },
    },
    reservations: {
      1: {
        id: 1,
        reserverId: 2,
        listingId: 1,
        startDate: '2023-08-01',
        endDate: '2023-08-07',
      },
    },
    reviews: {
      1: {
        id: 1,
        reviewerId: 1,
        listingId: 2,
        body: 'The apartment was amazing! Highly recommended!',
        rating: 4.76
        communication: 5,
        check-in: 4.5,
        accuracy: 5,
        location: 4.3,
        value: 5



      },
    },
  },
  ui: {
    loading: true,
    modal: true,
  },
  errors: {
    login: ['Invalid credentials provided'],
    network: ['Connection timed out'],
  },
  session: { currentUserId: 2 },
}
```