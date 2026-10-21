# Adobe WCAG audit wiki Desktop
In deze audit wordt de website van https://www.adobe.com/ geanalyseerd op basis van toegankelijkheid en prestaties volgens de WCAG richtlijnen. Hiervoor is Google Lighthouse gebruikt om de rapporten te realiseren.

Insight rapport link: https://pagespeed.web.dev/analysis/https-www-adobe-com/qsa26zwzzl?form_factor=desktop

## Algemeen overview
* Performance - 55/100
* Accessibility - 100/100
* Best practice - 81/100
* SEO - 92/100

### Metrics
* First Contentful Paint 1.1s
* Largest Contentful Paint 7.5s
* Total Blocking Time 240ms
* Cumulative Layout Shift 0.007
* Speed Index 6.2s

## Insights
1. Use efficient cache lifetimes (Est savings of 357 KiB)
2. Forced reflow 
3. LCP breakdown
4. Font display (Est savings of 10ms)
5. Improve image delivery (Est savings of 391KiB)
6. Legacy JavaScript (Est savings of 9KiB)

## Diagnostics
1. Minimize main-thread work (6.8s)
2. Reduce JavaScript execution time (2.4s)
3. Reduce unused JavaScript (Est savings of 295KiB)
4. Image elements do not have explicit width and height
5. Minify CSS (Est savings of 14KiB)
6. Minify JavaScript (Est savings of 26KiB)
7. Reduce unused CSS (Est savings of 78KiB)
8. Avoid enormous network payloads (Total size was 17,849KiB)