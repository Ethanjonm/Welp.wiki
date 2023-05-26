```js

{
  entities: {
    users: {
      1: {
        id: 1,
        username:"Billy Bat",
        email:"BBat@gmail.com",
        reviews:["29","12"],
        reviewsBusinesses:["11","25"],
        registeredBusinesses:[11]
      },
      2: {
        id: 2,
        username:"Joe Joe",
        email:"JoeManager@netscape.com",
        reviews:["21","22"],
        reviewsBusinesses:["11","25"],
       


      },
    business: {
      11: {
        id: 11,
        name: "Luke's Kitchen",
        city:"New York City",
        state:"New York",
        phone_number:"123-456-7890",
        price_range:"$$",
        latitude:"40.730610",
        longitude:"-73.935242",
        category:"pizza",
        reviews:["21","29"],
        reviewers:["1","2"],
        review_rating:5,
        owner_id:1

      },
      25: {
        id:25,
        name: "Nacho place",
        city:"Queens",
        state:"New York",
        phone_number:"917-456-7890",
        price_range:"$",
        latitude:"40.730610",
        longitude:"-73.935242",
        category:"Mexican",
        reviews:["12","22"],
        reviewers:["1","2"],
        review_rating:4.5
 
      },
    session: {
        currentUser: user_id
    }, 
    ui: {
        modalOpen: false,
        loading: false 
    },
    errors: {
        userErrors: ["Must be signed in."],
        sessionErrors: ["Invalid email or password"], 
        reviewErrors: ["Review must be longer than 50 characters."],
        businessErrors: ["You can not remove review"]
    }


}

```