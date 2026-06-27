ques. > Find from the database, How many users are active and also count activeUser ?

Ans. [

  {

    $match: {

      isActive: true

    }

  },

  {

    $count: "activeUsers"

  }

]

Ques> What is the average age of all user ?

Ans.  [

  {

    $group: {

      _id: "$gender",

      averageAge: {

        $avg: "$age"

      }

    }

  }

]

ques.> List the 5 common fruits among the users

Ans.  [

  {

    $group: {

      _id: "$favoriteFruit",

      count: {

      $sum: 1

      }

     }

    },

    {

      $sort: {

        count: -1

        }

    },

  {

    $limit: 5

  }

]

ques.> Find the total number of males and females

Ans. [

  {

    $group: {

      _id: "$gender",

      genderCount: {

        $sum: 1

      }

    }

  }

]

Ques.> Which country has highest no. of register user, show only 3 user.

Ans. [

  {

    $group: {

      _id: "$company.location.country",

      userNumber: {

        $sum: 1

      }

    }

  },

  {

    $sort: {

      userNumber: -1

    }

  },

  {

    $limit: 3

  }

]

Ques.> List all unique eye colors present in the collection

Ans. [

  {

    $group: {

      _id: "$eyeColor",   

    }

  }

]

Ques. what is the average no. of tags per user ?

Ans.

[

  {

    $addFields: {

      noofTags: {

        $size: {

          $ifNull: ["$tags",[]]

        }

      }

    }

  },

  {

    $group: {

      _id: null,

      averageNoOfTags: {

        $avg: "noofTags"

      }

    }

  }

]

Ques. How many user have "enum" of their tags?

Ans.

[

  {

    $match: {

      tags: "enum",

    }

  },

  {

    $count: 'userWithenumtags'

  }

]

Ques. What are the names and age of users who are inactive and 'velit' as a tag?

Ans.

[

  {

    $match: {

      isActive: true,

      tags: "docker",

    },

  },

  {

    $project: {

      name: 1,

      age: 1,

    },

  },

]

Ques. How many users have a phone number starting with '+1 (940)' ?

Ans.

[

  {

    $match: {

      "company.phone": /^\+1  \(940\)/

    }

  },

  {

    $count: "userswitchspecialPhoneNumber"

  }

]

Ques. Who has registered most recently

Ans.

[

  {

    $sort: {

      registered: -1

    }

  },

  {

    $project: {

      name: 1,

      registered: 1,

      favoriteFruit: 1

    }

  }

]

Ques. categorize users by their favorite fruits

Ans.

[

  {

    $group: {

      _id: "$favoriteFruit",

      user: { $push: "$name"}

      }

    }

]

Ques. How many user have 'ad' as the second tag in their list of tags?

Ans.

[

  {

    $match: {

      "tags.1": "ad",

    },

  },

  {

    $count: 'secondTagAd'

  }

]

Ques. List all the companies located in USA with their correspinding user count.

Ans.

[

  {

    $match: {

      "company.location.country": "USA"

    }

  },

  {

    $group: {

    _id: null,

      userCount: {$sum: 1}

  }

}

]