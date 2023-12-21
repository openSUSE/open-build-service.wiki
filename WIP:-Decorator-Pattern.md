## Reality?

We have several hidden objects in OBS code base that are spread around several classes. Let me explain:

Open [NotificationNotifiableLinkComponent](https://github.com/openSUSE/open-build-service/blob/354fef0811c556f7bfd63a79cb6c43569895fb5d/src/api/app/components/notification_notifiable_link_component.rb#L19) class. Do you see the that big case? We're doing different things depending of the `event_type` of the notification, that means we have several _subtypes_ of notifications.

We do the same again [some lines below](https://github.com/openSUSE/open-build-service/blob/354fef0811c556f7bfd63a79cb6c43569895fb5d/src/api/app/components/notification_notifiable_link_component.rb#L83). For this type we do this, for that type we do that.

And we do [the same](https://github.com/openSUSE/open-build-service/blob/354fef0811c556f7bfd63a79cb6c43569895fb5d/src/api/app/components/notification_action_description_component.rb#L32) again.

Ok. Those code pieces are part of the implementation of a notification for an event. 

## Consequences?

Every time we need to implement a new notification, we need to change several files. We need to add a description in one file, add the link to the notified thing in another, then the avatar in another one, then the excerpt in yet another one, etc.

You need to remember how many files do you have to change to implement one thing. 

## Future?

Wouldn't be easier to just open a _new_ file to implement a _new_ feature? Just one file. 

And more important, you don't need to change existing code (remember the [Open-Closed principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)).

Alright, then we move all the logic for one event type into one class. What about moving it into the event itself? Okay, that could work, each one of the events would know how to create a notification. But we have a problem: the event is now tied to the notification.

So, how can we do that?

1. Move the branches of the several cases into a class, every single piece of code dealing with `Event::BuildFailed` into just one place/
Proposal!

