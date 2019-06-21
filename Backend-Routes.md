## Backend Routes

### HTML
+ `GET / ` `StaticPagesController#root`

### API Endpoints

## `users`
| Method       | URI          | Detail                    |
|:-------------|:------------:|:--------------------------|
| GET          | /api/users   | show all users            |
| POST         | /api/users   | sign up                   |
| PATCH        | /api/users   | edit user                 |
| DELETE       | /api/users   | delete user               |

## `session`
| Method       | URI            | Detail                    |
|:-------------|:--------------:|:--------------------------|
| POST         | /api/session   | log in (post session)     |
| DELETE       | /api/session   | log in (delete session)   |

## `channels`
| Method       | URI                 | Detail                    |
|:-------------|:-------------------:|:--------------------------|
| GET          | /api/channels       | list channels             |
| GET          | /api/channels/:id   | show page for channel     |
| POST         | /api/channels       | create channel            |
| PATCH        | /api/channels/:id   | edit channel              |
| DELETE       | /api/channels/:id   | delete channel            |

## `messages`
| Method       | URI                              | Detail                    |
|:-------------|:--------------------------------:|:--------------------------|
| GET          |  /api/:channel_id/messages/:id   | show message              |
| POST         |  /api/:channel_id/messages       | create message            |
| PATCH        |  /api/:channel_id/messages/:id   | edit message              |
| DELETE       |  /api/:channel_id/messages/:id   | delete message            |
