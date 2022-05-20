# Welcome to the Unbounce Accordition wiki!

Here you will find more information regarding the tags, activators and variables available in GTM.

## Tags

`Whatever Tag you need`<br>
Use whatever Tag you need. Just remember to divide between categories:
* strictly necessary (no need to create a custom event)
* basic interactions & functionalities (iubenda_consent_given_purpose_2)
* experience enhancement (iubenda_consent_given_purpose_3)
* analytics (iubenda_consent_given_purpose_4)
* targeting & advertising (iubenda_consent_given_purpose_5)

## Activators

### Positive activators

#### Consent Given (no categories)
**Custom event:**<br>
`iubenda_consent_given`<br><br>
**Additionals options:**<br>
_All custom events_

<br>

#### Consent not requested (outside EU/CCPA)
**Custom event:**<br>
`iubenda_preference_not_needed`<br><br>
**Additionals options:**<br>
_All custom events_

<br>

#### Consent for Basic interactions & functionalities
**Custom event:**<br>
`iubenda_consent_given_purpose_2`<br><br>
**Additionals options:**<br>
_All custom events_

<br>

#### Consent for Experience enhancement
**Custom event:**<br>
`iubenda_consent_given_purpose_3`<br><br>
**Additionals options:**<br>
_All custom events_

<br>

#### Consent Analytics
**Custom event:**<br>
`iubenda_consent_given_purpose_4`<br><br>
**Additionals options:**<br>
_All custom events_

<br>

#### Consent for Targeting & advertising
**Custom event:**<br>
`iubenda_consent_given_purpose_5`<br><br>
**Additionals options:**<br>
_All custom events_

<br>

### Exception activators

#### CCPA Refused
**Custom event:**<br>
`.*` for Use regular expression match<br><br>
**Additionals options:**
_Some custom events_<br>
`iubenda_ccpa_opted_out` equals to `true`

<br>

#### Not accepted
**Page view**<br><br>
**Additionals options:**<br>
_Some custom events_<br>
`Iubenda Cookie` does not contain `“consent”:true`

<br>

## Variables

### Defined by the user

#### iubenda_ccpa_opted_out
**Proprietary cookie:**<br>
Cookie name: `_iub_cs-95533389`<br><br>
**Additionals options:**<br>
Check `Decodes the cookie in URI format`

<br>

#### iubenda_ccpa_opted_out
**Data layer variable:**<br>
Data layer variable name: `iubenda_ccpa_opted_out`<br>
Data tier version: `Version 2`