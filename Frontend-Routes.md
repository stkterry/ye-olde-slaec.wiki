## Frontend Routes

+ `Root`
  + `App`
    * `Nav`
    * Main

Main will be defined by routes in `App`, and will be rendered next to the `Nav`
+ `/`
  + `intro`
+ `/signup`
  + `/SessionForm`
+ `/login`
  + `/SessionForm`
+ `/messages/:channelId`
  + `ChannelMessagesIndex`
    + `ChannelMessagesIndexItem`
  + `Message Form`
  + `/thread/:messageId` (upon clicking view thread)
    + `ThreadMessagesIndex`
      + `ThreadMessagesIndexItem`
  + `/member/:memberId` (upon clicking view profile)
