## Why Code Review?

We consider code reviews to be one of the best ways to share knowledge. About features, syntax, design and even software architecture. We think everyone needs to code review, especially the contributions of regular contributors so we can expand our common ground.
 
## When to Code Review?

Code review should be part of your hacking routine. Set aside a specific time of the day, a day the week, or do it in between other things. Whatever fits you and your current workload best.

The essential bit is to make it important enough, so you do it regularly. Hold yourself accountable to it, keep track of your [numbers](https://github.com/hennevogel) and plan reviewing into your deliverable commitment.
 
## What to Code Review?

We believe every code submission should be reviewed to determine its maintainability. That means you, the reviewer, should check that the submitted code is:

### Functional

What makes contributions functional? If a UI is included, you should review it in your browser. Check out the changes and use your development environment. Or fire off a [review app](https://github.com/openSUSE/open-build-service/wiki/Review-apps). Is this new UI following UI patterns we already use in the app? Is it a big enough change to warrant to be in the [beta program](https://github.com/openSUSE/open-build-service/wiki/Feature-Toggles) somehow? Is it [responsive](https://github.com/openSUSE/open-build-service/wiki/Responsive-Guidelines)? [Performant](https://developer.mozilla.org/en-US/docs/Tools/Performance)? [Accessible](https://addons.mozilla.org/de/firefox/addon/wave-accessibility-tool/)? Is the micro copy spellchecked?

If it includes an API, you should review this locally with osc api. How well is the API matching the already existing APIs style? Will we use this API together with others APIs in a workflow? Imagine you would have to code an osc command around this. Is there understandable API documentation included?

These are of course just some of the things you should review for UI/API changes, take your time and let your good judgement loose. You are using developer web UIs and APIs all day long, you are an expert.
 
### Tested

Of course the first thing you can look at is the [test coverage of the PR](https://qlty.sh/gh/openSUSE/projects/open-build-service). But that isn't the only thing you should check. Are the specs following what we [set out to test?](https://github.com/openSUSE/open-build-service/blob/master/src/api/spec/README.md) Are [data migrations](https://github.com/openSUSE/open-build-service/wiki/Data-Migrations) tested? Do VCR cassettes reflect what the backend would return outside of the spec? Does the spec really need to have the backend/VCR enabled?

The test suite is an important part of our code base and you should apply the same considerations to things in the spec/ directory as you do things in the app/ directory!
 
### Secure

The OBS is the software supply chain if many companies. If you can successfully attack it you can attack all of OBS customers. So how could someone make use of the change you review to cause harm to our users? Can people only see what they are supposed to see? Can people only change what they are supposed to be able to change? Is user input properly validated before it gets to the database? Are we displaying user input securely?
 
### Efficient

Does this change produce the desired output while including the minimum amount of "waste"? How much does it cost? How well would this perform with thousands of objects? How much of it is unnecessary effort? How well is the spec for this change performing? CI time is developer waiting time! What is the performance impact of included migrations?
 
### Understandable

We are writing the legacy code of tomorrow. People the come after us (yourself in a month) will need to make sense of this change while we are not around anymore (because you have forgotten about it). Do the commit messages convey why this change was introduced? Does this invent new names for things we already named in OBS? Is this change using speaking names for classes, methods, variables? Has it a low level of [cleverness](https://www.hillelwayne.com/post/cleverness/)? Does it follow the agreed upon software design patterns? Does it consist of small commits and a small pull request scope? Would this warrant changes to our [developer documentation](https://github.com/openSUSE/open-build-service/wiki)?

### Deployable

We practice continuous deployments, will this work? Will [migrations](https://github.com/ankane/strong_migrations) cause downtime? Is it documented that there are other manual steps needed, like a configuration change? Does the change send the right amount of application or system performance/health metrics? Have all the OBS admins be informed about breaking changes, new feature toggles or manual steps?
 
### Shipable

At some point we are going to cut a release with this code. Does this change require changes in our [user documentation](https://openbuildservice.org/help/)? Are breaking changes, deprecations or manual steps for OBS admins documented in the release notes? Does this change need to be backported to older releases?

## How to Review

There are many different ways in which you can collaborate for a code-review. Make use of the way that makes most sense to everyone involved.

- GitHub Reviews are the default, but not always the best solution.
- Pair Programming (2 people code and review together at the same time)
- Mob Programming (many people code and review together at the same time)
- Pair Reviews (2 people review a PR from a submitter together)
- Review Meeting (submitter and reviewer are in the same room)

We also have written down the [ground rules](https://github.com/openSUSE/open-build-service/blob/master/CONTRIBUTING.md#how-to-provide-feedback) on how we think you should conduct yourself in review.

## When to Merge Code

When you give a PR a positive review and the required checks have passed, you should merge it.

If you want more people to review, then please make sure you mention this in a comment. And then also make sure that people actually know that you want them to. Assign a review if you have someone special in mind or talk to the group in on of our various channels.

If you don't want a PR to be merged, no matter the review, attach the DO NOT MERGE label and explain why in a comment.