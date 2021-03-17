``` js
{  
    entities: {  
        users: {  
           7: {  
               id: 7,  
               email: "redvelvetirene@gmail.com"        
           },  
           23: {  
               id: 23,  
               email: "mamamoosolar@gmail.com"  
           }  
        },  
        movies: {  
           1: {  
           id: 1,  
           title: "Parasite",  
           year: 2019,   
           description: "Greed and class discrimination threaten the newly formed symbiotic relationship between the wealthy Park family and the destitute Kim clan.",
           image_url: "",
           video_url: ""
           },  
           2: {  
           id: 2,  
           title: "The Lords of Dogtown",  
           year: 2005,  
           description: "The film follows the surf and skateboarding trends that originated in Venice, California during the 1970's.",
           image_url: "",
           video_url: ""  
           },  
       },  
       my_lists: {  
           1: {  
               id: 1,
               user_id: 1,  
               movie_id: 1        
           },   
       },  
       genres: {  
           1: {  
              id: 1,  
              genre: "comedy",  
              movie_id: 3   
           },
           2: {  
              id: 2,  
              genre: "drama",  
              movie_id: 2   
           },  
           3: {  
              id: 3,  
              genre: "thriller",  
              movie_id: 1 
           },  
           4: {  
              id: 4,  
              genre: "romance",  
              movie_id: 4   
           },  
           5: {  
              id: 5,  
              genre: "action",  
              movie_id: 5   
           }
        },
        movie_genres: {  
           1: {  
               id: 1,
               movie_id: 1,  
               genre_id: [1, 3]        
           },   
        },      
    },  
    errors: {  
        login: ["Incorrect username or password"],  
    },  
    session: { currentUserId: 7 }  
}  
```