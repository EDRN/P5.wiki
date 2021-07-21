A brief roadmap to the future of the Early Detection Research Network (EDRN) portal, and for data-centric portals in general.


## 🏃‍♀️ Motivation

[Plone](https://plone.org/) is incredibly secure which is fantastic but it's also incredibly challenging to use. Major hurdles exist today for the EDRN portal:

-   **Integration of data-rich statistical graphics**.
    -   There are plenty of off-the-shell visualization and interactivity libraries, notably [Plotly Dash](https://dash-gallery.plotly.host/Portal/). These can be dropped into numerous content management systems _but not Plone_. Plone has [its own, different, incompatible way](https://docs.plone.org/adapt-and-extend/theming/resourceregistry.html) of handling JavaScript and CSS add-ons.
    -   We have abused iframes and pre-generated images to get the graphics we want so far, but this isn't an agile approach.
-   **Migration to Python 3**. Python 2 reached [end-of-life over a year ago](https://pythonclock.org), and the [vulnerability scans](https://www.paloaltonetworks.com/prisma/cloud) are finding more and more problems.
    -   We are at the point that to continue to make portal releases we can no longer upgrade dependent packages and must surgically excise shared objects and libraries to satisfy the scans.
    -   If the scan were to find a problem in _Python 2 itself_, we would have no way to proceed. This is a real possibility: security updates to Python 2 are no longer being published.
    -   Plone finally supports Python 3, but Plone uses [a "no-SQL" hierarchical database](https://zodb.org/en/latest/) that contains _serialized Python objects_, and the objects are completely incompatible between Python 2 and Python 3. The EDRN portal contains thousands of Python 2 objects.
        -   In _some rare cases_ it's possible to automate the migration from Python 2 to 3, but that assuredly doesn't apply to us.  Why? Because the current Python 2 database contains dozens, perhaps hundreds of objects whose code no longer exists thanks to numerous upgrades over time, and this prevents migrations from proceeding.


## 🐦 Migration

Given the hurdles described above, we can at least enumerate some goals in a migration from Plone and reasoning to do so:
