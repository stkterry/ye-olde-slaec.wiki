## Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "imfirst",
        email: "imfirst@aa.io",
        icon_url: "http://wutwut1.png",
        
        createdChannelIds: [2, 3],
        subscribedChannelIds: [1, 2, 4, 5],
        messageIds: [2, 6]
      },
      2: {
        id: 2,
        username: "imsecond",
        email: "imsecond@aa.io",
        icon_url: "http://wutwut2.png",
  
        createdChannelIds: [4],
        subscribedChannelIds: [1, 2],
        messageIds: [4]
      },
      3: {
        id: 3,
        username: "imthird",
        email: "imthird@aa.io",
        icon_url: "http://wutwut3.png",

        createdChannelIds: [1, 5],
        subscribedChannelIds: [1],
        messageIds: [1, 3, 5, 7]
      }
    },

    messages: {
      1: {
        id: 1,
        body: "Edison was a fraud!",
        reactions: [1, 2],
        author_id: 3,
        channel_id: 1,
        thread_id: null
      },
      2: {
        id: 2,
        body: "Tesla was the bomb tho.",
        reactions: [],
        author_id: 1,
        channel_id: 1,
        thread_id: null
      },
      3: {
        id: 3,
        body: "Agreed.",
        reactions: [],
        author_id: 3,
        channel_id: 1,
        thread_id: null
      },
      4: {
        id: 4,
        body: "Yeah but lightbulbs.",
        reactions: [],
        author_id: 2,
        channel_id: 1,
        thread_id: 1
      },
      5: {
        id: 5,
        body: "Edison was a theif and a thug. He's not the first to come up with the lightbulb, just the first to make a buck on it.",
        reactions: [],
        author_id: 3,
        channel_id: 1,
        thread_id: 1
      },
      6: {
        id: 6,
        body: "What's with the Edison fanboy?",
        reactions: [],
        author_id: 1,
        channel_id: 2,
        thread_id: null
      },
      7: {
        id: 7,
        body: "Lol right? No idea.",
        reactions: [],
        author_id: 3,
        channel_id: 2,
        thread_id: null
      }
    }, 

    reactions: {
      1: {
        id: 1,
        body: "&#x2764",
        author_id: 1,
        message_id: 1
      },
      2: {
        id: 2,
        body: "&#x1f44d",
        author_id: 1,
        message_id: 1
      }
    },

    channels: {
      1: {
        id: 1,
        name: "Tesla Fanboys",
        created_by: 3,
        purpose: "Luv4Tesla",
        topic: "",
        is_dm: false,
        is_private: false
      },
      2: {
        id: 2,
        name: "imfirst imsecond",
        created_by: 1,
        purpose: "",
        topic: "",
        is_dm: true,
        is_private: true
      }
    }
  }
}
```

## Associations

```ruby
class User < ApplicationRecord
  has_many :created_channels
  has_many :subscribed_channels
  has_many :messages
  has_many :reactions
end

class Message < ApplicationRecord

  belongs_to :user
  belongs_to :channel

  belongs_to :thread,
    primary_key: :id,
    foreign_key: :thread_id,
    class_name: :Message

  has_many :comments,
    primary_key: :id,
    foreign_key: :thread_id,
    class_name: :Message

  has_many :reactions,
    primary_key: :id,
    foreign_key: :message_id,
    class_name: :Reaction

end

class Reaction < ApplicationRecord
  belongs_to :message
  belongs_to :user
end

class Channel < ApplicationRecord
  belongs_to :creator
  has_many :subscribers
  has_many :messages

  has_many :users,
    through: :subscribers,
    source: :user

  has_many :threads,
    through: :messages,
    source: :message
end
```