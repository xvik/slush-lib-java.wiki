## Generator is deprecated 
Please use [yeoman generator](https://github.com/xvik/generator-lib-java) instead.

Yeoman version is an evolution of this generator (which was initially planned as temporrary solution).

### Differences with slush generator

* New project could be generated now in subfolder (no need to always create base folder as before)
* Automatically stores some answers in global config (no need to maintain it manually)
* Use github api to resolve user name and email by login
* All answers are remembered now, so after update there will be less places to correct (or maybe not at all)
* Questions now contain more smart defaults and validators
* Update mode is silent by default (as soon as all answers available)
* Improved maven central sync option behaviour: its always set to false now, because it's impossible to sync on first release. On project update correct value set.
* Dependencies section from `build.gradle` file moved to separate `build-deps.gradle` file. This simplifies project upgrade and a bit more simple in use.
* Added global gradle properties validation: generator now prints warning if some configurations are not set (bintray user, sonatype user). 
* Adds executiable flag to gradlew automatically (*nix)
* Removed sun_checks.xml checkstyle config, because it was removed from checkstyle distribution.
* Documentation refactored
* Anonymous usage statistics (with [insight](https://github.com/yeoman/insight))
 
### Migration guide

* Make sure you don't have uncommited changes
* Follow [setup guide](https://github.com/xvik/generator-lib-java#setup) to install yeoman and new generator
* [Run generator](https://github.com/xvik/generator-lib-java#usage) in your project's dir
* Answer all questions using data from your build.gradle (like description or tags). Correct answers will simplify updates in the future (less places to correct)
* Add build-deps.gradle and .yo.rc.json to git
* Copy your dependencies to build-deps.gradle (use git diff to copy old section)
* Generator set maven central option to false. If you use it either correct manually or run generator one more tiume (it will use your answer and insert correct value)
* (Optionally) remove gradle/conf/checkstyle/sun_checks.xml
* If you havn't remove slush badge at the end of readme, please update it to:
```
[![java lib generator](http://img.shields.io/badge/Powered%20by-%20Java%20lib%20generator-green.svg?style=flat-square)](https://github.com/xvik/generator-lib-java)
```

Thats all!