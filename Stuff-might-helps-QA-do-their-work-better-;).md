## Basic things

1. Minimal description of implemented stuff (some tasks may not contain that, mostly tech tasks).It helps us to figure out what was done and how we need to check it. It also allows us all to have some cool backlog which later helps to figure out how it works and why exactly in this way.

2. Acceptance criteria - this is minimally required info which **we want to see** in all tickets. Please help us to understand all ideas of stuff implemented here. We need a least a one-two theses.
*Example:* Push notification is available for list/folder common users. Pro or agent users shouldn't receive pushes.

3. Actual status - Jira is main for QA tool which help us to figure out what is ready for testing, what we should do today and what is expected soon. By default we're taking tasks for testing only from TO-TEST column. So please, don't forget to update status.

4. Release versions and sprint - This two fields from not only sprint and release scope. It's also about our plans and the deadlines. It helps us to understand how many time we have to finish all activities (development, testing, review). We're also using it to define our testing efforts. Define it or ask PM to do that when u file any tasks.

## Advanced things that might improve testing accuracy and effectiveness.

Here is a list of useful info that might be added right to the description or into the comments.

1. Is everything done? or we need to check just a some part of this feature? Maybe some another task blocks us?

2. What branch we need to deploy to check this specific feature? - development plugin is the best solution for this.![](http://joxi.ru/brRDNp0IQ5yvV2.png)

  It allows us to know if the feature already merged to Master or we need to use some specific branch.
*Additional comments about that are also appreciated :wink:*

3. Designs. There is nothing to say. It just need to be seen 👀 

4. Are there some specific details, conditions or limits we need to know? Some basic scenarios of using? Basic scenarios for testing?
  *E.g* We can manually trigger "building" and "search" type push notifications only for folder users.
  *E.g* Try to use this script to restart push queues in case pushes stop come to device.
  
  It also might be some recommendations like - please ensure that device received push token before starting testing push notifications or A/B switcher is added to respective menu in Zettingz.

5.  Impact area - is important thing. Especially for the tech tasks such as some framework update or refactoring. Then less functional info we have then more we need to know about this changes, especially! what might be affected.

5. It also would be really great to have some high level architecture map for big features that has a lot of separate modules, such as push notifications.
So if u can to make a simple block-diagram - do it! :)


*We're really often meets some difficulties based on our background. As QA guys (I'm sure it's not only for QA) we know a lot. But we do not know much more.
Some of our knowledge might be often useful - I'm talking about user experience and some default practices. But in some specific cases when we don't have enough details it might be some kind of bad (unnecessary) knowledge. That allow us to think - "everything looks fine", but in result it just confusing us.
The best solution is - share details.*
*Help us to get better background and improve our useful knowledge.*