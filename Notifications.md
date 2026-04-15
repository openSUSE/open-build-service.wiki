- [Workflow](#workflow)
- [Event](#event)
- [EventSubscription](#eventsubscription)
   * [App Wide Default Subscriptions](#app-wide-default-subscriptions)
   * [Finding people subscribed to an Event](#finding-people-subscribed-to-an-event)
- [Notifications](#notifications)
   * [Notifications STI models](#notifications-sti-models)
   * [Creating Notification for the web UI channel](#creating-notification-for-the-web-ui-channel)
   * [Creating Notification for the RSS channel](#creating-notification-for-the-rss-channel)
   * [Viewing the Notifications](#viewing-the-notifications)
   * [Process Notifications When Testing](#process-notifications-when-testing)
   * [Create Notifications in Your Development Environment](#create-notifications-in-your-development-environment)

---

Details about our notification sub-system.

## Workflow
- An `Event` gets stored in the database
- `clockwork` periodically schedules a [`SendEventEmailsJob`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/jobs/send_event_emails_job.rb) every 30 seconds.
- `SendEventEmailsJob` goes over the `Event` table and
  - [`EventMailer`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/mailers/event_mailer.rb) sends email about `Event` that have a email `EventSubscription`
  - [`NotificationService::Notifier`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/services/notification_service/notifier.rb) creates `Notification` for all `Event` that have web/rss `EventSubscription`
  - Once done `Event.mails_sent` is set to `true` so the event subsystem knows we are done and can clean up after itself.

## Event
An [`Event`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/event/base.rb) describes things that happen throughout the whole OBS. See the [[Events]] documentation for details.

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

### App Wide Default Subscriptions

All `EventSubscription` instances that have neither the `user` nor the `group` attribute set are considered for all users and groups.
Those defaults can only be created by OBS admins via the UI. In a fresh OBS installation there are *no* instances of `EventSubscription`.

### Finding people subscribed to an Event

`EventSubscription` does not have a direct association with events. OBS uses [EventSubscription::FindForEvent](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/event_subscription/find_for_event.rb) to find people who have subscribed to an event.

```ruby
EventSubscription::FindForEvent.new(@event).subscriptions(:instant_email)
```

The process looks like that:
  - For each `Role` (e.g. `commenter`, `maintainer` etc.), find all the people that possibly would get a notification
  - Filter out the people that don't have a subscription for this type of `Event`, `Role` and "channel"
    - Also consider the default app wide default subscriptions
  - Skip the event originator because we consider this too much noise
  - Return all subscribers

`SendEventEmailsJob` then uses those subscriptions to decide whom to notify.

## Notifications

A [`Notification`](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/models/notification.rb) collects information about

- an `Event`
- that happened to a thing (`BsRequest`, `Comment` etc.) in OBS (`notifiable` association)
- other things in OBS (`Project` or `Group`) involved with the notifiable (`notified_projects`, `group` associations)
- a channel to display the notification on (`rss=true`, `web=false` attributes)
- people (`User` or `Group`) to display them to (`subscriber` association)

The code below will, for instance, create a web notification for the user henne, concerning henne home project.

```ruby
Notification.create(title: 'A comment was made for home:henne',
                    type: "NotificationComment",
                    event_type: 'Event::CommentForProject',
                    event_payload: {pay: :load},
                    subscriber: User.find_by(login: 'henne'),
                    subscription_receiver_role: 'maintainer',
                    notifiable: Project.find_by(name: 'home:henne'),
                    web: true
```

All notifications are created with the help of `SendEventEmailsJob` (yes this is a bad name and should change 😞). This job is using classes in the `NotificationService` module to create `Notification`. Depending on the subscription channel a bit different.

### Notifications STI models

List of models and event_types they handle

* NotificationPackage (notifiable_type: 'Package')
  * Event::RelationshipCreate
  * Event::RelationshipDelete
  * Event::BuildFail
  * Event::UpstreamPackageVersionChanged

* NotificationProject (notifiable_type: 'Project')
  * Event::RelationshipCreate
  * Event::RelationshipDelete

* NotificationComment (notifiable_type: 'Comment')
  * Event::CommentForRequest
  * Event::CommentForProject
  * Event::CommentForPackage
  * Event::CommentForReport

* NotificationGroup (notifiable_type: 'Group')
  * Event::AddedUserToGroup
  * Event::RemovedUserFromGroup

* NotificationReport (notifiable_type: 'Report')
  * Event::ReportForProject
  * Event::ReportForPackage
  * Event::ReportForRequest
  * Event::ReportForComment
  * Event::ReportForUser
  * Event::FavoredDecision
  * Event::ClearedDecision
  * Event::AppealCreated

* NotificationBsRequest (notifiable_type: 'BsRequest')

  Doesn't take event_type into account.

* NotificationWorkflowRun (notifiable_type: 'WorkflowRun')

  Doesn't take event_type into account.

### Creating Notification for the web UI channel

```ruby
NotificationService::WebChannel.new(@event, @subscription).call
```

1. As we only display the latest state of thing the notification is about we find the existing notifications for the notifiable and delete them
2. Create/Update the `Notification` and it's associations

### Creating Notification for the RSS channel

```ruby
NotificationService::RSSChannel.new(@event, @subscription).call
```

1. Create the `Notification` and it's associations if it does not exist

### Viewing the Notifications

The UI/API then uses the rich data the `Notification` collected to display/filter what's going on in OBS for people on [/my/notifications](https://build.opensuse.org/my/notifications)

![Notification UI](https://paste.opensuse.org/view/raw/35515301)

### Process Notifications When Testing

If you somehow need to process any pending notifications, execute `SendEventEmailsJob.new.perform_now` in a Rails console. This is especially useful when testing changes in the notifications feature after you've generated a few events like writing a comment in a request or adding a reviewer to a request.

### Create Notifications in Your Development Environment

When working on the notifications feature, it's helpful to have a few notifications for the `My Notifications` page. You can generate them by executing the following commands in your Docker development environment:

1. `bundle exec rake dev:test_data:create` (This will reset your development database and setup the Admin user)
2. `bundle exec rake dev:notifications:data[2]` (This will create notifications for the Admin user)