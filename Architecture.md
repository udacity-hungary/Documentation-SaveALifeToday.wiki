# UI Structure

## abstract [BaseActivity](Activity-Base)

* Implements the NavigationDrawer. Most Activities are inherited from this.
* All Activities can be reached from NavigationDrawer, except OnboardActivity.

## [MainActivity](Activity-Main) extends BaseActivity

Main entry point of the App. If this is the first start, calls the OnboardActivity immediately.

Content:
* some welcome graphic
* counter (when is it possible to donate)
* short list of nearby locations

## [OnboardActivity](Activity-Onboard)

Starts UserActivity when finishes. Cannot be reached later.

## [MapActivity](Activity-Map) extends BaseActivity

* Half screen map with near Donation Locations
* List of locations under that with button to "Navigate to this place"

## [UserActivity](Activity-User) extends BaseActivity

Personal user data. (Blood type, temporary exclusion, etc.)

## [SettingsActivity](Activity-Settings)

Settings.

## [StatisticsActivity](Activity-Statistics) extends BaseActivity

List of donations, etc.

## [InfoActivity](Activity-Info)

Legal stuff, link to OVSZ, Credits, etc.

# Persistence

## [Preference](Preferences)

* User personal data
* Settings

## Database

### [Locations](Database-Donation-locations)

* List of all locations
* List of locations, where specific blood types are missing (rejected by OVSZ not to distract donors giving blood when there is no shortage)

### [LocationDates](Database-Donation-locationdates)

### [Donation history](Database-Donation-history)

# Services

## [DatabaseUpdaterService](Service-DatabaseUpdater)

## [NotificationService](Service-Notification)
