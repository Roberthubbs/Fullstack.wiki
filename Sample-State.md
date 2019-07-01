```javascript 

{
 entities: {
    users: {
        1: {
            id: 1,
            username: "craftsman47"
        },
        2: {
            id: 2,
            username: "working_from_home22",
        }
    }, 
    projects: {
        2: {
            title: "how to build a custom bird house",
            description: "Today we will work together and in three short hours have a bird house built",
            uploader_id: 43,
            downloader_ids: [2,9,33]
        },
        9: {
            title: "Make your own lamps",
            description: "These custom lamps are as cheap as they are cute",
            uploader_id: 12,
            downloader_ids: [3, 93, 10]
        }
    },
    classes:{
        4: {
            title: "Math & You",
            description: "simple arithmetic to aid your everyday life",
            instructor_id: "73",
            student_ids: [14,8,24]
        }
    }
    categories: {
        1: {
            title: "Home Goods",
            description: "Classes and projects to improve your home, from home",
            classes: "",
            projects: "[Make your own lamps, How to build a custom Birdhouse]",
        },
        2: {
            title: "Math and Science",
                description: "Learn interesting topics from experts",
                classes: "Math & You",
                projects: "Create a Simple Robot at Home",
        }
    }
  ui: { loading: false }
}
}