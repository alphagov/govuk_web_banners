# Changelog

We use the GOV.UK versioning guidelines.
Mark breaking changes with BREAKING:. Be sure to include instructions on how applications should be upgraded.
Include a link to your pull request.
When adding a new banner to gov.uk page, release a minor version.
For typos, release a patch version.

# 2.2.0

* Add configuration for HMRC banners 2026/12/10 URB 54 and URB 55 [PR #407](https://github.com/alphagov/govuk_web_banners/pull/407)

# 2.1.0

* Update to govuk_publishing_components 72.0.0 [PR #396](https://github.com/alphagov/govuk_web_banners/pull/396)

# 2.0.0

* BREAKING: Read emergency banner from configuration file PNP-10291 [PR #359](https://github.com/alphagov/govuk_web_banners/pull/359)
  Upgrading to this version of the gem requires updating your app's config file for this gem from:

  `Rails.application.config.emergency_banner_redis_client = <your redis setup>`

  to

  `Rails.application.config.emergency_banner = GovukWebBanners::EmergencyBanner.new`

# 1.45.0

* Add configuration for MTD banners 2026/11/23 URB-53 and HMRC banners 2026/10/19 URB-52 [PR #367](https://github.com/alphagov/govuk_web_banners/pull/367)

# 1.44.0

* Add configuration for HMRC banners 2026/10/20 URB-51 [PR #344](https://github.com/alphagov/govuk_web_banners/pull/344)

# 1.43.0

* Add configuration for HMRC banners 2026/10/09 URB-50 [PR #340](https://github.com/alphagov/govuk_web_banners/pull/340)

# 1.42.0

* Add configuration for HMRC banners 2026/10/02 URB-49 [PR #306](https://github.com/alphagov/govuk_web_banners/pull/327)

# 1.41.2

* Remove configuration for HMRC banner URB-37 [PR #325](https://github.com/alphagov/govuk_web_banners/pull/325)
* Remove configuration for Search banner URB-47 [PR #325](https://github.com/alphagov/govuk_web_banners/pull/325)

# 1.41.1

* Remove configuration for Web search banner URB-40 and URB-45 [PR #316](https://github.com/alphagov/govuk_web_banners/pull/316)
* Remove configuration for HMRC banners URB-41, URB-42, URB-44 and URB-46 [PR #319](https://github.com/alphagov/govuk_web_banners/pull/319)

# 1.41.0
* Add configuration for Search banner 2026/08/19 URB-47 [PR #313](https://github.com/alphagov/govuk_web_banners/pull/313)

# 1.40.0

* Add configuration for HMRC banner 2026/08/10 URB-46 [PR #306](https://github.com/alphagov/govuk_web_banners/pull/306)


# 1.39.0

* Add configuration for Web Search banner 2026/08/10 URB-45 [PR #304](https://github.com/alphagov/govuk_web_banners/pull/304)
* Remove configuration for HMRC banners URB-35 and URB-36 [PR #302](https://github.com/alphagov/govuk_web_banners/pull/302)
* Remove configuration for Annual Charity banner URB-43 [PR #302](https://github.com/alphagov/govuk_web_banners/pull/302)

# 1.38.1

* Extend Web Search banner 2026/07/01 URB-40 for 1 week[PR #299](https://github.com/alphagov/govuk_web_banners/pull/299)
* Extend HMRC CXD banner 2026/06/17 URB-37 for 4 weeks[PR #299](https://github.com/alphagov/govuk_web_banners/pull/299)

# 1.38.0

* Add configuration for HMRC Guidance banners 2026/08/07 URB-44 [PR #293](https://github.com/alphagov/govuk_web_banners/pull/293)

# 1.37.4

* Add configuration for HMRC banner 2026/07/06 URB-41 [PR #288](https://github.com/alphagov/govuk_web_banners/pull/288)

# 1.37.3

* Add configuration for HMRC CXD banner 2026/07/13 URB-42 [PR #283](https://github.com/alphagov/govuk_web_banners/pull/283)

# 1.37.2

* Add configuration for HMRC banner 2026/07/06 URB-41 [PR #275](https://github.com/alphagov/govuk_web_banners/pull/275)

# 1.37.1

* Add charity banner to smart answer [PR #278](https://github.com/alphagov/govuk_web_banners/pull/278)

# 1.37.0

* Add configuration for charity banner 2026/07/03 URB-43 [PR #277](https://github.com/alphagov/govuk_web_banners/pull/277)

# 1.36.0

* Add configuration for Web Search banner 2026/07/01 URB-40 [PR #274](https://github.com/alphagov/govuk_web_banners/pull/274)

# 1.35.0

* Add configuration for HMRC CXD banner 2026/06/17 URB-37 [PR #257](https://github.com/alphagov/govuk_web_banners/pull/257)

# 1.34.0

* Add configuration for HMRC banner 2026/05/29 URB-36 [PR #246](https://github.com/alphagov/govuk_web_banners/pull/246)
* Add configuration for HMRC banner 2026/05/13 URB-35 [PR #246](https://github.com/alphagov/govuk_web_banners/pull/246)
* Remove configuration for HMRC banners URB-33 and URB-34 [PR #242](https://github.com/alphagov/govuk_web_banners/pull/242)

# 1.33.2

* Drop support for Ruby 3.2 [PR #222](https://github.com/alphagov/govuk_web_banners/pull/222)

# 1.33.1

* Remove the configuration for smart answers banners [PR #221](https://github.com/alphagov/govuk_web_banners/pull/221)

# 1.33.0

* Add configuration for a temporary Smart Answer banner on calculators where rates are changing on 6th April 2026 [PR #220](https://github.com/alphagov/govuk_web_banners/pull/220)

# 1.32.0

* Functionality to add time-based text only banners. This is a temporary feature to be used during uprating work  [PR #219](https://github.com/alphagov/govuk_web_banners/pull/219)

# 1.31.0

* Add configuration for HMRC banner 2026/03/27 URB-33 [PR #218](https://github.com/alphagov/govuk_web_banners/pull/218)
* Add configuration for HMRC banner 2026/03/27 URB-34 [PR #218](https://github.com/alphagov/govuk_web_banners/pull/218)

# 1.30.4

* Remove configuration for HMRC Guidance banner 2025/12/08 URB-19
* Remove configuration for HMRC banner 2025/12/11 URB-23
* Remove configuration for HMRC banner 2026/01/05 URB-28
* Remove configuration for HMRC banner 2026/01/05 URB-29

# 1.30.3

* Remove configuration for eVisa banner 2026/01/14 URB-31

# 1.30.2

* Remove configuration for AI banner 2026/01/09 URB-30 [PR #213](https://github.com/alphagov/govuk_web_banners/pull/213)
* Remove configuration for AI banner 2026/01/09 URB-25 [PR #213](https://github.com/alphagov/govuk_web_banners/pull/213)
* Remove configuration for HMRC banner 2025/12/01 URB-24 [PR #213](https://github.com/alphagov/govuk_web_banners/pull/213)
* Remove configuration for HMRC banner 2025/12/18 URB-26[PR #213](https://github.com/alphagov/govuk_web_banners/pull/213)

# 1.30.1

* Update survey URL for AI banner 2026/01/09 URB-25

# 1.30.0

* Add configuration for eVisa banner 2026/01/14 URB-31 [PR #208](https://github.com/alphagov/govuk_web_banners/pull/208)
* Remove configuration for HMRC banner 2025/12/15 URB-27 [PR #208](https://github.com/alphagov/govuk_web_banners/pull/208)
* Remove configuration for HMRC banner 2025/12/09 URB-20 [PR #208](https://github.com/alphagov/govuk_web_banners/pull/208)

# 1.29.0

* Add configuration for AI banner 2026/01/09 URB-25 [PR #207](https://github.com/alphagov/govuk_web_banners/pull/207)
* Add configuration for AI banner 2026/01/09 URB-30 [PR #207](https://github.com/alphagov/govuk_web_banners/pull/207)

# 1.28.1

* Remove configuration for HMRC banner 2025/11/20 URB-18 [PR #206](https://github.com/alphagov/govuk_web_banners/pull/206)
* Remove configuration for HMRC banner 2025/12/01 URB-21 [PR #206](https://github.com/alphagov/govuk_web_banners/pull/206)
* Remove configuration for HMRC banner 2025/12/01 URB-22 [PR #206](https://github.com/alphagov/govuk_web_banners/pull/206)

# 1.28.0

* Remove configuration for HMRC banner 2025/10/17 [PR #205](https://github.com/alphagov/govuk_web_banners/pull/205)
* Add configuration for HMRC banner 2026/01/05 URB-28 [PR #205](https://github.com/alphagov/govuk_web_banners/pull/205)
* Add configuration for HMRC banner 2026/01/05 URB-29 [PR #205](https://github.com/alphagov/govuk_web_banners/pull/205)

# 1.27.0

* Add configuration for HMRC banner 2025/12/18 URB-26 [PR #204](https://github.com/alphagov/govuk_web_banners/pull/204)
* Add configuration for HMRC banner 2025/12/15 URB-27 [PR #204](https://github.com/alphagov/govuk_web_banners/pull/204)

# 1.26.2

* Update govuk_app_config to prevent connection_pool problems [PR #203](https://github.com/alphagov/govuk_web_banners/pull/203)

# 1.26.1

* Update banner text for URB-22 [PR #202](https://github.com/alphagov/govuk_web_banners/pull/202)

# 1.26.0

* Remove configuration for HMRC banner 2025/10/20 URB-13 [PR #201](https://github.com/alphagov/govuk_web_banners/pull/201)
* Add configuration for HMRC banner 2025/12/11 URB-23 [PR #201](https://github.com/alphagov/govuk_web_banners/pull/201)
* Add configuration for HMRC banner 2025/12/01 URB-22 [PR #201](https://github.com/alphagov/govuk_web_banners/pull/201)

# 1.25.3

* Update configuration for HMRC banner 2025/12/01 URB-21 [PR #200](https://github.com/alphagov/govuk_web_banners/pull/200)

# 1.25.2

* Remove all URB-22 banners [PR #199](https://github.com/alphagov/govuk_web_banners/pull/199)

# 1.25.1

* Remove configuration for App team banner 2025/12/05

# 1.25.0

* Add configuration for HMRC manuals banner 2025/12/09
* Add configuration for HMRC Guidance banner 2025/12/08

# 1.24.0

* Add configuration for App team banner 2025/12/05 [PR #195](https://github.com/alphagov/govuk_web_banners/pull/195)

# 1.23.0

* Remove configuration for Pay banner 2025/10/30 [PR #193](https://github.com/alphagov/govuk_web_banners/pull/193)
* Remove configuration for eVisa banner 2025/10/13 [PR #193](https://github.com/alphagov/govuk_web_banners/pull/193)
* Add configuration for HMRC banner 2025/12/01 [PR #193](https://github.com/alphagov/govuk_web_banners/pull/193)
* Add configuration for HMRC Income Tax Guidance banner 2025/12/01 [PR #193](https://github.com/alphagov/govuk_web_banners/pull/193)
* Add configuration for HMRC Guidance banner 2025/12/01 [PR #193](https://github.com/alphagov/govuk_web_banners/pull/193)

# 1.22.2

* Remove config for AI banner 2025/10/24

# 1.22.1

* Remove config for DVLA banner 2025/11/03 [PR #190](https://github.com/alphagov/govuk_web_banners/pull/190)

# 1.22.0

* Simplify adding style dependencies when not using single-components [PR #188](https://github.com/alphagov/govuk_web_banners/pull/188)

# 1.21.1

* Remove DVLA banner from MOT history page ([PR #186](https://github.com/alphagov/govuk_web_banners/pull/186))

# 1.21.0

* Remove configuration for HMRC banner 2025/10/10 ([PR #185](https://github.com/alphagov/govuk_web_banners/pull/185))
* Remove configuration for HMRC banner 2025/10/06 ([PR #185](https://github.com/alphagov/govuk_web_banners/pull/185))
* Add configuration for HMRC banner 2025/11/20 ([PR #185](https://github.com/alphagov/govuk_web_banners/pull/185))

# 1.20.0

* Add configuration for DVLA banner 2025/11/03 ([PR #183](https://github.com/alphagov/govuk_web_banners/pull/183))

# 1.19.0

* Add configuration for Pay banner 2025/10/30 ([PR #179](https://github.com/alphagov/govuk_web_banners/pull/179))
* Remove configuration for "HMRC banner 2025/09/23" ([PR #179](https://github.com/alphagov/govuk_web_banners/pull/179))

# 1.18.0

* Add configuration for AI banner 2025/10/24 ([PR #178](https://github.com/alphagov/govuk_web_banners/pull/178))

# 1.17.0

* Add configuration for HMRC banner 2025/10/20 ([PR #176](https://github.com/alphagov/govuk_web_banners/pull/176))
* Remove configuration for "HMRC banner 2025/08/13" ([PR #176](https://github.com/alphagov/govuk_web_banners/pull/176))

# 1.16.0
* Add configuration for eVisa banner 2025/10/13 ([PR #174](https://github.com/alphagov/govuk_web_banners/pull/174))

# 1.15.0

* Add configuration for HMRC banner 2025/10/17 ([PR #172](https://github.com/alphagov/govuk_web_banners/pull/172))

# 1.14.0

* Add configuration for "HMRC banner 2025/10/10" ([PR #169](https://github.com/alphagov/govuk_web_banners/pull/169))
* Add configuration for "HMRC banner 2025/10/06" ([PR #169](https://github.com/alphagov/govuk_web_banners/pull/169))
* Remove configuration for "AI Team banner 2025/09/05" ([PR #168](https://github.com/alphagov/govuk_web_banners/pull/168))
* Remove configuration for "HMRC banner 2025/08/26" ([PR #168](https://github.com/alphagov/govuk_web_banners/pull/168))

# 1.13.1

* Take down "Open Banking banner 2025/09/17" ([PR #167](https://github.com/alphagov/govuk_web_banners/pull/167))

# 1.13.0

* Add configuration for "Open Banking banner 2025/09/17" ([PR #163](https://github.com/alphagov/govuk_web_banners/pull/163))

# 1.12.1

* Fix end date for "AI Team banner 2025/09/05" ([PR #164](https://github.com/alphagov/govuk_web_banners/pull/164))

# 1.12.0

* Take down "AI Team banner 2025/09/05" ([PR #162](https://github.com/alphagov/govuk_web_banners/pull/162))

# 1.11.0

* Add configuration for "HMRC banner 2025/09/23" ([PR #156](https://github.com/alphagov/govuk_web_banners/pull/156))
* Remove configuration for "HMRC banner 2025/08/08" ([PR #156](https://github.com/alphagov/govuk_web_banners/pull/156))
* Remove configuration for "HMRC banner 2025/07/04" ([PR #153](https://github.com/alphagov/govuk_web_banners/pull/153))

# 1.10.0

* Add configuration for "AI Team banner 2025/09/05" ([PR #152](https://github.com/alphagov/govuk_web_banners/pull/152))

# 1.9.0

* Add configuration for "HMRC banner 2025/08/26" ([PR #151](https://github.com/alphagov/govuk_web_banners/pull/151))
* Remove configuration for "HMRC banner 2025/07/21" ([PR #148](https://github.com/alphagov/govuk_web_banners/pull/148))

# 1.8.0

* Add configuration for "HMRC banner 2025/08/13" ([PR #140](https://github.com/alphagov/govuk_web_banners/pull/140))

## 1.7.0

* Add global banner for emergency alerts test ([PR #135](https://github.com/alphagov/govuk_web_banners/pull/135))
* Rename permanent to always_visible ([PR #137](https://github.com/alphagov/govuk_web_banners/pull/137))
* Change title_path in global banner ([PR #136](https://github.com/alphagov/govuk_web_banners/pull/136))

## 1.6.0

* Add configuration for "HMRC banner 2025/08/08" ([PR #134](https://github.com/alphagov/govuk_web_banners/pull/134))

## 1.5.1

* Extend "HMRC banner 2025/07/04"([PR #131](https://github.com/alphagov/govuk_web_banners/pull/131))

## 1.5.0

* Add configuration for "HMRC banner 2025/07/21" ([PR #123](https://github.com/alphagov/govuk_web_banners/pull/123))

## 1.4.0

* Allow recruitment banner images ([PR #122](https://github.com/alphagov/govuk_web_banners/pull/122))
* Remove configuration for HMRC banner 2025/05/29 ([PR #112](https://github.com/alphagov/govuk_web_banners/pull/112))

## 1.3.0

* Add configuration for "HMRC banner 2025/07/04"([PR #117](https://github.com/alphagov/govuk_web_banners/pull/117))

## 1.2.1

* Update end date for "HMRC banner 29/05/2025" ([PR #112](https://github.com/alphagov/govuk_web_banners/pull/112))

## 1.2.0

* Add configuration for "HMRC banner 29/05/2025"([PR #96](https://github.com/alphagov/govuk_web_banners/pull/96))
* Remove configuration for HMRC banner 2025/02/25([PR #79](https://github.com/alphagov/govuk_web_banners/pull/79))
* Remove configuration for HMRC banner 2025/03/18([PR #83](https://github.com/alphagov/govuk_web_banners/pull/83))

## 1.1.3

* Remove expired config for UKVI banner 2025/12/30, HMRC banner 2025/02/13 and HMRC banner (employers) 2025/02/13 ([PR #77]https://github.com/alphagov/govuk_web_banners/pull/77)

## 1.1.2

* Update end date for "HMRC banner - Debt Management 2025/02/18" ([PR #71](https://github.com/alphagov/govuk_web_banners/pull/71))

## 1.1.1

* Update link and dates in UKVI banner 2025/12/30 ([PR #63](https://github.com/alphagov/govuk_web_banners/pull/63))

## 1.1.0

* Add configuration for "HMRC banner 25/02/2025" ([PR #60](https://github.com/alphagov/govuk_web_banners/pull/60))
* Add configuration for "HMRC banner 18/02/2025" ([PR #59](https://github.com/alphagov/govuk_web_banners/pull/59))

## 1.0.1

* Update the survey url and end date for "UKVI banner 30/12/2025" ([PR #58](https://github.com/alphagov/govuk_web_banners/pull/58))

## 1.0.0

* Add global banner JS to js dependencies file ([PR #55](https://github.com/alphagov/govuk_web_banners/pull/55))
* Add global banner support ([PR #34](https://github.com/alphagov/govuk_web_banners/pull/34))
* Remove configuration for "HMRC banner 03/01/2025" ([PR #53](https://github.com/alphagov/govuk_web_banners/pull/53))
* Gem updates ([PR #50](https://github.com/alphagov/govuk_web_banners/pull/50))
* Add two HMRC banners 13/02/2025 ([PR #54](https://github.com/alphagov/govuk_web_banners/pull/54))

## 0.4.0

* Extend "UKVI banner 30/12/2025" ([PR #47](https://github.com/alphagov/govuk_web_banners/pull/47))
* Remove configuration for "AI banner 11/11/2024" ([PR #43](https://github.com/alphagov/govuk_web_banners/pull/43))
* Remove the `govuk-width-container` CSS class from recruitment banner ([PR #44](https://github.com/alphagov/govuk_web_banners/pull/44))

## 0.3.0

* Add configuration for "UKVI banner 30/12/2025" ([PR #37](https://github.com/alphagov/govuk_web_banners/pull/37))
* Add configuration for "HMRC banner 03/01/2025" ([PR #36](https://github.com/alphagov/govuk_web_banners/pull/36))
* Add emergency banner support ([PR #22](https://github.com/alphagov/govuk_web_banners/pull/22))

## 0.2.0

* Add configuration for "AI banner 11/11/2024"

## 0.1.0

* Initial release
