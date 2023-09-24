With Abrantes you can track in Google Analytics 4 not only the variants that convert better, you can track all user behavior in all pages in an experiment. All you need is that a GA event is triggered in a page. This includes [automatically collected events](https://support.google.com/analytics/answer/9234069).

First you'll need a **custom dimension to track the experiment results**. You'll need to have one custom dimension for each simultaneous experiment on the same page or that share the same goal page. However, to keep things simple, it's advisable to have one custom dimension for each simultaneous experiment on the same site. For most websites 2 to 5 reusable dimensions is enough. You can name them `experiment_1`, `experiment_2`...

- On your GA4 propriety go to Admin > Custom definitions
- Click the blue button "Create custom dimension"
- Dimension name can be, for example, "Experiment 1"
- Scope should be always "Event"
- Description anything you want, but please note that it's advisable to reuse this custom dimension in future experiments
- Event parameter should be for example "experiment_1". You should name it lowercase and snake case as in this example.
- Click save and done


