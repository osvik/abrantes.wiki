This page documents the Abrantes proprieties and methods. Please check the [examples](https://github.com/osvik/abrantes/tree/main/examples) to see how to use them.

## Creating an object that inherits from Abrantes 

A test is usually an object that uses Abrantes as the prototype. Most tests start with something like:

```javascript
var MyTest = Object.create(Abrantes);
```

## Abrantes.testId and Abrantes.variant

Usually this proprieties aren't changed directly. They are used by the different methods.

## Abrantes.assignVariant

First it checks if the user has seen the experiment before and if it does it shows the same variant as earlier.

If the user hasn't seen the experiment it assigns a variant randomly.

It takes two parameters, the experiment ID and optionally traffic allocation that by default is 1, but it can be less, if you don't want everyone to enter the experiment. For example with a traffic alocation of 0.5, half of the users will enter the experiment.

This method fires a window event `abrantes:assignVariant` that can be used from the codebase.

## Abrantes.importVariant

It imports the test ID and the variant from the URL parameters. Can be used during development and testing of the experiment or for cross domain experiments with redirects.

For example a page with the params `?MyTest=1` will run the variant 1 of the experiment MyTest

## Abrantes.makeCrossSiteURL

## Abrantes.crossSiteLink

## Abrantes.renderVariant

## Abrantes.persist

## Abrantes.readPersistent

## Abrantes.settings

## Abrantes.variants

## Abrantes.randomVar

## Abrantes.redirectTo

## Abrantes.track
