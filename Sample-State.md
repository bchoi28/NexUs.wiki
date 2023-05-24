```js
{
 entities: { 
   users: {
     2: {
      id: 2,
      fname: "Brandon"
      lname: "Choi"
      email: "bchoi28@gmail.com"
     }
   }
   posts: {
     1: {
      id: 1,
      author_id: 2
      body: "Hire me"
      created_at: "04/10/2023 10:07 PM",
     }
   }
   comments: {
            2: {
                id: 2, 
                author_id: 9, 
                parent_id: 8, //this is the parent comment's id
                body: "I am hiring"
   experience: {
     1: {
      user_id: 1,
      title: "Physical Therapist", 
      company: "PT Company", 
      location: "Brooklyn, NY",
      start: "August 2019", 
      end: "June 2021"
     }
   }
 }
 ui: {
   loading: true/false,
   modal: true/false
  },
 errors: {
   login: ["Could not find a NexUs account associated with this email."],
   posts: ["Please enter some content."]
}



```