Details about our notification sub-system.

## Workflow
- An `Event` gets stored in the database
- `clockwork` periodically schedules a [`SendEventEmailsJob`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/jobs/send_event_emails_job.rb) every 30 seconds.
- `SendEventEmailsJob` goes over the `Event` table and
  - [`EventMailer`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/mailers/event_mailer.rb) sends email about `Event` that have a email `EventSubscription`
  - [`NotificationService::Notifier`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/services/notification_service/notifier.rb) creates `Notification` for all `Event` that have web/rss `EventSubscription`
  - Once done `Event.mails_sent` is set to `true` so the event subsystem knows we are done and can clean up after itself.

## Event
An [`Event`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/event/base.rb) describes things that happen throughout the whole OBS. See the [[Events]] docu for details.

## EventSubscription

People subscribe to an event by creating an instance of [`EventSubscription`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/event_subscription.rb) in the database.

A subscription is specific for a `User`, a `Group`, a type of `Event` (`eventtype=Event::CommentForPackage`), a `Role` the `User` might have (`receiver_role="maintainer"`) and the place where it should be displayed (`channel=web`, `channel=instant_email`)

The code below will, for instance, create an email subscription for the user henne for all `Event::BuildFail` events, concerning packages henne is maintainer of.

```ruby
EventSubscription.create(eventtype: "Event::BuildFail",
                         receiver_role: "maintainer",
                         user: User.find_by(login: 'henne'),
                         channel: "instant_email",
                         enabled: true)
```
### Finding A Subscription For An Event
`EventSubscription` does not have a direct association with events. OBS uses [EventSubscription::FindForEvent](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/event_subscription/find_for_event.rb) to find subscriptions for an event.

### App Wide Default Subscriptions

All `EventSubscription` instances that have neither the `user` nor the `group` attribute set are considered for all users and groups.
Those defaults can only be created by OBS admins via the UI. In a fresh OBS installation there are *no* instances of `EventSubscription`.

## Notifications
A [`Notification`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/notification.rb) is for a specific `Event`, a specific `User` (`subscriber_id=1`) and one or more places where it should be displayed (`rss=true`, `web=false`).

All notifications are triggered with the help of `SendEventEmailsJob`. This job depends on `NotificationService::Notifier` and this class is further using `NotificationService::RSSChannel` and `NotificationService::WebChannel` depending on the subscription channel.