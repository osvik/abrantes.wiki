Abrantes can work with a tag management solution like for example Google Tag Manager (GTM).

To have Abrantes working with a tag management solution use the [plugin add2DL](https://github.com/osvik/abrantes/blob/main/plugins/add2DL.js). See the [add2DL example](https://github.com/osvik/abrantes/blob/main/examples/add2DL.html) for more information.

By default Abrantes will push the event `run_ab_test`with the `ab_test_data`, but this can be overridden by the settings `yourTest.settings.dataLayer.eventName` and `yourTest.settings.dataLayer.customDimension`. Overriding the settings is useful if you want to run more than an experiment in the same page(s). 

