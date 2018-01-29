> {
>   ui: {
>     search_clicked: false
>   },
>   errors: {
>     login: ["Invalid username\password"],
>     signupForm: ["Invalid username\password"],
>     projectForm: ["Incomplete project details"],
>     rewardForm: ["Incomplete reward information"]
>   },
>   session: {
>     currentUserId: 3
>   },
>   entities: {
>     backings: {
>       1: {
>         project_id: 1,
>         user_id: 1,
>         amount: 20
>       }
>     }
>     rewards: {
>       1: {
>         amount: 20,
>         description: "We can do so and so with this much...",
>         reward: ["A widget from our first production run!", "A visit to the factory!"],
>         project_id: 1
>       }
>     }
>     projects: {
>       1: {
>         id: 1,
>         project_image_url: "./home",
>         project_title: "Solar Dryer",
>         description: "A new way to dry clothes!",
>         category: "Technology",
>         funding_end_date: "1/1/2019",
>         funding_goal: "000",
>         user_id: 1
>       }
>       2: {...
>     }
>     users: {
>       1: {
>         id: 1,
>         name: "Joe"
>       }
>     }
> }