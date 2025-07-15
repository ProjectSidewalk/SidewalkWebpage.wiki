We periodically check for updates to the various libraries that we use to power Project Sidewalk. Below we list the libraries that we're using, along with how to check for and download updates to those libraries. This is a work in progress, as we try to make the process of keeping libraries up-to-date more streamlined and consistent.

When updating, please update the version numbers that we're using below. This makes it easier to know whether a library has a new update available when scanning through the list next time.

## Scala
After making any changes, you'll want to rerun `npm start` to trigger the new versions to download.

- Scala: 2.13.16
    - Note: For now, we're using Scala 2.13. There is [an open ticket](https://github.com/ProjectSidewalk/SidewalkWebpage/issues/3936) for upgrading to Scala 3, as that's a major lift and we're not sure if all the libraries we use support it yet.
    - Releases: https://www.scala-lang.org/download/all.html
    - How to update: edit the `scalaVersion` line in the build.sbt
- sbt: 1.11.3
    - Note: You may need to update the Play Framework at the same time as sbt for major updates.
    - Releases: https://github.com/sbt/sbt/releases
    - How to update: Set the version in project/build.properties. The new version will be downloaded and used automatically when you next run `npm start`
- Play Framework: 3.0.8
    - Check if there's a new release: https://www.playframework.com/changelog
    - How to update
        1. Change the version number in plugins.sbt
        1. Change the version number in build.sbt for the plugins provided by play that have the same versioning scheme
- play-mailer/play-mailer-guice: 10.1.0
    - Releases: https://mvnrepository.com/artifact/org.playframework/play-mailer
    - Knowing which version to use: https://github.com/playframework/play-mailer?tab=readme-ov-file#versioning
- play-json: 3.0.5
    - Releases: https://github.com/playframework/play-json/releases
- play-silhouette (and associated plugins): 10.0.3
    - Releases: https://mvnrepository.com/artifact/org.playframework.silhouette/play-silhouette
    - Changelog: https://github.com/playframework/play-silhouette/releases
    - Knowing which version to use: https://github.com/playframework/play-silhouette?tab=readme-ov-file#version-compatibility-matrix
- scala-guice: 6.0.0
    - Note: Versions 6.0.0 and 7.0.0 are identical, except that [the javax namespace is changed to jakarta](https://github.com/google/guice/wiki/Guice700#jee-jakarta-transition). It seems as though Play has not made this transition themselves yet (as of Play 3.0.8). So even if we change the namespace in all of our code, we end up with errors from core Play functionality. So we need to stick with version 6 until Play makes this change. So it's worth keeping an eye on the [Play Framework changelog](https://www.playframework.com/changelog) to see if this is updated in the future.
    - Releases: https://mvnrepository.com/artifact/net.codingwell/scala-guice
    - Changelog: https://github.com/codingwell/scala-guice/blob/develop/CHANGELOG.md
- ficus: 1.5.2
    - Releases: https://mvnrepository.com/artifact/com.iheart/ficus
- postgresql (the driver in build.sbt): 42.7.7
    - Releases: https://mvnrepository.com/artifact/org.postgresql/postgresql
    - Changelog: https://jdbc.postgresql.org/
- play-slick/play-slick-evolutions: 6.2.0
    - Releases: https://mvnrepository.com/artifact/org.playframework/play-slick
    - Knowing which version to use: https://github.com/playframework/play-slick?tab=readme-ov-file#all-releases
- slick-pg (and associated plugins): 0.23.1
    - Releases: https://mvnrepository.com/artifact/com.github.tminglei/slick-pg
    - Changelog: https://github.com/tminglei/slick-pg/releases
- jts: 1.20.0
    - Releases: https://mvnrepository.com/artifact/org.locationtech.jts/jts
    - Changelog: https://projects.eclipse.org/projects/locationtech.jts
- jackson-datatype-jts: 1.2.10
    - TODO We need to get more clarity on this library. I think that I struggled to find a version that was compatible with the versions of slick-pg and jts that we're using. There are much newer versions available, but they may not have worked for some reason? The releases link below doesn't show all available versions. You can see other repos that offer the library [here](https://mvnrepository.com/search?q=jackson-datatype-jts), and some offer many newer versions. For now, we can just do any minor upgrades that become available at the link below until we want to invest the time into figuring out what it takes to make the full upgrade.
    - Releases: https://mvnrepository.com/artifact/org.n52.jackson/jackson-datatype-jts
- scala-parallel-collections: 1.2.0
    - Releases: https://mvnrepository.com/artifact/org.scala-lang.modules/scala-parallel-collections
- play-bootstrap: 1.6.1-P28-B3
    - Note: The version number, 1.6.1 is the newest. Looks like there haven't been updates since April, 2020. The P28-B3 at the end of the version number means "Play version 2.8, Bootstrap version 3". We're using Boostrap 3 right now (not Bootstrap 4). And Play 2.8 was the newest version when the most recent version of play-bootstrap was released. The library continues to function despite not being updated in 5+ years. We have very few pages that actually use it (really just our authentication pages). I don't expect this library to be updated again, and we're likely just going to keep using it until it breaks and we're forced to figure something else out!
    - Releases: https://mvnrepository.com/artifact/com.adrianhurt/play-bootstrap
    - Docs: https://playframework.github.io/play-bootstrap/
- jai_core: 1.1.3
    - Note: There are no new releases for this library. The GeoTools libraries that we use to generate Shapefiles/GeoPackages use it, though they have [long term plans to phase it out](https://github.com/geotools/geotools/wiki/Replace-JAI).
    - Releases: https://mvnrepository.com/artifact/javax.media/jai_core
- gt-shapefile/gt-epsg-hsql/gt-geopkg: 29.6
    - Note: I believe that we froze at this old version for some compatibility issues. Though I am not convinced that we couldn't figure out how to move forward to newer versions. The project continues to be actively maintained and improved, so there are likely benefits to figuring out how to upgrade this library.
    - Releases: https://mvnrepository.com/artifact/org.geotools/gt-shapefile?repo=geotools-releases
    - Changelog: https://github.com/geotools/geotools/releases

## JavaScript
- js-cookie
    - download: https://unpkg.com/js-cookie
    - changelog: https://github.com/js-cookie/js-cookie/releases
- async-lock (if we download a new one, prob need to remove the module.export line at the end)
    - download: https://cdn.jsdelivr.net/npm/async-lock@1.4.1/lib/index.min.js
    - version list: https://github.com/rogierschouten/async-lock/releases
- betterknown
    - download: https://unpkg.com/betterknown
    - version list: https://www.npmjs.com/package/betterknown?activeTab=versions
- turf.js
    - download (change version number in URL): https://unpkg.com/@turf/turf@7.1.0/turf.min.js
    - changelog: https://github.com/Turfjs/turf/releases
- moment.js
    - download main file: https://momentjs.com/
    - download individual language files: https://github.com/moment/moment/tree/develop/locale
    - changelog: https://github.com/moment/moment/blob/develop/CHANGELOG.md
- i18next
    - download: https://unpkg.com/i18next/dist/umd/i18next.min.js
    - changelog: https://github.com/i18next/i18next/blob/master/CHANGELOG.md
- i18nextXHRBackend
    - download for minified file is linked on this page: https://github.com/i18next/i18next-http-backend
    - changelog: https://github.com/i18next/i18next-http-backend/blob/master/CHANGELOG.md
- mapbox-gl js & css
    - download most recent using script tags here: https://docs.mapbox.com/mapbox-gl-js/guides/install/
    - changelog: https://github.com/mapbox/mapbox-gl-js/blob/main/CHANGELOG.md
- mapbox-gl-language
    - download latest: https://unpkg.com/@mapbox/mapbox-gl-language
    - changelog: https://github.com/mapbox/mapbox-gl-language/releases
- mapbox-search-js
    - download for minified file is linked on this page: https://docs.mapbox.com/mapbox-search-js/guides/install/
    - changelog: https://docs.mapbox.com/mapbox-search-js/guides/changelog/
- bootstrap-datepicker
    - download: https://unpkg.com/bootstrap-datepicker@1.9.0/dist/js/bootstrap-datepicker.min.js
    - download css: https://unpkg.com/bootstrap-datepicker@1.9.0/dist/css/bootstrap-datepicker.min.css
    - changelog: https://github.com/uxsolutions/bootstrap-datepicker/blob/master/CHANGELOG.md
    - There are also language-specific files that we haven't bothered with yet since it's only on admin pages right now.
