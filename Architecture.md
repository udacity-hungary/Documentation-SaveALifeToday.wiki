## abstract BaseActivity

* Implements the NavigationDrawer. Most Activities are inherited from this.
* All Activities can be reached from NavigationDrawer, except OnboardActivity.

# UI Structure

## MainActivity extends BaseActivity

Main entry point of the App. If this is the first start, calls the OnboardActivity immediately.

## OnboardActivity

Starts UserActivity when finishes. Cannot be reached later.

## UserActivity extends BaseActivity

Personal user data. (Blood type, temporary exclusion, etc.)

## SettingsActivity

Settings.

