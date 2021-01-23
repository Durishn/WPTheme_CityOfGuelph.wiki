# Contributing

When contributing to TwentyTwelve-CityofGuelph, please first discuss the change you wish to make via issue,
email, or any other method with the owners of this repository before making a change.

Please note we have a code of conduct, please follow it in all your interactions with the project.

## Pull Request Process

1. Update any documentation if applicable with details of changes to the interface.
2. Increase the version numbers in any examples files and the README.md to the new version that this
   Pull Request would represent. The versioning scheme we use is [SemVer](http://semver.org/).
3. You may merge the Pull Request in once you have the sign-off of one other developer, or if you
   do not have permission to do that, you may request the second reviewer to merge it for you.

## Tips for Development

### SCSS

Styling a website is a an art, as is structuring those styles. Take consideration
in the priviledge level of your styles and their files location within the
SCSS. We are currently trying to seperate guelph.ca specific styles from
those within the Guelph Design System - so keep components, templates, and
overrides seperated! To compile your scss after making a change, use a Sass compiler
with minification such as `sass scss/style.scss css/gds-design-system.min.css --style compressed`.