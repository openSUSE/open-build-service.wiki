# Mob-programming

[Mob-programming](https://mobprogramming.com/) is a software development approach where the whole team works on the same thing, at the same time, in the same space, and on the same computer.

As an agile team we could modify the mob-programming procedure at any time, in order to find better ways to perform these sessions.

## How do we do it?

First of all, nobody is forced to attend or to stay. Someone can leave whenever he/she feels like he/she’s not helping. And as a remote team:

- Remote everybody
- Everyone one his/her laptop
- Screen sharing
- Camera ON
- 20 minutes intervals

## Tools

We use a different kind of tools:

- **Screen Sharing**: GotoMeeting
- **Notes:** Etherpad
- **Editor**: whatever the driver is comfortable with (atom, emacs, vim, etc.)

## Roles

**Driver:** the person who codes, takes the decisions and ask for help when he needs it.

**Navigator:** the person who explains what they try to achieve, only expressing intent and not coding out loud. Of course, he can help the driver at any time.

## Let’s start

When we start the mob-programming session, we discuss the topic to ensure that everyone understands the same and clarify any doubts. In this first step, we also begin talking about the possible solutions to the problem.

When all the participants are in sync, two  volunteers start with the **driver** and **navigator** roles # for 20 minutes. After their time slot, two new participants take the roles.

All the team can take part, as navigators, if they consider that something is missing or they have something important to say or advice. Always, trying not to interrupt the main navigator or other colleagues, being polite and raising the hand.

If new participants come int the middle of a mob-session, we should explain them the rules and decisions before they start participating, preferably when we switch roles.

## **Mob is over!**

When we finish the session, we push the last commit, and if the feature is done:

- squash commits when needed
- remove “WIP” texts and write [good commit messages](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md#proper-commit-messages)
- add everyone as Co-authors
- create a [good Pull Request](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md#the-perfect-pull-request) if we haven’t yet