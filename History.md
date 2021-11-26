# ![](https://raw.githubusercontent.com/k3b/ToGoZip/master/app/src/main/res/drawable-hdpi/ic_launcher.png)  ToGoZip history.


## [2.1.27.210419](https://github.com/k3b/ToGoZip/releases/tag/v2.1.27.210419)

* Made compatible with android-10 (Migrated to api29, AndroidX)
* Now requires Android-4.1 or later (minSdk-16)

## [2.0.17.181130](https://github.com/k3b/ToGoZip/releases/tag/v2.0.17.181130) 

* requires Android-2.1 or later (minSdk-7). If you have Android-5 or later prefer to use 2.1.27 or later.
* New: Settings-Menu send/view/edit/delete zip
* New Option to have logfile in zip; 
* New Option for automatic zip-subfolder-path creation
* bugfix if duplicate file in zip-subfolder

## [2.0.13.18130](https://github.com/k3b/ToGoZip/releases/tag/v2.0.13.18130) new translation ru ar updates bn ja

* Translation New: ar, ru.
* Translation Update: bn, ja

## [2.0.12.180516](https://github.com/k3b/ToGoZip/releases/tag/v2.0.12.180516) translation updates id, vi, pl, ja, fr

* Translation New/Update (100%): Vietnamese by allen44, Japanese by naofum, Polish by sebastianoconnell1, French by Poussinou
* Translation Update (>= 95%): Indonesian by Ryal (ryal)

## [2.0.11.171227](https://github.com/k3b/ToGoZip/releases/tag/v2.0.11.171227) Made app compatible with Android-6, -7, -8 + lots of translations

* [#8 Fix](https://github.com/k3b/ToGoZip/issues/8):
  * Reimplemented Zip-Engine through Storage-Access-Framework
  * zipping now works with android-7 
  * Added two different zipfolder picker: 
    * one file-folder based for android-2.1-4.4 
	* and on SAF-Tree based for android-5 and newer
* Translation: Indonesian (by isaideureka)
* Translation: Chinese Traditional (by incrediblesnow)
* Translation: Nederlands (Dutch) by Omer Surer (omersurer)
* Translation: Português (Portuguese) by Miguel Dos Reis (siersod)
* Translation: Magyar (Hungarian) by csongorhunt
* Translation: Norsk (Norwegian) by hjalmarcoin
* Translation: Polish by mejser
* Translation update: Chinese Simplified (by daijia)
* Translation update: Turkish by vitruvianman
* Translation all: fixe technical problems with encodig, newline, html escaping

## [v1.0.10.171128](https://github.com/k3b/ToGoZip/releases/tag/v1.0.10.171128)

* [#6 Bengali translation](https://github.com/k3b/ToGoZip/issues/6) by Md Rokonuzzaman Rifat (mrrifat1)
* [#6 Spanish translation](https://github.com/k3b/ToGoZip/issues/6) by NeHoMaR
* [#6 Turkish translation](https://github.com/k3b/ToGoZip/issues/6) by ozmodias
* [#6 Chinese Simplified translation](https://github.com/k3b/ToGoZip/issues/6) by daijia
* Prepared for fordroid localized app translations for en-US, ja-JP, fr-FR, zh-CN, tr-TR, bn-BD, es-ES, de-DE

## [v1.0.9.170725](https://github.com/k3b/ToGoZip/releases/tag/v1.0.9.170725)

* [#4 japanese translation](https://github.com/k3b/ToGoZip/issues/4) by naofum
* [#5 french translation](https://github.com/k3b/ToGoZip/issues/5) by Poussinou
* [#6 Added setting **Language**:](https://github.com/k3b/ToGoZip/issues/6) Allows to set gui language. Default is (device language).

## [v1.0.8.170626](https://github.com/k3b/ToGoZip/releases/tag/v1.0.8.170626)
* maintenanace release 
* linked against more up to date libs
* build-fixes

## [v1.0.6.20141207](https://github.com/k3b/ToGoZip/milestones/v1.0.6.20141207)
* feature complete
* [#2 Added support for non file content](https://github.com/k3b/ToGoZip/issues/2): text, internet-urls, Clipboard: Short texts will be collected in one file; long texts get one file per long text.
* Added german translations

## [v0.2.2.20141120](https://github.com/k3b/ToGoZip/issues?q=milestone%3Av0.2.2.20141120)
* released on [fdroid](https://f-droid.org/repository/browse/?fdid=de.k3b.android.toGoZip) 
* Added Settings Activity to define zip-file.</li>
* Added Settings Debug Mode: Debug Messages copied to clipboard and added to LogCat.</li>
* Added this About-Box in Settings.</li>

## v0.1.1.20141109 - first version
* gui disabled because not implemented yet
* share menue "add2zip" for file(s) and/or folder without additional gui
* use hardcoded filename .../copy/2go.zip
