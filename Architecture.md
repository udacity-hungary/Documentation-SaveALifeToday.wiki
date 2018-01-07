# UI Structure

## abstract BaseActivity

* Implements the NavigationDrawer. Most Activities are inherited from this.
* All Activities can be reached from NavigationDrawer, except OnboardActivity.

## MainActivity extends BaseActivity

Main entry point of the App. If this is the first start, calls the OnboardActivity immediately.

Content:
* some welcome graphic
* counter (when is it possible to donate)
* short list of nearby locations

## OnboardActivity

Starts UserActivity when finishes. Cannot be reached later.

## MapActivity extends BaseActivity

* Half screen map with near Donation Locations
* List of locations under that with button to "Navigate to this place"

## UserActivity extends BaseActivity

Personal user data. (Blood type, temporary exclusion, etc.)

## SettingsActivity

Settings.

## StatisticsActivity extends BaseActivity

List of donations, etc.

## InfoActivity

Legal stuff, link to OVSZ, Credits, etc.

# Persistence

## Preference

### User personal data

### Settings

## Database

### Locations

* List of all locations
* List of locations, where specific blood types are missing

### Donation history

# Services

## DatabaseUpdaterService

## NotificationService
