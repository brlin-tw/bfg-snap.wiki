## Maintenance
* [The Snapcraft Forum](https://forum.snapcraft.io/t/call-for-testing-bfg-repo-cleaner/19948)
* [Reddit r/ubuntu subreddit](https://www.reddit.com/r/Ubuntu/comments/is7u0m/call_for_testing_bfg_repocleaner/)

## Call for testing: BFG Repo-Cleaner
I would like to announce a call of testing for the BFG Repo-Cleaner snap.  [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner/) is a simpler, faster alternative to [ `git-filter-branch` ](http://git-scm.com/docs/git-filter-branch) for cleansing bad data out of your Git repository history.

![Screenshot](https://cdn.statically.io/gh/Lin-Buo-Ren/bfg-snap/ea1b7b1b/snap/local/screenshots/bfg-help-carbon.png)

## How to install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/bfg-repo-cleaner)

or, in a terminal: 

```
# Install the snap #
sudo snap install --channel=beta bfg-repo-cleaner

# Connect the snap to optional security confinement interfaces #
## For accessing files under /media ##
sudo snap connect bfg-repo-cleaner:removable-media

# Launch the application #
bfg
snap run bfg # If you have another existing installation
```

## What to test
* Can you properly launch the application?
* Do you notice any problems during running the application?

## How to contribute
Here's the source repository of the snap: <https://github.com/Lin-Buo-Ren/bfg-snap>