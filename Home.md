# Welcome to the comicagg wiki

Some information about the inner workings of the site.

## How the aggregator works

This is how the site works:

- A `Comic` can be:

  - `Active`: a comic that gets updated regularly.
  - `Ended`: a comic that has ended. It does not get updates.
  - `Inactive`: a comic that is being added to the site.
  - `Broken`: does not work. Must be reconfigured by an admin.

- When a `Comic` is updated, one or more `Strips` will be added with information of the image.
- When a user subscribes to a comic, a new `Subscription` is created.
- Subscriptions can be ordered by the user so that the list of unread strips will be shown in the order chosen by the user.
- When a user is subscribed to a comic and that comic receives an update, for each new `Strip` there will be a new `UnreadStrip`.
- When a new comic is added to the site, an admin will trigger a notification to the users and a new `NewComic` will be created for each user.
- Users can request new comics to be added to the site. A new `Request` will be created and will be visible by all admins.
- Users can add tags to a comic. A comic can have many tags and will be represented in a `Tag` object.
- A blog/news page exists so that admins can create news posts to users. Each time a new article is created a new `Post` is created. `NewBlog` objects will be created for all users.

Regarding users:

- We store the last time the user used the site. If the last time the user used the site goes beyond a configured threshold, the user will be marked as inactive.
- An inactive user will stop receiving updates for subscribed comics.
- An inactive user will still recive news and new comic notifications.

## Pages

### Comics

- Read:
  - Comics that should be shown: active, ended, broken if they have unread strips.
  - Read the unread strips of their subscribed comics in the proper order.
  - If there are no unread strips, a random comic should be shown.
- Subscribe: add or remove subscriptions to comics.
  - Show the list of comics to the users so that they can add or remove subscriptions.
  - Comics that should be shown: active, ended, broken.
- Organize: order how the unread strips are shown in the read page. Maybe also remove comics from their subscriptions.
  - Comics that should be shown: active, ended, broken.
  - Allow the users to reorder or remove their subscriptions.

Active, ended or inactive comics should be shown in all these cases.

News:

- Read new news posts.
