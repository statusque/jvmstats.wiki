A monthly search on GitHub gives a good indication of which JVM languages are alive and kicking. The search methodology isn't perfect, but it's a decent indication.

The list of languages does *not* include JRuby, Jython, and so on. To be considered for the list, it has to predominantly be a JVM language, not just a language with a JVM backend port.

We *do* check a lot more languages than those on the list, but we only include it here if there are more than 10 active repositories last month.

  - Josh, Tyler and Logan

# JVM language activity, June 2016

June isn't very exciting, just an expected overall reduction in activity. The September update should be more interesting.

Search: *language:xyz pushed:>2016-06-01*, result >= 10

               Officially                   Active
    Language    Released    Sponsor      Repositories   Previous
    ============================================================
    Java*         1995      Oracle            157,763    185,034
    Scala         2004      EPFL                5,973      6,508
    Clojure       2007      Clojure team        2,455      2,696
    Groovy        2003      Groovy team         1,734      1,865
    Kotlin        2016      Jetbrains           1,061      1,075
    Xtend         2011      Eclipse Foundation     68         73
    Frege         2011      Frege team             16         26
    Ceylon        2011      Red Hat                13         13

*) We would really like to segregate on Java version. If anyone got a good idea on how to do this reliably, please add an issue explaining how.


# Update frequency of this list

A script automatically checks Github every month and updates this repository with a new report (repository moved in June 2016)

# Java

Java is incredibly popular and we expect no change here. Java 9 brings several future-proofing features.

# Scala

By far the second most popular language on the JVM. However, Kotlin is growing so fast that we think this may change in a few years. That said, Odersky and team appears to have a plan for modernizing the language (or provide an alternative), which may help boost popularity even further. Take a look at https://github.com/lampepfl/dotty

# Kotlin

Jetbrains secured a solid reputation with their IntelliJ platform, and Kotlin benefits greatly from this in various ways. The solid growth comes partly from their Android support (Android Studio supports Kotlin out of the box), partly from the fact that Kotlin integrates so well with Java.

# Clojure

Rick Hickey struck a chord with the marriage of Lisp and the huge JDK library. Clojure has seen steady growth since the inception, and the recent surge in functional programming interest isn't hurting.

# Xtend

Xtend is steadily growing after establishing itself as a great language for creating DSL's on the JVM platform (using Xtext usually)

# Groovy

The popular build system *Gradle* is making sure Groovy isn't going away any time soon. A lot of people use Groovy to make tiny DSL's as well.

It is worth noting that Kotlin is now considered the recommended language for Gradle plugin development. It seem likely to us that Kotlin will also be the preferred language for writing Gradle *scripts*, but that remains to be seen. See https://github.com/gradle/gradle-script-kotlin/wiki/Frequently-Asked-Questions for more information.

# Ceylon

Ceylon is a language aimed at large teams, and thus has very strong support for modularity. While actively developed, it has so far not seen widespread adoption. We hope the upcoming Android support will increase interest.

# Frege

A language I expect will enjoy continued growth, given that it's based on ideas from Haskell (which is growing like crazy these days!)

# Other languages

Add an issue if you want to see your favorite language on the list.
