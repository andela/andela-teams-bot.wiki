`Sims Team` allows us to draw a few insights from Pivotal Tracker.

* Run the `/team` or `/teams` Slack command.
    * ![image](https://user-images.githubusercontent.com/6097630/52911289-fdc23f00-32a1-11e9-832a-ed894b5b1d79.png)
* Click the `Analytics` button.
    * ![image](https://user-images.githubusercontent.com/6097630/52911347-dae45a80-32a2-11e9-9158-ef13acef8873.png)
* Click the `Pivotal Tracker...` button
    * ![image](https://user-images.githubusercontent.com/6097630/56354813-9dca1500-61cc-11e9-968b-76e3150a8f3e.png)
* This brings up a __PT Analytics__ dialog.
    * ![image](https://user-images.githubusercontent.com/6097630/56354948-f6011700-61cc-11e9-8fad-38f1fd8c1bf9.png)
    * The __PT Project URL__ field is where you specify the URL of the Pivotal Tracker project.
    * The __From__ and __To__ fields are date fields. Only stories/tickets touched within the period marked by those dates will be considered.
    * The __Analytics Type__ field gives you the opportunity to specify how you want the data to be presented. The available types are discussed below.
* On submitting the dialog a link is generated and sent to you on Slack.
    * ![image](https://user-images.githubusercontent.com/6097630/56355299-dfa78b00-61cd-11e9-96e0-83eab0332576.png)
    * Click on the link to view the info on a browser.

### Users and the skills they have touched
This view lists out users and, for each user, the skills they have touched.

![image](https://user-images.githubusercontent.com/6097630/56358006-3a90b080-61d5-11e9-92d6-b2f450dbc717.png)

Note: To identify the skills attached to a story on a Pivotal Tracker board, the app checks for labels that start with `skill:`

![image](https://user-images.githubusercontent.com/6097630/59844831-bdf48c80-9353-11e9-8a1d-42ea0b744e92.png)

In the above image, the only label that will be considered as a skill is `skill: setting up react with webpack`.

### Skills and the users who touched them
This view lists out skills and, for each skill, the users who touched them.

### Users and the stories they have touched
This view lists out users and, for each user, the stories they have touched.

### Stories and the users who touched them
This view lists out stories and, for each story, the users who touched them.

### Kanban view
This view groups the stories into different [Kanban](https://www.atlassian.com/agile/kanban) views, according to the current states of the stories.

(The view shown below is an ad hoc view; the actual view is still being worked on)

![image](https://user-images.githubusercontent.com/6097630/56357267-2946a480-61d3-11e9-9986-c2cd95b07cd1.png)

### Users' collaborations
This view shows how users are collaborating with one another.

(The view shown below is an ad hoc view; the actual view is still being worked on)

![image](https://user-images.githubusercontent.com/6097630/56357546-f18c2c80-61d3-11e9-8f5c-0467c2b84aa9.png)