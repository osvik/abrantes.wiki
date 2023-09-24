With Abrantes you can track in Google Analytics 4 not only the variants that convert better, you can track all user behavior in all pages in an experiment. All you need is that a GA event is triggered in a page. This includes [automatically collected events](https://support.google.com/analytics/answer/9234069).

First you'll need a **custom dimension to track the experiment results**. You'll need to have one custom dimension for each simultaneous experiment on the same page or that share the same goal page. However, to keep things simple, it's advisable to have one custom dimension for each simultaneous experiment on the same site. For most websites 2 to 5 reusable dimensions is enough. You can name them `experiment_1`, `experiment_2`...

- On your GA4 propriety go to Admin > Custom definitions
- Click the blue button "Create custom dimension"
- Dimension name can be, for example, "Experiment 1"
- Scope should be always "Event"
- Description anything you want, but please note that it's advisable to reuse this custom dimension in future experiments
- Event parameter should be for example "experiment_1". You should name it lowercase and snake case as in this example.
- Click save and done

Now to store data in this custom dimension your experiment should use:

```javascript
MyTest.track("experiment_1");
```
Please note "MyTest" is an example and should match the name used to create the object in the previous line:

```javascript
var MyTest = Object.create(Abrantes);
```

That's it, now Abrantes can store all behaviors in Google Analytics 4 and it's time to create reports.

## Creating reports in Google Analytics 4

Please note that GA4 does not allow you to access data about the current day and in some cases it will take more than 24h until the full data is available.

