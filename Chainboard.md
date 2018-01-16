# Chainboard

## React --> Angular

Comparison TBD

***

## Structure

```
src
└───app
│   └───dashboard
│       └───charts
│           └───barchart #component
│           └───linechart #component
│           └───private-charts #component
│           └───public-charts #component
│       └───form #component
│       └───metric #component
│       └───welcome #component
│       │   dashboard.component #component
│       │   dashboard.module.ts 
│ 
│   └───impressum #component
│   └───menu
│       └───footer #component
│       └───header #component
│   └───not found #component
│   └───services
│       │   date-builder.service
│       │   private-statistics.service
│       │   PrivateStatistics.ts
│       │   public-statistics.service
│       │   PublicStatistics.ts
│ 
│   │   app.component #component
│   │   app.module.ts
│   │   app-routing-module.ts
│   
└───assets
    │   images
│   
└───environments
│   │   environment.prod.ts
│   │   environment.ts
```

Every `#component`-Folder is structured in four files a `.css` for styling, `.html` for html template, `.spec.ts` for tests, `.ts` for typescript logic.

### Assets
If you want to use images in html code, put and save them in the **Assets** folder. Otherwise, Angular doesn't see images.

***

## Semantic UI --> Materialize --> Angular Material

Semantic UI:
* well documented
* simple to learn
* difficult to install
* limited possibilities

Materialize
* easy to integrate
* well documented

Angular Material
* well documented
* easy to integrate



## Styling

* Component styling with Angular Material: https://material.angular.io/components/categories
* Layout achieved with Angular Flex Layout: https://tburleson-layouts-demos.firebaseapp.com
* Charts drawn with ng2-charts: https://valor-software.com/ng2-charts/ that's based on Chart.js: http://www.chartjs.org/docs/latest/
* Colors set in theme.scss with the help of: https://material.io/guidelines/style/color.html#color-color-tool